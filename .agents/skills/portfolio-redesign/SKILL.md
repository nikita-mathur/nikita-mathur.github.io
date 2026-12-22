---
name: Portfolio Site Redesign
description: Use when the user asks to redesign, restyle, rebuild, or take design inspiration from another website for their personal portfolio site (nikita-mathur.github.io).
---

# Portfolio Site Redesign

Use this skill whenever the user shares a reference website (or a description of a
look) and wants their personal portfolio site redesigned or updated to take
inspiration from it.

## About the user/owner
- **Person**: Nikita Mathur
- Email: `nikita.mathur0612@gmail.com`
- GitHub: `https://github.com/nikita-mathur`
- LinkedIn: `https://www.linkedin.com/in/mathur-nikita/`
- Read remaining details from @projects/nikita_mathur_resume.pdf
- Read all cover letters in @projects/cover_letters
- For portfolio/past work, refer to remaining directories/files in @projects/

## Site snapshot
Site snapshot in the `main` branch is thoroughly outdated.

- **Repo**: `nikita-mathur.github.io` — deployed as static GitHub Pages from the
  repo root. No build step, framework, or package manager in the repo.
- **Pages**: `index.html`: the landing webpage (Home / About)
- **Assets**: `avatar.jpg` (~3.8 MB — do not duplicate; compress
  only if asked), `site_libs/` (Bootstrap 3, jQuery 1.11, Font Awesome 5,
  highlight.js, navigation tabsets).
- **Remaining files**: dispensable, your responsibility!

## Workflow

1. **Clarify scope if ambiguous**: full redesign (typical) vs. home page only
   vs. tweak (e.g., typography/color only, typically only when incrementally
   making changes after an already done full redesign).
2. **Inspect the reference site** using the browser tools or `webfetch`.
   Extract, in concrete terms:
   - layout structure and section order
   - color palette (hex values) and light/dark treatment
   - typography (families, weights, scale, heading style)
   - spacing, borders, radii, shadows, imagery treatment
   - motion/interaction patterns (hover, scroll, transitions)
   - responsive behavior if visible
3. **Map the reference onto user's profile** — describe the plan in a few
   bullets before making large changes (especially if restructuring pages).
4. **Implement** `index.html` as the main landing page, the rest is up to you
   and is your responsibility to maintain as the user is not conversant with
   web development.
   - Ensure personal and professional details on the implemented website are
     correct and up-to-date with the resume at a minimum.
5. **Preview locally** to verify:
   ```sh
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000/index.html` and
   `http://localhost:8000/portfolio.html`. Check desktop and a narrow/mobile
   viewport, hover states, and that the links work.
6. **Report**: what changed, which files, anything left alone, and any
   placeholder details needing the user's input.

## Guardrails

- **Inspiration, not copying**: borrow layout, palette, typography, and feel.
  Do not copy the reference site's text, logos, images, or proprietary code; 
  add placeholders instead, if needed. Never hotlink assets from the reference
  site — use local CSS, system/web fonts, or existing local assets.
- **Stay static and GitHub Pages–compatible**: plain HTML/CSS/JS, relative
  paths, no build tools, no npm install, no server-side code unless explicitly
  asked. Keep it deployable by committing to the repo root.
- **Don't break existing things**: keep `site_libs/` unless a dependency is
  provably unused; don't delete the avatar.
- **Accessibility**: maintain readable contrast, alt text for the avatar, and
  keyboard-accessible nav.
- **Performance**: avoid adding large libraries or fonts unnecessarily; keep
  external requests minimal.
- **Known content issues** (may be fixed already, or fix if you're already
  editing that area or if the user asks):
  - `index.html` / `portfolio.html`: the email `mailto:` is HTML-escaped with
    literal angle brackets (`mailto:&lt;...&gt;`), which can break the link.
  - `portfolio.html`: project entries are still template placeholders
    ("Project 1: Description", links to github.com / google.com).
  - `avatar.jpg` is ~3.8 MB; downscale/compress if page weight matters.
  - Navbar brand reads "My Site" on both pages.

## Definition of done

- Requested pages restyled in a way that clearly reflects the reference.
- Personal content, links, and avatar intact and/or improved, updated per
  all assets in @projects/.
- All pages load cleanly from a local static server with no broken internal
  links or missing assets.
- Readable and usable on mobile widths.
- Summary of changes shared with the user.
- Committing when the user is satisfied or asks to commit.

