# companieslp

Static price-list portal and retailer ordering pages for **Electric Hub / Havells Galaxy – Sangam (Motihari)**.

## Structure

- **`index.html`** (`hark.css`, `hark-hero.css`, `hark.js`) — Main price-list portal linking 51 official brand PDFs and Electric Hub retailer rate lists in `pdf/` with cover JPGs in the repo root.
- **`gm/`** — GM Modular + Polycab retailer order page.
  - `gm/products.json` — Compact array of product rows (`[code, range, category, name, subcategory, colour, mrp, rate, pack, status, alt, img, flags]`).
  - `gm/imgmap.json` — Per-code photo map (`exact`, `catalogue`, `colour`, `range`) pointing to the GM CDN or local crops in `gm/img/`.
  - `gm/backups/`, `gm/reference/`, `gm/removed-*.json` — Historical snapshots and removal logs.
- **`order/`** — Havells Galaxy retailer order page.
  - `order/products.json` — Catalog JSON (`v`, `cats`, `dates`, `route`, `xl`, `tl`, `p`, `f`).
  - `order/img/` — Local product thumbnails (`.webp`). Additional product images load from `havells.com`.
- **`pdf/`** — Official brand price lists, catalogues, and custom Electric Hub rate-list PDFs.
- **`new/`** — Product promo images referenced from the main portal.

## Pricing Formulas

- **Polycab 10kA MCBs** (`gm/products.json`): `round(LP * 0.45 * 1.18)` (LP less 55% + 18% GST; w.e.f. 26 Dec 2026).
- **Polycab AC Boxes** (`pdf/ElectricHub_Polycab_Switchgear.pdf`): LP less 51% + 18% GST.
- **GM FR Gold Wires** (`gm/products.json`): LP less 40% incl. GST (list dated 21 Dec 2026).
- **Havells Order Page** (`order/`): Rate = LP less 35% (Chimneys, Cooktops & Hobs: less 30%), incl. GST.

## Quick Verification

Run locally after edits:

```bash
# Check JS syntax in hark.js and inline scripts, and JSON validity
python3 -m json.tool gm/products.json > /dev/null
python3 -m json.tool gm/imgmap.json > /dev/null
python3 -m json.tool order/products.json > /dev/null
node --check hark.js
```