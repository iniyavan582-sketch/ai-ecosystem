# AI Atlas — AI tools, research & concepts

A lightweight, responsive AI discovery website built with plain HTML, CSS and JavaScript. No framework, build step, API key or analytics is required.

## Run it

1. Extract `AI-Atlas-Website.zip`.
2. Open `index.html` in a modern browser.
3. The site starts with an offline starter directory and attempts to load the community-maintained 512-tool JSON catalog when online access and cross-origin access are available.

For a local development server (recommended for reliable JSON imports and browser behavior):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser from this folder.

## Features

- Search and filter AI tools by category, pricing label and open-source status.
- Save favorite tools (stored in your browser where local storage is available).
- Compare up to three tools side-by-side.
- Export the current results as CSV.
- Import a JSON tool list (an array, or an object containing a `tools` array).
- Read selected recent research papers, a concept glossary, learning paths and example project stacks.
- Responsive dark/light theme.

## Catalog and accuracy notes

The live catalog source is `https://docs.aliammari.dev/api/tools.json`. Its published snapshot identifies 512 records and an update date of 13 December 2026. The catalog is community-maintained and carries a CC0 notice at its source repository. The website does not claim to list every AI product in existence.

If the browser cannot load the external JSON catalog, it uses the curated offline starter list embedded in `index.html`. Pricing and product terms change frequently. A missing price label means the source did not provide one; it does not mean the product is free. A project marked open-source may still charge for hosted services, compute or support.

Research cards are selected examples from December 2026 preprints. Preprints may be revised and are not necessarily peer-reviewed. The website links to original arXiv records so readers can check methods, limitations and author claims.

## Publish it

This is a static site. Upload the extracted folder to GitHub Pages, Netlify, Cloudflare Pages or another static host. No server-side code is needed. For live catalog refresh, the host/browser must allow the external JSON request.
