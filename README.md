# Avinash Vishwakumar — Portfolio & CV

Personal portfolio, CV, and project showcase for **Avinash Vishwakumar** — an engineering leader and data strategist based in Melbourne, Australia. Built as a dependency-free static site and published on GitHub Pages.

**Live site:** https://avinger27.github.io/cv/
**AI Readiness tool:** https://avinger27.github.io/cv/ai-readiness/

---

## Overview

This repository is a small static-site monorepo. It hosts three things behind a single GitHub Pages deployment:

1. **The portfolio site** (`/`) — a space/mission-themed CV covering professional summary, featured projects ("missions"), a work history ("flight log"), and industries served (consumer goods, supply chain, logistics, utilities).
2. **The AI Readiness Assessment** (`/ai-readiness/`) — a self-contained interactive tool that helps a business gauge how ready it is to adopt AI, with a conservative score and a remediation plan (Australia-focused).
3. **Technical deep dives** (`/My deep dives/`) — a small library of long-form engineering write-ups published as PDFs.

Everything is static HTML/CSS/JS and PDFs. There is **no build step, no server, and no runtime dependencies** — the browser loads the files directly.

---

## Repository structure

```
cv/
├── index.html            # Portfolio home page (bundled single-file build — see "Maintaining the portfolio")
├── headshot.jpg          # Portrait used by the portfolio
├── ai-readiness/
│   └── index.html         # AI Readiness Assessment — fully self-contained, zero external calls
├── My deep dives/
│   ├── Kubernetes 101.pdf
│   ├── Laravel ecommerce architecture.pdf
│   └── Warehouse-RDF-Design.pdf
└── README.md             # This file
```

---

## Sub-projects

### Portfolio home (`index.html`)

The landing page is an **exported, bundled build** produced with Wix (title `Bundled Page`; assets are inlined, which is why the file is large). Treat it as a build artifact: edit the design in the Wix editor and re-export, rather than hand-editing the minified bundle.

### AI Readiness Assessment (`ai-readiness/`)

A single-file web app that surveys a business and returns a readiness percentage plus a prioritised remediation roadmap. Key properties:

- **Private by design** — runs entirely in the browser. No data is stored, sent, or tracked; no cookies, no analytics.
- **Fully self-contained** — one `index.html` with no CDN or external dependencies, so it works offline and makes zero network calls.
- **Two tracks** — assesses *using AI tools* and *building AI in-house* separately, with conservative gate-capped scoring.
- **Context-aware** — tailors questions and rules to industry (healthcare, finance, government, retail, education, professional services) and to risk appetite / data sensitivity.
- **Outputs** — an executive summary, a projected "if you fix the must-fixes" score, a maturity breakdown, applicable Australian regulations with source links, and a downloadable/printable report.

Australia-focused; regulatory content is dated in-app and is general guidance, not legal advice.

### My deep dives (`My deep dives/`)

Long-form technical write-ups, currently:

- **Kubernetes 101** — container orchestration fundamentals.
- **Laravel ecommerce architecture** — designing an e-commerce platform on Laravel.
- **Warehouse RDF Design** — data-warehouse / RDF modelling.

---

## Running locally

No toolchain is required. Any static file server works; a language-agnostic option:

```bash
# from the repository root
python3 -m http.server 8000
# then open:
#   http://localhost:8000/                 -> portfolio
#   http://localhost:8000/ai-readiness/    -> AI Readiness tool
```

The `ai-readiness/index.html` file can also just be opened directly in a browser (`file://…`), since it has no external dependencies.

> Tip: serving over `http://localhost` rather than `file://` more closely matches production and avoids browser file-URL quirks.

---

## Deployment

The site is deployed via **GitHub Pages, served from the `main` branch (root)**.

1. Push changes to `main`.
2. In **Settings → Pages**, ensure **Source** is *Deploy from a branch*, branch **`main`**, folder **`/ (root)`**.
3. Pages rebuilds automatically; changes are usually live within a minute or two at `https://avinger27.github.io/cv/`.

Because every page is a self-contained static file, there is nothing to compile and no environment configuration. A custom domain can be added under Settings → Pages (add a `CNAME` DNS record and enable *Enforce HTTPS*).

---

## Conventions & housekeeping

Small practices that keep the repo tidy and predictable:

- **Add a `.gitignore`.** macOS `.DS_Store` files are currently tracked; ignore them:
  ```
  .DS_Store
  *.log
  .vscode/
  ```
  Then `git rm --cached .DS_Store` to stop tracking the existing one.
- **Keep the root page as a build artifact.** Don't hand-edit the bundled `index.html`; regenerate it from the Wix source so changes are reproducible.
- **Optimise binary assets** (headshot, PDFs) before committing to keep clone size reasonable. Consider [Git LFS](https://git-lfs.com/) if the PDF library grows.
- **Prefer hyphenated, lowercase paths** for new folders (e.g. `deep-dives/` rather than `My deep dives/`) to avoid space-and-case issues in URLs; update links if you rename.
- **One change per commit** with a short imperative message (e.g. `add AI readiness assessment app`).

---

## License & usage

- The **portfolio content, copy, branding, and `headshot.jpg`** are © Avinash Vishwakumar — all rights reserved.
- The **AI Readiness Assessment tool** is free to use and share.
- The **deep-dive documents** are shared for reference; please attribute if you reuse them.

---

## Contact

**Avinash Vishwakumar** — Melbourne, Australia
GitHub: [@Avinger27](https://github.com/Avinger27)
