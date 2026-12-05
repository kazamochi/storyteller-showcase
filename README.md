# Storyteller

**An All-in-One Creative Writing IDE for Long-Form Fiction — Built by a Solo Novelist & Developer.**

- **Engineering Showcase (Grok for Builders):** https://storyteller-jp.web.app/builders
- **Live Production App:** https://storyteller-jp.web.app

---

## About This Repository

Storyteller is an actively maintained, **closed-source** production web application.  
This repository serves as a public overview, screenshot gallery, and pointer for reviewers. For full engineering highlights and access instructions, please visit the **[Engineering Showcase](https://storyteller-jp.web.app/builders)**.

> **Note for Reviewers:** Storyteller currently uses a Japanese UI tailored to Japanese novelists. If possible, I would be deeply grateful if a Japanese-speaking reviewer could also take a look at the live product.

---

## Scale & Engineering Highlights

- **130,410+ lines of code** across **1,135 files** (`src/`), built and maintained by **1 solo developer**
- **Strict TypeScript** (0 errors) & **1,439 passing unit tests** across **330+ Vitest suites**
- **Local-First Architecture**: Instant IndexedDB persistence paired with differential Firebase cloud sync, 3-minute heartbeat session-lock leasing, and read-only shared viewing

---

## Live Production Screenshots

### Vertical Typesetting + Loop Structure + Inline DB
![Vertical Typesetting and Loop Structure](./screenshots/manuscript.jpg)

### Multi-Axis Timeline & Dual-Calendar Engine
![Multi-Axis Timeline](./screenshots/history.jpg)

### Interactive Tension-Curve Plot Designer
![Tension-Curve Plot Designer](./screenshots/structure.jpg)

### Automated Lineage & Family Tree Layout
![Family Tree](./screenshots/family-tree.jpg)

---

## Tech Stack

`React 19` · `TypeScript 5.5 (Strict)` · `Zustand 5` · `Tailwind CSS` · `IndexedDB` · `Firebase Auth / Firestore / Hosting` · `vis-timeline` · `@dnd-kit` · `Vitest` · `esbuild`
