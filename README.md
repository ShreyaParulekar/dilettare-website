# Dilettare

**An editorial-inspired website concept for a tiramisu dessert brand.**

Dilettare is a dessert-brand website built around a curated menu of tiramisu flavours. The experience presents the brand, its menu, individual dessert pages, and ways to get in touch or place an order.

The visual design was created in Framer and exported into a local static website using [Uncage](https://github.com/Nightteye/uncage). The exported files are maintained as HTML, CSS, and JavaScript rather than as a running Framer project.

## Website sections

- **Home** — introduces the Dilettare brand.
- **Menu** — presents the range of tiramisu flavours.
- **Product pages** — individual pages for featured flavours and variations.
- **About** — shares the brand story and identity.
- **Contact** — provides a contact page.
- **Order** — provides the order-related page/interface.

## Selected menu pages

The export includes individual pages for flavours such as:

- Classic Tiramisu
- Filter Kaapi Tiramisu
- Tropical Mango Tiramisu
- Brownie Tiramisu
- Chocolate Almond Crunch Fudge Tiramisu
- Mango Crème Brûlée
- Mango Pineapple Bliss
- Mango Sticky Rice Tiramisu
- Matcha Mango Tiramisu
- Rasmalai Mango Tiramisu
- Salted Caramel Tiramisu
- Tropical Passion Mango Tiramisu
- Chocolate Sea Salt Twist
- Raspberry Chocolate
- Tipsy Tiramisu

See the `menu/` directory for the complete set of exported product pages.

## Design and build process

1. **Design in Framer** — developed the brand direction, page layouts, and visual presentation.
2. **Export with Uncage** — exported the Framer website and its local assets.
3. **Local website** — organised the exported pages and assets into a static site that can be previewed locally or hosted as static files.

The included `export-report.json` records the export output: 20 pages and 397 mapped assets, with no missing page files, missing assets, or broken local references reported at the time of export.

## Tech stack and tools

- Framer — visual design and initial website build
- HTML, CSS, JavaScript — exported website
- Uncage — Framer export workflow
- Node.js and `serve` — local preview server

## Run locally

### Requirements

- Node.js
- npm

### Setup

```bash
git clone https://github.com/ShreyaParulekar/dilettare-website.git
cd dilettare-website
npm install
npm run preview
```

Then open the local URL printed by the server in your browser.

You can also use:

```bash
npx serve .
```

## Scope and limitations

This repository contains the static website export. It should not be interpreted as a complete production e-commerce system.

In particular, the presence of an order page does not by itself mean that payment processing, inventory management, order storage, or a complete checkout backend is implemented. Any such functionality would need to be integrated and tested separately.

## Export report

See [`export-report.json`](./export-report.json) for the recorded export summary and asset/reference checks.
