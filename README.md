# Spa & Beauty — Header Project

A responsive landing page hero section built as part of a fullstack development bootcamp. The project focuses on semantic HTML structure, BEM naming methodology, and modular SCSS architecture.

**Live Demo:** https://oussama-samni.github.io/spa-beauty-header/

---

## Preview

The page features a two-column layout with a spa/wellness aesthetic:
- Left column — hero content, CTA buttons, and stats cards
- Right column — client review cards overlaid on a hero image

---

## Built With

- **HTML5** — semantic markup
- **SCSS** — modular 7-1 architecture
- **Vite** — development server and build tool
- **BEM** — naming methodology for CSS classes
- **Google Fonts** — Poppins (400, 500, 600, 700, 800, 900)

---

## Project Structure

```
├── index.html
├── main.js
├── vite.config.js
├── img/
└── sass/
    ├── style.scss
    ├── abstracts/
    │   ├── _variables.scss     # colors, typography, breakpoints
    │   ├── _mixins.scss        # reusable mixins
    │   ├── _functions.scss     # helper functions
    │   └── _placeholders.scss  # silent classes
    ├── base/
    │   ├── _reset.scss         # CSS reset
    │   ├── _typography.scss    # base type styles
    │   └── _animations.scss    # keyframes
    ├── layout/
    │   ├── _header.scss
    │   ├── _navbar.scss
    │   ├── _container.scss
    │   ├── _footer.scss
    │   └── _body.scss
    ├── components/
    │   ├── _buttons.scss
    │   └── _hero.scss
    └── pages/
        └── _home.scss
```

---

## Features

- Sticky header with logo, navigation, and action buttons
- Dropdown navigation menu with smooth transition on hover
- Animated underline effect on nav links
- Two-column hero section with CSS gradient background
- Glassmorphism review cards with `backdrop-filter`
- Stats section with icon wrappers
- CTA buttons with hover transitions
- Decorative background image with blur and opacity effects

---

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Deploy to GitHub Pages
npm run deploy
```

---

## Color Palette

| Token | Value | Usage |
|---|---|---|
| `$color-primary` | `#A9D6CB` | Teal — accents, backgrounds |
| `$color-secondary` | `#264065` | Dark blue — text, buttons |
| `$color-text` | `#909090` | Body text |
| `$color-bg` | `#faf8f5` | Left section background |
