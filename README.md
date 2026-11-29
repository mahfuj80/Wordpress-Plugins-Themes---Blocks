# Review & Affiliate Blocks Suite

A WordPress plugin that adds **8 custom Gutenberg blocks** for review, comparison and affiliate websites: comparison charts, FAQs with schema, pricing, tables, trust badges and more. Every block is registered from a `block.json` and styled to be responsive out of the box.

![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![Gutenberg](https://img.shields.io/badge/Gutenberg_Blocks-1E1E1E?style=flat-square&logo=wordpress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Version](https://img.shields.io/badge/version-1.1.3-blue?style=flat-square)
![License: GPL v2+](https://img.shields.io/badge/License-GPL_v2%2B-blue?style=flat-square)

---

## Blocks

| Block | What it does |
|---|---|
| **Comparison Chart** | Highly customizable comparison chart based on Nielsen Norman Group UX guidance: sticky headers, highlight badges, a "show differences" toggle, rich cell types and a responsive mobile layout |
| **FAQ & Accordion Suite** | FAQ / accordion block with 4 design presets (bordered cards, elevated, grouped dividers, soft tint), icon styles and **FAQPage schema** output |
| **Table of Contents** | Auto-generates a multi-column table of contents from post headings, with show/hide controls and link styling |
| **Modern Table** | Responsive tables with custom colors, styling and layout controls |
| **Quick Picks / Winner Cards** | Grid of top recommended products ("winner cards") |
| **Smart Notice / Callout** | Callout boxes for affiliate disclosures, update logs and buyer recommendations |
| **Verification / Audit Box** | Trust box with an angled corner badge, criteria checklist and testing limitations |
| **IPTV Pricing & Packages** | API-driven pricing block: M3U / MAG connection selector, device-count filter, responsive carousel and dark/light themes |

## Extra features

- **Heading anchors:** adds matching `id`s to `h2`–`h4` headings so the Table of Contents links always work
- **SEO schema:** FAQ content is collected into FAQPage structured data, and the plugin integrates with **Rank Math** schema
- **Server-side API proxy:** the pricing block fetches packages through a WordPress REST route, avoiding browser CORS issues
- **Settings page:** *Settings → IPTV Pricing* stores the global API URL and cache TTL

---

## Installation

1. Download this repository as a ZIP (or clone it) into `wp-content/plugins/`.
2. In WordPress admin, go to **Plugins** and activate **Review & Affiliate Blocks Suite**.
3. Open any post in the block editor and search for the blocks by name.

**Requirements:** WordPress 6.x with the block editor.

## Local development

The repo includes a [`@wordpress/env`](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) config that loads this plugin together with the companion [custom theme](https://github.com/mahfuj80/Wordpress-Custom-Theme):

```bash
npx @wordpress/env start
```

## Project structure

```
my-custom-plugin.php      Plugin bootstrap: block registration, heading anchors, REST proxy, schema, settings
blocks/
  <block-name>/
    block.json            Block metadata and attributes
    index.js              Editor UI
    view.js               Front-end behavior (where needed)
    render.php            Server-side render (dynamic blocks)
    style.css / editor.css
```

---

## License

[GPL v2 or later](LICENSE), the standard license for WordPress plugins.

## Author

**Mahfujur Rahman**, Senior Full Stack Developer & Software Architect
[LinkedIn](https://www.linkedin.com/in/mahfuj80/) · [GitHub](https://github.com/mahfuj80) · [Portfolio](https://mahfujur-rahman-b856b.web.app/)

Need custom Gutenberg blocks or a WordPress plugin built for your site? Get in touch on LinkedIn.
