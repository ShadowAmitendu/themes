# ui/themes — Real-World UI Design System & Theme Showcase

Interactive, zero-dependency gallery of **132 curated real-world UI design systems, CSS frameworks, developer color palettes, retro OS/terminal interfaces, and editorial web aesthetics**, rendered live in both **Light** and **Dark** modes with authentic typography and an interactive **Component Showcase Dialog**.

Built with vanilla HTML, CSS, and JavaScript—no bundler or build step required.

## Features

- **132 Real-World UI Themes**: Faithful visual systems covering enterprise design languages, SaaS products, Tailwind/utility frameworks, classic desktop OS kits, pixel/DOS terminals, tactile surfaces, and editorial publications.
- **Dual Light & Dark Modes Everywhere**: Every theme includes both `[data-ui-mode="light"]` and `[data-ui-mode="dark"]` tokens, with per-card toggles, modal preview toggles, and a global navbar switch.
- **Radial View Transition Toggle**: Global, per-card, and dialog mode switches animate smoothly from the clicked button via the View Transitions API (`clip-path` radial wipe) with graceful fallback.
- **Interactive Component Showcase Dialog**: Click **Components** on any card (or deep-link via URL query parameters) to inspect and interact with common UI widgets styled to that system's actual design specs:
  - Buttons (`Primary`, `Secondary`, `Ghost`, `Disabled`) and status pills
  - Text inputs, select dropdowns, checkboxes, radio buttons, and switches
  - Breadcrumbs, interactive tab panels (`Overview`, `Tokens`, `Activity`), alert callouts, and progress bars
  - KPI stat cards, user avatar rows, token tables, and dialog footer actions
- **Authentic Per-Theme Typography**: Loads each system's upstream display, UI, or monospace typeface (`Mona Sans`, `Geist` / `Geist Mono`, `IBM Plex Sans` / `Mono`, `Pixelated MS Sans Serif`, `Chicago`, `Monaco`, `Perfect DOS VGA 437 Win`, `et-book`, `Press Start 2P`, `Play`, `Neucha`, `Patrick Hand SC`, and more).
- **Fast Search & Keyboard Shortcuts**: Press `/` or `Ctrl+K` (`Cmd+K` on macOS) to search by theme name, category, font, description, or domain; press `Esc` to close dialogs.

## Categories

| Category | Count | Examples |
| :--- | ---: | :--- |
| **Design Systems** | 29 | Material Design 2 & 3, Apple HIG, Fluent 2, IBM Carbon, Primer, Polaris, Atlassian, Ant Design, Spectrum, GOV.UK, BBC GEL |
| **SaaS & Product** | 27 | Linear, Geist, Stripe, shadcn/ui, Raycast, Supabase, Notion, Mantine, Resend, PostHog, Figma, Vercel/Next.js, Arc |
| **CSS Frameworks** | 20 | Tailwind v4, daisyUI, Bootstrap 5, Bulma, Pico CSS, Skeleton, HeroUI, Chakra UI, Shoelace, Open Props, Beer CSS |
| **Editor & Color Themes** | 24 | Catppuccin, Tokyo Night, Dracula, Nord, Gruvbox, One Dark Pro, Rosé Pine, Solarized, Monokai, Kanagawa, Night Owl |
| **Retro & Terminal** | 15 | Windows 98 (`98.css`), Windows XP (`XP.css`), Windows 7 Aero, Classic Mac OS (`system.css`), NES.css, PSone.css, TuiCss, BOOTSTRA.386 |
| **Editorial & Tactile** | 17 | Neumorphism, Glassmorphism, Gumroad Neo-Brutalism, PaperCSS, Tufte CSS, Substack, Flexoki, Hacker News, Stripe Press, FT Origami |

## Quick Start

Serve the repository locally with any static HTTP server (needed only if serving over `http://` cleanly across features):

```bash
# Python 3
python -m http.server 8473

# or Node.js
npx serve .
```

Then open [http://localhost:8473](http://localhost:8473) in your browser.

### Deep Linking

You can open any specific theme showcase dialog directly in Light or Dark mode using query parameters:

```text
/?theme=win98&mode=light
/?theme=carbon&mode=dark
/?theme=neumorphism&mode=dark
/?theme=papercss&mode=light
```

- `theme` — matches the theme `id` (for example `md3`, `carbon`, `shadcn`, `win98`, `systemcss`, `nes`, `neumorphism`, `gumroad`, `tufte`).
- `mode` — `light` or `dark`.

## Project Structure

```text
.
├── index.html   # Gallery layout, search/category controls, component showcase modal, and 132 theme definitions
├── app.css      # Shell styles, View Transitions radial theme wipe, per-theme tokens, and dialog widget UI specs
└── README.md    # Project overview and usage guide
```

## Notes on Fonts & External Links

- Each theme card links directly to the corresponding project, framework, or palette homepage (`rel="noopener noreferrer"`).
- Fonts are loaded via curated Google Fonts imports and upstream open-source project webfonts defined in `app.css`.
