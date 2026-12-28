# companieslp

Static price-list portal and retailer ordering pages for **Electric Hub / Havells Galaxy – Sangam (Motihari)**.

## Structure

- **`index.html`** (`hark.css`, `hark-hero.css`, `hark.js`) — Main price-list portal linking 51 official brand PDFs and Electric Hub retailer rate lists in `pdf/` with cover JPGs, effective-date badges, and PDF file-size chips.
- **`gm/`** — GM Modular + Polycab retailer order page (`gm/products.json`, `gm/imgmap.json`, `gm/img/`).
- **`order/`** — Havells Galaxy retailer order page (`order/products.json`, `order/img/`). Kept `noindex` via both meta tag and `robots.txt`.
- **`pdf/`** — Official brand price lists, catalogues, and custom Electric Hub rate-list PDFs.
- **`new/`** — Product promo images referenced from the main portal.
- **`404.html`**, **`robots.txt`**, **`manifest.webmanifest`** — Branded error page, crawler rules, and home-screen install manifest.
- **`.github/workflows/verify.yml`** — Automated CI check validating JS syntax, JSON catalogs, image references, local links, and pricing formulas on every push and PR.

> Historical GM backups (`gm/backups/`), removal logs (`gm/*removed*.json`), and reference JSONs (`gm/reference/`) were removed from the published web root so superseded prices aren't publicly served. They remain available in git history at commit `17aac32`.

## Pricing Formulas

- **Polycab 10kA MCBs** (`gm/products.json`): `round(LP * 0.45 * 1.18)` (LP less 55% + 18% GST; w.e.f. 26 Dec 2026).
- **Polycab AC Boxes** (`pdf/ElectricHub_Polycab_Switchgear.pdf`): LP less 51% + 18% GST.
- **GM FR Gold Wires** (`gm/products.json`): LP less 40% incl. GST (list dated 21 Dec 2026).
- **Havells Order Page** (`order/`): Rate = LP less 35% (Chimneys, Cooktops & Hobs: less 30%), incl. GST.

## Local Verification

```bash
python3 -m json.tool gm/products.json > /dev/null
python3 -m json.tool gm/imgmap.json > /dev/null
python3 -m json.tool order/products.json > /dev/null
node --check hark.js
```