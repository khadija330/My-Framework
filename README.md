# SCOPE OSINT Map

**An interactive OSINT investigation workspace built around the SCOPE methodology — Scope, Collect, Observe, Pivot, Evidence.**

[Live Demo](https://YOUR_USERNAME.github.io/myframework/) · [Report an Issue](https://github.com/YOUR_USERNAME/myframework/issues) · [License: MIT](LICENSE)

---

## What It Does

SCOPE OSINT Map is a single-page, browser-based workspace for lawful OSINT investigations. It gives an investigator one place to:

- Browse a tree of OSINT tools organized by investigation stage
- Search the tree by tool name or task
- Save favorites and track which tools have been opened
- Follow a built-in investigation checklist with progress tracking
- Log findings with a confidence level and source URL
- Write case notes and export a report in one click
- Work in dark or light theme

Everything runs in the browser. There is **no backend, no build step, and no dependencies** — open `index.html` and go.

> **Warning — Ethical use:** This tool is for public data and lawful purposes only. Do not collect personal information without permission.

---

## The Mental Model

The whole project is built on two ideas:

**1. The SCOPE methodology** — every tool in the tree is filed under one of five investigation stages:

- **Scope** — define the question and boundaries
- **Collect** — gather public data (username, email, domain, image, crypto)
- **Observe** — verify and check (phishing, malware, AI content, archives)
- **Pivot** — move from one finding to the next (Maltego, graph analysis)
- **Evidence** — preserve and reference (directories, archives)

**2. Local-first state** — every action (findings, checklist, favorites, notes) is saved to `localStorage` under the key `scopePro`. Nothing leaves the browser.

If you understand these two ideas, you understand the entire app.

---

## Quick Start

### Option 1 — Just open it

```bash
git clone https://github.com/YOUR_USERNAME/myframework.git
cd myframework
