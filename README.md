# The Aesthetic Studio

A responsive, browser-based collection of free creative and PC-planning tools.

## What is included

- Premium editorial-style home page with responsive navigation, dark/light mode and language selector.
- Searchable tool discovery with individual artwork for each tool card.
- Aesthetic and moodboard tools: prompts, color palettes, moodboard planning, collage and local image composition.
- Fashion tools: outfit inspiration, styling directions, fashion color planning and moodboards.
- Fan-art and story tools: original prompt building, character concepts, writing prompts, captions and plot helpers.
- Pinterest tools: pin design, image resizing, quote cards, captions, hashtags and SEO title drafting.
- Motherboard / PC planning tools:
  - Motherboard Layout Planner (conceptual visual layout)
  - PC Build Compatibility Checklist
  - RAM Slot Planner
  - Cooling & Fan Layout Planner
  - CPU Socket Reference Guide
  - PC Upgrade Planner
- Individual SVG illustrations for each tool card in `assets/tool-art/`.
- Tool-specific SEO landing pages under `tools/`.
- Local browser image uploads, PNG exports and local project saving where supported.
- Light/dark theme, English/Urdu/Spanish/French interface options, responsive layouts and keyboard focus styles.
- Privacy, terms, copyright and disclaimer information pages.

## Completely free access

This project has no membership, subscription, payment, checkout, paid API or account system. External AI endpoints and Stripe checkout code have been removed. The included generators use local browser-side templates and JavaScript. They do not call an AI model and do not promise AI-generated images.

The motherboard utilities are planning aids only. They do not query live hardware databases, verify exact part compatibility or replace manufacturer documentation. Always check CPU support lists, BIOS versions, memory standards, case clearances, PSU requirements and component manuals before purchasing or installing hardware.

## Run locally

1. Extract this folder.
2. Open the folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the free VS Code Live Server extension.
4. No build step, Node install, API key or paid service is required.

## Project structure

- `index.html` — main page and category sections.
- `styles.css` — visual design system, responsive layout and theme styles.
- `app.js` — routing, tools, local interactions, search, translations and theme handling.
- `assets/tool-art/` — unique SVG illustrations for tool cards.
- `tools/` — standalone SEO landing pages for selected tools.
- `pinterest/` — Pinterest campaign pages and SVG pin artwork.
- `_headers` — Cloudflare Pages security headers.
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.svg` — launch metadata and browser assets.

## Privacy notes

Most tool inputs are processed in the visitor's browser. Image composition uses browser-side previews and canvas export. Theme, language and saved project preferences may use browser `localStorage`. The hosting provider may still process standard technical request data. Review the privacy policy against the actual hosting setup before public launch.

## Deployment

The site can be deployed as a static website, including on Cloudflare Pages. There is no build command. Before submitting the sitemap to search engines, replace the `YOUR-DOMAIN-HERE` placeholder in `sitemap.xml` and `robots.txt` with the real production domain.

## Testing notes

Use current Chrome, Edge, Firefox and Safari, and check a real phone and tablet before launch. The motherboard planners are intentionally educational and conceptual; they are not engineering or manufacturer compatibility certification tools.
