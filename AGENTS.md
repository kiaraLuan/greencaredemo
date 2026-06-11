# Project Architecture

## Overview

Single-file static HTML landing page. No framework, no build tooling, no dependencies beyond Google Fonts (loaded from CDN).

## Key Files

```
index.html      — The entire site: HTML structure, CSS (in <style>), JS (in <script>)
README.md       — Setup and project description
```

## Design System (CSS Variables in `:root`)

| Variable     | Purpose                        |
|--------------|--------------------------------|
| `--forest`   | Primary dark green (#0d2117)   |
| `--moss`     | Mid-dark green (#1e4030)       |
| `--fern`     | Action/accent green (#2f6147)  |
| `--sage`     | Soft green (#7aaa8a)           |
| `--gold`     | Warm accent (#c8a96e)          |
| `--rust`     | Badge accent (#b85c38)         |
| `--parchment`| Background (#faf7f2)           |
| `--cream`    | Light section bg (#f5f0e8)     |
| `--fog`      | Subtle grey-green (#e8ede6)    |

## Fonts

- **Fraunces** (serif, display) — section headings and product names. Optical-size aware, italic for emphasis.
- **DM Serif Display** (serif) — logo, large numerals, stat figures.
- **Instrument Sans** (sans) — all body text, navigation, UI labels.

## JavaScript Behaviour

All JS is in a single `<script>` at the bottom of `index.html`:

- **Nav scroll effect** — adds `.scrolled` class after 30px scroll via `window.scroll` listener
- **Mobile menu** — toggles `.open` on hamburger button and overlay `<div>`; locks body scroll
- **Scroll reveal** — `IntersectionObserver` adds `.visible` to `.reveal` elements at 12% threshold
- **Testimonial drag-scroll** — mouse drag gesture on the horizontal scroll container
- **Email form** — simulated async submit with 1.2s delay, success/reset states
- **Hero card entrance** — JS-driven stagger animation on `.hero-card` elements at page load

## Coding Conventions

- CSS is written in logical sections with `/* ─── SECTION ─── */` banners
- No class names use BEM — flat, semantic naming preferred
- Animations use `transform` and `opacity` only (GPU-composited)
- All interactive states (hover, focus, loading, success, error) are implemented
- Mobile breakpoints at 1024px (tablet) and 768px (phone)
- No emojis in UI — SVG icons only

## Non-Obvious Decisions

- Grain texture is applied via a fixed `body::before` pseudo-element using inline SVG `feTurbulence` — avoids an external image request and does not affect scroll performance
- Testimonial scroll uses `pointer-events` and manual drag instead of a carousel library to stay dependency-free
- The hero grid hides the right column on mobile (`display:none`) rather than collapsing it, since the cards are purely decorative on small screens
- `html { scroll-behavior: smooth }` handles all anchor-link scrolling natively with no JS required
