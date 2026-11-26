---
name: html-demo
description: >-
  Create self-contained interactive HTML UI/UX demos and prototypes that open
  directly via file:// without starting an HTTP server. Automatically stores
  demos under ~/artifacts/<app-or-design-system>/ using the matching design
  system tokens. Use when asked for an HTML demo, UI/UX prototype, interactive
  artifact preview, or design walkthrough.
---

# HTML Demo Skill

Build single-file, self-contained interactive `.html` demos for UI/UX review.

## Core Rules

1. **No HTTP server**: Never start `python -m http.server`, `npx serve`, Vite, or any local dev server. Every demo must open and run directly from disk via `file://`.
2. **Single self-contained HTML file**: Inline all CSS, JS, and vector graphics (inline SVG icons, diagrams, QR matrices) so the file works offline with zero broken assets, external CDN dependencies, or CORS errors under `file://` opaque origins.
3. **Default output directory (`~/artifacts/`)**: Always write demos under `~/artifacts/<folder>/<slug>.html` unless the user specifies another path. Create missing parent directories automatically.
4. **Automatic subfolder routing by app / design system**:
   - First inspect existing subfolders in `~/artifacts/` to reuse established design-system or app buckets (for example, matching the workspace's app family or design system folder rather than creating duplicate folders).
   - If the matched folder contains design tokens (such as `tokens.json` or `tokens.css`), read and apply those exact surface, primary, text, hairline, and radius tokens.
   - If no matching folder exists yet, create a lowercase kebab-case folder named after the app or design system: `~/artifacts/<app-or-design-system>/<slug>.html`.
   - Use clean, space-free kebab-case filenames so `file://` links never need percent-encoding.

## Demo Craft Guidelines

- **Separate harness from app canvas**: Place scenario switchers, theme toggles (Dark/Light), locale toggles, and viewport toggles (e.g. Phone 390px / Desktop wide) in a compact control bar outside the simulated app frame so the app canvas stays faithful to the real UI.
- **Real interactivity**: Buttons, sheets/modals, form inputs, live validation, error states, and state transitions should work in JS rather than rendering static screenshots.
- **Faithful UI/UX**: Match the target app's component hierarchy, spacing, radii, and concise real copy. Avoid filler slogans or prose that narrates the interface.
- **Deliverable**: Return a clickable `file://` link to the generated `.html` file and list the interactive scenarios included.
