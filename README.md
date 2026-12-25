<div align="center">

<a href="https://cypher-stark.github.io/">
  <img src="./assets/portfolio-banner.svg" width="900" alt="cypher-stark.github.io — StarrK Portfolio"/>
</a>

<br/>

<p>
  <a href="https://cypher-stark.github.io/"><img src="https://img.shields.io/badge/LIVE%20PORTFOLIO-0b1220?style=for-the-badge&logo=googlechrome&logoColor=38bdf8" alt="Live Site"/></a>
  <a href="#how-this-portfolio-repo-works-step-by-step"><img src="https://img.shields.io/badge/HOW%20IT%20WORKS-0b1220?style=for-the-badge&logo=readthedocs&logoColor=ff7b29" alt="How It Works"/></a>
  <a href="https://github.com/cypher-stark/cypher-stark.github.io/actions/workflows/pages/pages-build-deployment"><img src="https://img.shields.io/badge/GITHUB%20PAGES-0b1220?style=for-the-badge&logo=githubactions&logoColor=4ade80" alt="GitHub Pages"/></a>
</p>

</div>

# cypher-stark.github.io

My personal student engineering portfolio — built as a **single zero-dependency `index.html`** (inline CSS + vanilla JS) and hosted automatically on GitHub Pages.

**Live site:** https://cypher-stark.github.io/

---

## How This Portfolio Repo Works (Step-by-Step)

```mermaid
flowchart LR
  E["1. Edit index.html (HTML + CSS + Vanilla JS)"] --> G["2. git push origin main"]
  G --> P["3. GitHub Pages pages-build-deployment"]
  P --> L["4. Live CDN at https://cypher-stark.github.io/"]
  L --> U["5. Visitor clicks OS tabs -> Dynamic command + 1-click Copy"]
```

1. **Step 1 — Zero-Build Single-File Architecture ([`index.html`](./index.html)):**
   - All layout, CSS custom properties (`--bg`, `--panel`, `--accent`), responsive project cards, and animations live inside one self-contained `index.html` with zero `npm install`, bundler, or external CSS framework.
2. **Step 2 — Interactive OS Command Switcher & Clipboard (`<script>` in `index.html`):**
   - Selecting `macOS / Linux` vs `Windows` swaps the clone & launch command dynamically in the DOM and wires the **Copy command** button via `navigator.clipboard.writeText()`.
3. **Step 3 — Automatic GitHub Pages CD (`pages-build-deployment`):**
   - Pushing to `main` triggers GitHub Pages' automatic static build & deployment workflow, updating `https://cypher-stark.github.io/` worldwide in ~1 minute.

## Project Cards Featured on the Site

| Project | Highlights | Live Link |
| :--- | :--- | :--- |
| **CampusKit** | Student Super-Repo (First-Page Problem Window, Offline PDF `<250KB`, VivaGrill, CGPA-ROI, InternShield) | [Open App →](https://cypher-stark.github.io/campuskit/) |
| **JARVIS Assistant** | Cross-platform Voice AI (`Win/macOS/Linux`), PyQt6 HUD, 3D Orb & native Android app | [GitHub Repo →](https://github.com/cypher-stark/jarvis-assistant) |
| **Flashcard Study App** | Pure-Python + SQLite Leitner spaced-repetition app (`run.sh` / `run.bat`) | [Live Demo →](https://cypher-stark.github.io/flashcard-study-app/) |

## Edit & Publish Locally

```bash
git clone https://github.com/cypher-stark/cypher-stark.github.io.git
cd cypher-stark.github.io
# edit index.html, preview directly in browser
git add . && git commit -m "Update portfolio" && git push origin main
```
