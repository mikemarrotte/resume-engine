# Résumé Engine

**Don't draft. Just talk.** A résumé builder for people who know their work cold but
over-explain it. You point a coding agent at this repo, ramble about what you do, and it
writes a tight, quantified résumé for you. Then a single-file visual builder lets you
style it and export a clean one-page PDF.

No account. No server. No API keys. Your data lives only on your machine.

![status](https://img.shields.io/badge/status-v1-blue) ![license](https://img.shields.io/badge/license-MIT-green) ![agent-native](https://img.shields.io/badge/agent--native-AGENTS.md-6d8bff)

## The idea

The worst part of a résumé is the writing — the painstaking, self-conscious drafting.
So this tool doesn't make you do it. The AI you already use (Claude Code, Cursor, any
coding agent) becomes the drafting engine: it interviews you in plain conversation,
pushes for real numbers, tightens every line to one verb, and writes your content.
The app is the design studio on top.

## Quickstart (the good way — draft with an agent)

1. **Clone it and open it in your coding agent:**
   ```bash
   git clone https://github.com/mikemarrotte/resume-engine
   cd resume-engine
   ```
   Open the folder in Claude Code, Cursor, Cline — anything that reads `AGENTS.md`.
2. **Kick off the interview.** Tell your agent:
   > Read AGENTS.md and interview me to draft my résumé.
3. **Just talk.** Ramble about each role the way you'd tell a friend. The agent handles
   the discipline — verbs, numbers, one line each — and writes `resume-data.json`. It
   invents nothing and asks when it needs a fact.
4. **Open the builder.** Serve the folder so previews and PDF export work fully:
   ```bash
   python3 -m http.server 8000   # then visit http://localhost:8000
   ```
   In onboarding, hit **Load resume-data.json**, then pick a design and export.

Prefer not to use an agent? Onboarding also has a **Type it in by hand** form and a
**PDF import** — the tool works fully without any AI.

## Features

- **Agent-native drafting** — `AGENTS.md` / `CLAUDE.md` turn any coding agent into your
  résumé interviewer. Conversation in, tight résumé out.
- **Studio hub** — every résumé is a "build," grouped into opportunity folders (one per
  application). Star a working final per opportunity; duplicate to tailor the next.
- **Inline builder** — click any text to edit; 5 formats × 5 design variables for a wide
  range of looks; fixed one-page sheet with a "Fit page" control.
- **Export** — image-perfect one-page PDF to your downloads, vector/selectable PDF via
  the print dialog, or raw JSON to back up and re-import.
- **Field Manual** — built-in docs, reachable from anywhere.
- **Private by design** — a static HTML file. No backend, no telemetry; your content is
  never transmitted.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire app — builder, Studio, onboarding, wiki. Open or serve it. |
| `AGENTS.md` | The drafting-engine instructions your coding agent reads. |
| `CLAUDE.md` | Pointer to `AGENTS.md` for Claude Code. |
| `resume-data.example.json` | A full, valid example of the data the agent writes. |

## Add a template

Templates are plain React components in one array. Copy `SignalTemplate`, then register
your component in `TEMPLATES`:

```js
{ id: 'mine', name: 'Mine', desc: 'One-line description', comp: MyTemplate }
```

It automatically appears in the format picker, Studio thumbnails, and design variables.
The data shape is documented in `AGENTS.md` and by `BLANK_DATA` in `index.html`.

## Roadmap

- **Cover letters** — a second build type in the same Studio, same styling.
- **More templates** — the registry is ready; contributions welcome.
- **Richer agent loop** — round-trip refinement (agent edits, builder hot-reloads).

## License

MIT — see [LICENSE](LICENSE).
