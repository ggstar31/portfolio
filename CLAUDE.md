# CLAUDE.md

## Project Overview

Personal portfolio website for **Harsha Kalbalia** — a single-page, static HTML site showcasing GTM work across three VC-backed startups (OLake/Datazip, The Money Club, Mudrex), an AI projects section, and an about/contact section.

## Tech Stack

- **Pure HTML/CSS/JS** — no build tools, no frameworks, no dependencies
- **Fonts**: Google Fonts (Poppins for headings, Inter for body)
- **Styling**: All CSS is inline in `<style>` within the HTML file
- **JavaScript**: Inline `<script>` at the bottom of the HTML file

## File Structure

- `index.html` — the entire site (HTML + CSS + JS in one file)
- `README.md` — repo description
- `CLAUDE.md` — this file

## Design System

### Color Palette (CSS custom properties on `:root`)
- **Background tiers**: `--bg` (#0a0908) → `--bg5` (#272220), darkest to lightest
- **Borders**: `--bdr` (#2a2520), `--bdr2` (#3a3430)
- **Text**: `--tx` (#eae6e0 primary), `--tx2` (#9a938a muted), `--tx3` (#5e5851 faint)
- **Accent (terra cotta)**: `--terra` (#c2602a), `--tl` (#d97b48 lighter), `--td` (#a04d1e darker), `--tg` (12% opacity glow)

### Typography
- Headings: `var(--hd)` = Poppins, 600-700 weight
- Body: `var(--bd)` = Inter, 300-500 weight
- Responsive font sizes use `clamp()`

### CSS Class Naming Conventions
- Short abbreviated class names (e.g., `.nv` = nav, `.tx` = text, `.hd` = heading)
- Section prefixes: `.w-` (work), `.ai-` (AI section), `.ab-` (about), `.m-` (metrics), `.ap-` (approach)
- `.rv` = reveal-on-scroll element (observed by IntersectionObserver)
- `.s-tag`, `.s-hd`, `.s-desc` = shared section header components

## Page Sections

1. **Nav** — fixed top bar with logo, section links, contact CTA
2. **Video Overlay** — 45s intro video modal (placeholder)
3. **Hero** — name, role tagline, description, CTA buttons, SVG avatar with wave animation
4. **Metrics** — 4-column stat grid (3 GTM engines, 22 events, 1M+ users, 1500+ GitHub stars)
5. **Work** — 3 detailed project cards (OLake, The Money Club, Mudrex) with metrics sidebars
6. **Approach** — philosophy text with pull quote
7. **AI Work** — 3-column grid of AI side projects
8. **About** — two-column: bio text + structured details (education, achievements, tools, contact)
9. **Footer** — copyright + links
10. **AI Agent Widget** — floating chat button with panel (placeholder, not connected to a real AI backend)

## JavaScript Features

- **Scroll reveal**: IntersectionObserver adds `.v` class to `.rv` elements at 8% threshold
- **Video overlay**: `ov()` opens, `cv()` closes, progress bar auto-fills over ~45s
- **Agent chat panel**: `toggleAgent()` toggles visibility, `sendMsg()` echoes a placeholder response
- **Smooth scroll**: all `a[href^="#"]` links use `scrollIntoView`
- **Escape key**: closes video overlay and agent panel

## Development Notes

- The site is fully self-contained in one HTML file — no external JS/CSS files to manage
- All animations use CSS (`@keyframes fu`, `fi`, `float`, `wave`, `pulse`)
- Responsive breakpoints: 1024px (hide avatar, single-column about) and 768px (mobile layout)
- The SVG avatar is hand-coded inline with a waving hand animation
- The AI agent chat widget is a UI shell only — responses are hardcoded
- Film grain effect via `body::after` with an SVG noise texture at 2.5% opacity

## Contact Info (for reference in content)

- Email: harshakalbalia@gmail.com
- LinkedIn: linkedin.com/in/harshakalbalia/
