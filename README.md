# Bible in a Year

A chronological Bible reading plan, informed by the Reese Chronological Bible with
Psalm placements drawn from the Blue Letter Bible timeline. 261 reading days
(Mon–Fri cadence), one year, all in a single self-contained HTML file.

## What's in this folder

- **`index.html`** — the entire app. Open it in any modern browser and it works.
  No build step, no server, no backend. All progress (which days you've read,
  your notes, your journal entries) is saved to the browser's `localStorage`.
- **`README.md`** — this file.
- **`CLAUDE.md`** — deployment instructions for Claude Code (create repo, push,
  enable GitHub Pages).

## How it works

- **261 reading days** arranged chronologically across the year.
- **Passage-aware reflection prompts** — the day's prompt adapts to what you
  read (a Psalm, a prophecy, a narrative, an epistle, etc.).
- **Streak tracking, journal, export to Markdown, print view.**
- **Dark/light theme, swipe nav on mobile, keyboard shortcuts.**
- **localStorage-only** — your data never leaves your browser. Clearing site
  data wipes your progress.

## Hosting on GitHub Pages

Because it's a single static file with no server dependencies, GitHub Pages is
ideal. See `CLAUDE.md` for exact steps.

## Caveats

- **Data portability:** progress is tied to the browser you use. The app's
  Export / Import buttons let you move it between devices.
- **File size:** `index.html` is ~2.7 MB because all components, styles, and
  the reading-plan data are inlined. First load downloads it once; after that
  the browser caches it.
- **No tracking, no analytics, no external calls** at runtime.
