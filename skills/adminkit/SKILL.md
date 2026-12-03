---
name: adminkit
description: Build or edit pages with AdminKit, the free Bootstrap 5 admin template (@adminkit/core). Use when a project imports @adminkit/core, links AdminKit's css/app.css and js/app.js, or the user asks for an AdminKit dashboard, page, chart, icon or dark mode.
---

# AdminKit

AdminKit is a free, MIT-licensed Bootstrap 5.3 admin template, published to npm as `@adminkit/core`. It is plain HTML, CSS and JavaScript: no jQuery, no framework required. Read the docs before guessing a class name: https://adminkit.io/bootstrap/docs/ (add `.md` to any docs URL for markdown, or read https://adminkit.io/llms.txt).

## Set up

- Install: `npm install @adminkit/core`, or use the files from the zip or the unpkg CDN.
- CSS: `import "@adminkit/core/css"` (`dist/css/app.css`).
- JavaScript: `import "@adminkit/core"` (`dist/js/app.js`). It has no exports; it sets up the page and adds the globals `window.adminkit`, `window.theme` and `window.lucide`. Safe to import during server-side rendering. TypeScript declarations ship in the package.
- Color mode: `@adminkit/core/head` (`dist/js/head.js`) is a blocking script for `<head>`. It sets `data-bs-theme` on `<html>` before the first paint, so there is no flash.

## Rules

- Use Bootstrap 5.3 classes and AdminKit's own. Do not add jQuery.
- Light and dark mode: colors that follow the mode come from CSS custom properties (`var(--bs-body-color)`, `var(--bs-body-bg)`), not fixed hex values. Check both modes.
- Icons are Lucide: `<i data-lucide="name"></i>`, with the canonical name from https://lucide.dev. Icons added to the page later render by themselves.
- Charts: `adminkit.chartjs("#id", function (theme) { return { /* Chart.js config */ }; })`. The function runs again when the color mode changes, so read colors from `theme` (`theme.primary`, `theme["body-color"]`, `theme["gray-300"]`), never from literals. Maps: `adminkit.vectorMap(...)`.
- Page scripts run inside `DOMContentLoaded`.
- Give images `width` and `height`, and reserve the size of anything a script draws, so the layout does not shift.
- Icon-only buttons need an `aria-label`. Aim for WCAG 2.2 AA in both modes.

## Starting points

- Page templates: the demo at https://demo.adminkit.io/ lists them. Copy a page that is close to what you need, then change it.
- Customize colors, fonts and layout through Sass variables and CSS custom properties: https://adminkit.io/bootstrap/docs/getting-started/customization/
- Dark mode: https://adminkit.io/bootstrap/docs/getting-started/dark-mode/
- More pages, dashboards, plugins and AI pages are in AdminKit PRO: https://adminkit.io/pricing/
