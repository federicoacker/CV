# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

Open `index.html` directly in a browser, or use a local dev server (e.g. VS Code Live Server extension) for auto-reload on save.

## Architecture

Single-page static CV. Two files drive everything:

- **index.html** — full CV structure: sidebar (`<aside>`) + main content area (`<main>`)
- **index.css** — all styling; no external CSS frameworks

### Layout

CSS Grid two-column layout (`320px | 1fr`) defined on `.cv-container`:

```
.cv-container
├── aside.sidebar        — photo, name/role, contact, skills, soft skills
└── main.main-content    — professional profile, education, projects, interests
```

At ≤768px the grid collapses to a single column (responsive breakpoint in index.css).

### Design tokens (plain CSS, no Tailwind)
- Accent / link / border color: `#3b82f6`
- Sidebar background: `#1f2937`
- Card component: `.card` class used in education and projects sections
