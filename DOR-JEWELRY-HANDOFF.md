# Dor Jewelry — Handoff Brief

## First thing to do

Read everything inside this project folder before responding:

```
/Users/jorgecaldera/dor-jewelry-project/
```

Read `index.html`, `data/productos.json`, `config.json`, `README.md`, and list the contents of `images/`. Confirm what you found before making any changes.

---

## What this project is

A public website for **Dor Jewelry**, a jewelry storefront in San Pedro Sula, Honduras (owner: Claudia). The site is a single static HTML page — no framework, no build step, no backend. It exists so the business has a real web presence and a direct WhatsApp line for orders.

---

## Business details (already in the site)

| Field | Value |
|---|---|
| Name | Dor Jewelry |
| City | San Pedro Sula, Honduras |
| Address | Barrio Las Piedras, entre 4 y 5 calle, 18 avenida, frente al parqueo de Pat's |
| WhatsApp | +504 8884-2814 |
| Hours | Lunes a sábado |
| Language | Spanish (all site copy) |

---

## Current folder structure

```
dor-jewelry-project/
├── index.html            # the entire site, single file
├── config.json           # project metadata, palette, pending tasks
├── README.md             # short project notes
├── data/
│   └── productos.json    # product catalog (mirrors the Google Sheet)
├── images/               # EMPTY — photos not downloaded yet
└── docs/                 # empty
```

---

## Design decisions already made

Deliberately styled after high-end jewelry sites (Tiffany as the reference), explicitly avoiding a generic "AI-generated" look.

**Palette (CSS variables in `index.html`):**
- `--ivory: #F7F3EA` — background
- `--ivory-deep: #EFE8D8` — placeholder blocks
- `--ink: #1C1A17` — text, dark sections
- `--ink-soft: #4A443B` — body copy
- `--gold: #9C7A3C` — accent
- `--gold-soft: #C7A968` — accent on dark
- `--line: #DED2B3` — borders

**Typography (Google Fonts, loaded via CDN):**
- Headings: Cormorant Garamond (serif, italic used for emphasis)
- Body/nav: Jost (sans-serif, light weights)

**Rules that were followed and should keep being followed:**
- No emoji, no arrow glyphs, no "01 / 02 / 03" numbering
- No drop shadows or rounded card styling
- Thin 1px borders and grid gaps instead of cards
- Copy stays in Spanish, plain and non-salesy

**Page sections in order:** fixed nav → hero → thin info strip → Nosotros → Colección (4 category grid) → Galería (6-slot grid) → dark quote band → Contacto (details + map placeholder) → footer.

---

## Product data

Source of truth is a Google Sheet the owner maintains:
`https://docs.google.com/spreadsheets/d/1xtOLLVoIeudEeWb5152mhQ-FQZhovcl3UKP6e0ehHU0/`

Sheet columns: `ID | Producto | Categoría | Precio | Cantidad Disponible | Link de Foto | Estado`

Three products are currently in `data/productos.json` and hardcoded into the gallery in `index.html`:

| Producto | Categoría | Precio | Image path expected |
|---|---|---|---|
| Aritos | Aritos | L. 25 | `images/arito1.jpg` |
| Aritos | Aritos | L. 30 | `images/arito2.jpg` |
| Aritos Dorados Grandes | Aritos | L. 50 | `images/arito3.jpg` |

Note: `productos.json` is not read by `index.html` at runtime — the gallery markup is static. Wiring the JSON into the page (fetch + render) is an open improvement.

---

## Known problems to fix first

1. **Images do not display.** The gallery originally pointed at Google Drive links converted to `https://drive.google.com/uc?export=view&id=...`. Drive throttles and blocks this pattern, so nothing rendered. The fix agreed on was to download the three photos, name them `arito1.jpg`, `arito2.jpg`, `arito3.jpg`, and put them in `images/`. **This has not been done yet — `images/` is empty**, and `index.html` still contains the Drive URLs. Both sides need updating.
2. **Three gallery slots still say `[ Próximo producto ]`** — placeholder text awaiting more inventory.
3. **Two other placeholders remain:** `[ Foto de la fachada o de Claudia trabajando ]` in the Nosotros section, and `[ Mapa o foto del local ]` in Contacto.
4. **Only one category has products.** Anillos, Collares, and Pulseras are listed as categories but have no inventory yet.

---

## Deployment

Hosted free on **Netlify**, manual drag-and-drop deploy. No domain purchased — the owner declined buying one, so the site runs on a `*.netlify.app` subdomain.

Deploy process:
1. The file must be named exactly `index.html`
2. Drag it (plus the `images/` folder once photos exist) into the Netlify site
3. URL stays stable because the site is under a logged-in Netlify account rather than anonymous Drop

A 404 was hit earlier — the cause was the file being named `dorjewelry.html` instead of `index.html`.

The live URL is not recorded in this repo. It needs to be filled into `config.json` (`netlify_url`) and `README.md`.

---

## Things explicitly ruled out

- **Buying a custom domain** — owner does not want to pay for one. `dorjewelrygaleano.com:8069` came up early in conversation but was unreachable and is not part of this project.
- **Meta / WhatsApp Business verification** — was raised but is not needed for this site to work. The WhatsApp link is just a `wa.me` deep link.

---

## Suggested next steps

1. Download the three product photos from the Drive links in the Google Sheet, save them into `images/` with the expected filenames, and replace the Drive URLs in `index.html` with local relative paths.
2. Add a fachada photo and a local/parqueo photo, replacing those two placeholders.
3. Consider making the gallery render from `data/productos.json` so adding a product means editing JSON, not HTML.
4. Expand inventory into the other three categories, or trim the category grid down to what actually exists.
5. Record the live Netlify URL in `config.json` and `README.md`.
6. Re-deploy and verify on mobile — the layout is responsive but has not been checked on a real phone.
