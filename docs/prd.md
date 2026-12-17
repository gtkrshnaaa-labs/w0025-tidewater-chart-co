# Product Requirements Document: Tidewater Chart Co.

- Repository: `w0025-tidewater-chart-co`
- Concept: Nautical chart and coastal map print shop
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Hydrographic chart studio with sea-glass paper, deep hydro ink, sounding numbers, and buoy orange

## 1. Product Summary
Tidewater Chart Co. is a design stock nautical chart shop with a chart folio, reading guide, chandlery visit details, logbook journal, and chart tube tray.

## 2. Goals
- Present charts with scale, region, format, and edition.
- Explain datum, soundings, and compass roses plainly.
- Support a chart tray, saved favourites, and quick look.
- Create a precise hydrographic identity with strong cartographic composition.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Sailors, coastal walkers, map collectors, and design-conscious visitors drawn to working charts.

## 5. Brand and Visual Direction
Sea-glass paper, deep hydro ink, tidal blue, buoy orange accents, Bricolage Grotesque display with IBM Plex Mono labels, neatline frames, coordinate ticks, and sounding motifs. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/charts.html` | Chart folio catalog with search, filters, and charts |
| `pages/charts/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/reading.html` | Reading Charts |
| `pages/visit.html` | Chandlery |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Scale, Region, Format, Edition), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent chart tube tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `tidewater-chart-co` for favorites and chart tube tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.TidewaterChartApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-tidewater-chart-co/VERIFICATION.md`.
