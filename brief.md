# Ilmanco General Trading — website brief

Working notes for the website build. Placeholders stay marked until confirmed.

## Business
- **Name:** Ilmanco General Trading
- **What:** Import and wholesale of veterinary pharmaceuticals (no vaccines)
- **Where:** Ethiopia; supplies customers all over the country
- **Logo:** `brand/logo-mockup-original.jpg` (presentation render; a flat/vector version is still needed)
- **Main supplier:** Hebei New Century Pharmaceutical Co., Ltd., China (www.hbncvetpharm.com)

## Contact
- **Phone:** +251 93 658 8067, +251 94 434 3783
- **Email:** ilmancogeneraltrading@gmail.com
- **Hours:** Monday–Saturday 8:00–20:00; Sunday 8:00–13:00 (the site shows an "Open now" line)
- **Address:** Gojam Berenda, Addis Ababa, Ethiopia
- **WhatsApp:** +251 94 434 3783 (wa.me/251944343783)

## Products
- Supplier's Pharmaceuticals section: 65 listings, 54 distinct products once duplicates and a vaccine are removed.
- Raw supplier details: `research/supplier-pharmaceuticals-details.md`, list: `research/supplier-pharmaceuticals-list.tsv`
- **Products on the site (chosen):** Ivermectin 1% injection, Albendazole bolus (listed as 2,500 mg, strength to confirm), Oxytetracycline 10% and 20% injections, Multivitamin injection, Penicillin-streptomycin injection, Triclabendazole (maker, form and strength to confirm)
- Also offered by New Century but filed under its vaccines section: NEWOXY oxytetracycline 30%, NEWIVER ivermectin 2% (not added)

## Still needed
- Who buys from Ilmanco (vets, agro-vet shops, farms, NGOs/government) and main animals
- Licenses/registration details to show, year founded
- Photos (warehouse, team, vehicles)
- Brands carried and permission to show logos; partner-page facts
- Ordering terms (minimum order, payment, credit, delivery)
- Web address (domain), who updates products
- Whether Ilmanco trades anything besides veterinary products

## First draft (built)
- Page: `site/index.html` (static HTML); screenshots in `screenshots/`
- Logo redrawn as SVG: `brand/ilmanco-mark.svg`, `brand/ilmanco-mark-white.svg`; favicon `site/favicon.svg`
- Photographs are licensed stand-ins from Wikimedia Commons (credits in `site/credits.html`); replace with Ilmanco's own
- Before publishing: remove `site/.taste-skill/` and the unused kit files in `site/assets/`

## Second draft (audience: licensed trade only)
- Audience: licensed wholesalers, vet pharmacies, clinics, NGO/government buyers, foreign manufacturers. Not farmers or the public: no dosing or withdrawal times on public pages.
- `[DOMAIN]` (canonical, Open Graph, schema) is the only placeholder left. The Quality & compliance statements carry a REVIEW comment: the owner must confirm each claim.
