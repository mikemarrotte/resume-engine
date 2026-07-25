# Résumé Engine

A single-file, browser-only résumé builder for people who know their work cold but have a hard time saying it concisely. Guided onboarding turns rambling into tight, verifiable bullets; a Studio organizes every version into per-opportunity folders; and one click exports a clean, one-page PDF.

No account. No server. No build step. Your data lives only in your browser and never leaves your machine.

![status](https://img.shields.io/badge/status-v1-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## Why

Most résumé tools are either rigid templates or blank pages. Neither helps the person who *has* the substance but over-explains it. This one is built around that problem:

- **Onboarding constrains you** — one line, one verb, one number at a time.
- **The Studio treats each application as a folder**, so tailoring a résumé for a new role never mangles the one that's already working.
- **WYSIWYG to the pixel** — what fits on screen fits on the page.

## Features

- **Onboarding** — upload an existing PDF (text extracted locally, in-browser) *or* answer a short guided intake. Re-run any time.
- **Studio hub** — builds grouped into opportunity folders; ★ a working final per opportunity; duplicate to branch the next one.
- **Inline editing** — click any text on the résumé and type. An Adobe-style Properties panel handles format, styling, and structure.
- **5 formats × 5 design variables** — Signal, Ledger, Split, Marquee, Mono, each mixable via *title / voice / marks / field / ink / stamp* for a wide range of looks.
- **One-page guarantee** — a live page-1 marker and a "Fit page" button; print output is clamped to a single page.
- **Export** — image-perfect PDF straight to Downloads, vector/selectable PDF via the print dialog, or raw JSON for backup/re-import.
- **Refine (Review Room)** — a flashcard pass of sharpening questions that can write straight back onto the résumé.
- **Help/Wiki** — built-in docs, reachable from anywhere.

## Run it

It's one file. Any of these work:

```bash
# just open it
open index.html            # macOS
xdg-open index.html        # Linux

# or serve it (recommended — some browsers restrict file:// features)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Needs internet on first load for CDN libraries (React, Tailwind, fonts, jsPDF, pdf.js, html2canvas).

## How it's built

A single `index.html`: React (via in-browser Babel) + Tailwind (CDN). All state persists to `localStorage`. There is no backend and no telemetry. The only network calls are the CDN library/font fetches — none of your content is transmitted.

## Add a template

Templates are plain React components registered in one array. To add one:

1. Write a component `function MyTemplate({ d, accent, vars, F }) { ... }` that renders `d` (the résumé data) onto white paper. Copy `SignalTemplate` as a starting point.
2. Register it in the `TEMPLATES` array:
   ```js
   { id: 'mine', name: 'Mine', desc: 'One-line description', comp: MyTemplate }
   ```
3. It automatically appears in the format picker, the Studio thumbnails, and the design variables.

The data shape (`resume-data.json`) is documented by the `BLANK_DATA` object near the top of the script.

## Roadmap

- **Cover letters** — a second build type in the same Studio, with shared styling.
- **More templates** — the registry is ready; contributions welcome.
- **AI-assisted PDF parsing** — today the PDF importer extracts text for reference and auto-fills email/phone; smarter structuring is a natural next step (bring-your-own key).

## Privacy

Static HTML. Your résumé content is never uploaded. Clearing browser data clears your builds — use **Export JSON** to keep backups.

## License

MIT — see [LICENSE](LICENSE).
