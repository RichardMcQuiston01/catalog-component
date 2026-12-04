# CHANGELOG

## Unreleased

## 0.3.0 - 2026-12-04

- New optional `image` on `CatalogItem` (`{ src, alt, width, height }`). The
  picture shows at the top of the card in Grid and Carousel and as a thumbnail
  in List. It is lazy loaded, has its size set in the HTML, and `src` and `alt`
  are escaped. A source that is not an http(s) URL or a plain path (for example
  `javascript:` or `data:`) is ignored. Items without an image render exactly as
  before.
- New theming variables: `--cc-image-ratio`, `--cc-image-bg` and
  `--cc-list-image-width`.

## 0.2.2 - 2026-11-03

- No code changes. Donations now point at Ko-fi instead of PayPal: the README badge, the `package.json` `funding` link and a new `.github/FUNDING.yml`. The PayPal QR image is removed.

## 0.2.1 - 2026-10-19

- Add a `funding` entry to `package.json`, so `npm fund` and the npm page show
  the donate link.

## 0.2.0 - 2026-10-15

- New `buttons` option: show the Show filters and Clear buttons as text only
  (default), icon with text, or icon only, and replace their wording and icons.
- New `layout` option: `split` (always two columns: search, sort and filters on
  the left, results and the view switch on the right), `stacked` (always a
  toolbar above the results) or `auto` (the previous behaviour, still the
  default, using `sidebarMinItems`).

## 0.1.0 - 2026-10-14

- First version: `renderCatalog`, `mountCatalog`, the pure logic helpers, and
  the stylesheet, extracted from the Fusion 360 hub site.
- CI (format, type-check, tests, build) and a release workflow that publishes to
  npm when a `v*` tag on `main` is pushed.
