# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Agent skill `skills/adminkit/SKILL.md`, shipped in the npm package: tells Claude Code, Cursor and other agents how to set up AdminKit and which rules to follow
- Social preview image: `public/og-image.png` (1200x630) with its `og:image` and `twitter:card` tags in `src/partials/site-meta.hbs`. Change the domain in the image URL to yours.

### Changed

- Upgrade to Bootstrap v5.3.9
- Upgrade dependencies

## [4.1.0] - 2026-10-31

- Drop the `ak-` prefix from classes, Sass variables and functions (`.ak-reveal` → `.reveal`); the old names work until v5
- Upgrade dependencies

## [4.0.0] - 2026-10-28

- Add dark mode with light, dark and auto color modes (`data-bs-theme`)
- Add pricing, invoice, 404, 500, alerts, modals and tables pages
- Add off-canvas sidebar on mobile
- Add subtle animations (respects reduced motion)
- Redesign Analytics dashboard and profile pages
- Replace Feather icons with Lucide (`data-feather` → `data-lucide`)
- Replace flatpickr with Vanilla Calendar Pro
- Improve color contrast to meet WCAG 2.2 AA
- Migrate to Vite v8
- Upgrade to Chart.js v4 and SimpleBar v6
- Upgrade dependencies

## [3.5.0] - 2026-08-01

- Upgrade to Webpack v5.109.2
- Upgrade to Bootstrap v5.3.8
- Upgrade dependencies

## [3.4.0] - 2023-06-08

- Add error catching to JavaScript modules
- Update browserslist
- Upgrade to Webpack v5.86.0
- Upgrade to Bootstrap v5.3.0
- Upgrade dependencies

## [3.3.0] - 2022-08-10

- Fix table in card styling issues
- Upgrade to Webpack v5.74.0
- Upgrade to Bootstrap v5.2.0
- Upgrade dependencies

## [3.2.0] - 2022-02-04

- Migrate to Dart Sass
- Upgrade to Webpack v5.68.0
- Upgrade to Bootstrap v5.1.3
- Upgrade dependencies

## [3.1.0] - 2021-09-29

- Replace OptimizeCssAssetsPlugin with CssMinimizerPlugin
- Remove HardSourceWebpackPlugin
- Upgrade to Webpack v5.55.1
- Upgrade to Bootstrap v5.1.1
- Upgrade dependencies

## [3.0.2] - 2021-05-19

- Add file structure to README.md
- Add icons to dashboard (/index.html)
- Add marketing page (/upgrade-to-pro.html)
- Remove unused sass files
- Remove unused dependencies
- Various visual changes
- Upgrade dependencies

## [3.0.1] - 2021-05-17

- Fix Simplebar bug on auth pages
- Upgrade to bootstrap@5.0.1
- Upgrade dependencies

## [3.0.0] - 2021-05-12

- Set Chart.js font family
- Remove Moment.js dependency
- Refactor sidebar JavaScript module
- Various visual changes
- Upgrade to bootstrap@5.0.0
- Upgrade dependencies

## [2.3.0] - 2021-04-05

- Add CDN to `README.md`
- Upgrade to bootstrap@5.0.0-beta3
- Upgrade dependencies

## [2.2.0] - 2021-02-25

- Replace Inter font with CDN
- Replace Font Awesome icons with Feather
- Optimize bundle size
- Bind `bootstrap` to window object
- Update .nvmrc file
- Upgrade to bootstrap@5.0.0-beta2
- Upgrade dependencies

## [2.1.0] - 2020-11-07

- Add Sign In page
- Add Sign Up page
- Replace `.close` with `.btn-close`
- Upgrade to bootstrap@5.0.0-alpha2
- Upgrade dependencies

## [2.0.1] - 2020-09-14

- Fix console error on auth pages (#6)
- Upgrade dependencies

## [2.0.0] - 2020-09-04

- Upgrade to Bootstrap 5
- Drop jQuery as dependency
- Replace jvectormap-next with jsvectormap
- Replace tempusdominus with flatpickr
- Upgrade dependencies

## [1.0.2] - 2020-07-26

- Fix issue with dropdown overflow on mobile
- Upgrade dependencies

## [1.0.1] - 2020-05-25

- Upgrade to latest Bootstrap (4.5.0)
- Upgrade dependencies

## [1.0.0] - 2020-03-21

- Initial release
