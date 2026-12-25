# Finals in Three Sheets

### 300 slides. 3 sheets. One plan.

Finals week is not a knowledge problem — it's a *where do I even start* problem.
**Finals in Three Sheets** turns one course syllabus into a revision system a student can actually finish:

| Sheet | What it does | Why it works |
|---|---|---|
| **1 · Knowledge Map** | Every topic grouped by chapter, with tick-off progress | You can *see* the whole course — and see yourself finishing it |
| **2 · High-Yield Questions** | Self-test prompts generated for every topic | Retrieval practice beats re-reading; if you can't say it out loud, you don't know it |
| **3 · Mistake Log** | Wrong answer → why you missed it → correct idea | Every error becomes free points on the real exam |

Plus a **day-by-day plan** that spreads topics across the days left and protects the final day for mistakes + mock questions (no new topics, sleep early), and a **60-second random-question self-test**.

**Try it in 10 seconds:** open `index.html`, hit **“Try the 10-second demo”** — a full Data Structures course loads, generates, and plans itself.

## Why students will actually use it
- **Zero friction:** no account, no install, no upload. One static file; works offline.
- **Private by design:** notes never leave the browser (`localStorage` only).
- **Printable:** clean print/PDF view of the three sheets for the library desk.
- **Subject-agnostic:** plain-rule generation works for CS, biology, law — anything with a syllabus.

## Run it
Open `index.html` in any modern browser, or serve this folder with any static host (GitHub Pages works). No build step, no dependencies, no backend.

## How it works
Syllabus parsing splits `#` chapters and topic lines → question templates rotate per topic (explain / exam-trap / break-it) → the planner distributes topics over remaining days → progress, mistakes, and inputs persist in `localStorage`. All user text is HTML-escaped before rendering.

## Built for
Cosmo Hacks 2026 — Tech for Student & Community Life (**College/University division**).
AI tools helped write and debug the code; the project idea, three-sheet structure, feature design, and testing are the author's, who can explain how the code works.
