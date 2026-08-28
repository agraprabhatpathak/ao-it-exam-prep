# AO-IT Exam Console — IIM Udaipur

A single self-contained `index.html` with:
- **Strategy** — a 36-hour plan tailored to your background (skim what you already know from 10 years of hands-on IT; drill Networks/Security/Cloud/ITIL, which are pure theory).
- **Study Notes** — compressed, exam-focused notes for all 13 syllabus modules, each tagged with a priority LED (red = drill it, teal = you likely know it).
- **Quiz** — 286 MCQs across all 13 modules with explanations, module filters, and a "no repeat until the pool is exhausted" session tracker (persisted in the browser via localStorage).

## Host it on GitHub Pages (2 minutes)

1. Create a new repository on GitHub (or reuse an existing one) — e.g. `ao-it-exam-prep`.
2. Upload `index.html` to the root of that repository (drag-and-drop on github.com works, or `git add`/`commit`/`push`).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`, then **Save**.
5. Wait ~1 minute, then open the URL GitHub shows you (usually `https://<your-username>.github.io/<repo-name>/`).

No build step, no dependencies to install — it's plain HTML/CSS/JS and loads two Google Fonts from a CDN.

## Local use right now (no GitHub needed)

Just double-click `index.html` — it runs fully offline in any browser (Google Fonts will silently fall back to system fonts if you're offline).

Good luck with the exam.
