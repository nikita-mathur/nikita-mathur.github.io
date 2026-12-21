---
name: Portfolio Site Redesign
description: Use when Nikita asks to redesign, restyle, rebuild, or take design inspiration from another website for her personal portfolio site (nikita-mathur.github.io).
---

# Portfolio Site Redesign

Use this skill whenever Nikita shares a reference website (or a description of a
look) and wants her personal portfolio site redesigned or updated to take
inspiration from it.

## Site snapshot

- **Repo**: `nikita-mathur.github.io` — deployed as static GitHub Pages from the
  repo root. No build step, framework, or package manager in the repo.
- **Pages**: `index.html` (Home / About), `portfolio.html` (Portfolio)
- **Assets**: `styles.css`, `avatar.jpg` (~3.8 MB — do not duplicate; compress
  only if asked), `site_libs/` (Bootstrap 3, jQuery 1.11, Font Awesome 5,
  highlight.js, navigation tabsets)
- **Generator**: Both HTML pages have `<meta name="generator" content="pandoc">`
  and R Markdown / rmarkdown artifacts (navbar, tabsets, MathJax loader). They
  were likely knitted from `.Rmd` sources that are not in this repo.
  - If Nikita expects to re-knit later, ask whether source `.Rmd` files exist —
    hand edits to the HTML will be overwritten by a future knit.
  - Otherwise, treat the HTML as the source of truth and edit it directly.
- **Person**: Nikita Mathur — advertising graduate student at UT Austin; career
  focus is Account Planning with an interest in analytics; 3 years in account
  management at advertising agencies in India.
- **Brand**: burnt orange `#bf5700` links/nav on white background.
- **Nav**: left — Home (`index.html`), Portfolio (`portfolio.html`); right —
  email, GitHub, LinkedIn icons.
  - Email: `nikita.mathur0612@gmail.com`
  - GitHub: `https://github.com/nikita-mathur` (index) /
    `https://github.com/nikita-mathur/nikita-mathur.github.io` (portfolio)
  - LinkedIn: `https://www.linkedin.com/in/mathur-nikita/` (opens in a new tab)

## Workflow

1. **Clarify scope if ambiguous**: full redesign vs. home page only vs. tweak
   (e.g., typography/color only). If Nikita has not said whether content can
   change, keep her copy intact and change only presentation.
2. **Inspect the reference site** using the browser tools or `webfetch`.
   Extract, in concrete terms:
   - layout structure and section order
   - color palette (hex values) and light/dark treatment
   - typography (families, weights, scale, heading style)
   - spacing, borders, radii, shadows, imagery treatment
   - motion/interaction patterns (hover, scroll, transitions)
   - responsive behavior if visible
3. **Map the reference onto Nikita's content** — describe the plan in a few
   bullets before making large changes (especially if restructuring pages).
4. **Implement** in `index.html`, `portfolio.html`, and `styles.css`.
   - Prefer editing `styles.css` plus minimal markup changes over rewriting the
     whole HTML from scratch; the pages are full of generated boilerplate.
   - Preserve every existing link, identity detail, and the `avatar.jpg` image.
   - Keep navigation between `index.html` and `portfolio.html` working.
   - If a major rewrite is genuinely cleaner, keep the current files recoverable
     via git (the repo has history) and call out what changed.
5. **Preview locally** to verify:
   ```sh
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000/index.html` and
   `http://localhost:8000/portfolio.html`. Check desktop and a narrow/mobile
   viewport, hover states, and that the Portfolio link and icon links work.
6. **Report**: what changed, which files, anything left alone, and any
   placeholder details needing Nikita's input.

## Guardrails

- **Inspiration, not copying**: borrow layout, palette, typography, and feel.
  Do not copy the reference site's text, logos, images, or proprietary code.
  Never hotlink assets from the reference site — use local CSS, system/web
  fonts, or existing local assets.
- **Stay static and GitHub Pages–compatible**: plain HTML/CSS/JS, relative
  paths, no build tools, no npm install, no server-side code unless explicitly
  asked. Keep it deployable by committing to the repo root.
- **Don't break existing things**: keep `site_libs/` unless a dependency is
  provably unused; don't delete `portfolio.html` or the avatar.
- **Accessibility**: maintain readable contrast, alt text for the avatar, and
  keyboard-accessible nav.
- **Performance**: avoid adding large libraries or fonts unnecessarily; keep
  external requests minimal.
- **Known content issues** (fix if you're already editing that area or Nikita
  asks):
  - `index.html` / `portfolio.html`: the email `mailto:` is HTML-escaped with
    literal angle brackets (`mailto:&lt;...&gt;`), which can break the link.
  - `portfolio.html`: project entries are still template placeholders
    ("Project 1: Description", links to github.com / google.com).
  - `avatar.jpg` is ~3.8 MB; downscale/compress if page weight matters.
  - Navbar brand reads "My Site" on both pages.

## Definition of done

- Requested pages restyled in a way that clearly reflects the reference.
- Personal content, links, and avatar intact.
- Both pages load cleanly from a local static server with no broken internal
  links or missing assets.
- Readable and usable on mobile widths.
- Summary of changes shared with Nikita.

## Evolving this skill

When Nikita repeats a preference (e.g., "always keep the burnt orange",
"never use carousels", "always ask before changing copy"), add one line to the
relevant section here so it sticks next time.
