# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

PricePulse is a single-page, static marketing/affiliate site for a UAE sneaker & sportswear price-comparison product. The entire site — markup, CSS, product data, and client-side logic — lives in one file, `index.html`. There is no build system, package manager, framework, or backend in this repo (no `package.json`, no bundler config, no server code).

## ⚠️ `index.html` is currently malformed — read before editing

`index.html` is **not** raw HTML on disk. Its actual byte content is a JSON object of the shape:

```json
{ "returncode": 0, "stdout": "<!DOCTYPE html>\n...(entire page, JSON-escaped)...", "stderr": "" }
```

This looks like the captured stdout of a shell command (e.g. `cat index.html`) that got committed in place of the real file (see the single commit `Create index.html`). Browsers and static hosts will render this JSON wrapper as-is, not the intended page — **the site as committed does not work**.

To inspect the real page content, decode the `stdout` field, e.g.:

```bash
python3 -c "import json; print(json.load(open('index.html'))['stdout'])"
```

Before making further changes, flag this to the user and confirm whether they want the file unwrapped to plain HTML (recommended) or whether the JSON envelope is intentional/expected by some external tooling. Do not silently "fix" it without checking, but also do not build further changes on top of the broken wrapper without raising it.

## Architecture (of the HTML page once unwrapped)

The page is a classic inline single-file app: `<style>` in `<head>`, markup in `<body>`, one `<script>` at the end. Key parts, in order:

- **Design tokens**: CSS custom properties under `:root` (`--night`, `--pulse`, `--go`, `--warn`, etc.) drive the whole dark-theme color system. Change colors/spacing here rather than hardcoding values in individual rules.
- **Static sections**: nav, hero with search bar, stats strip, category cards, filter chip bar, product grid container, deal-alert email banner, stores strip, "how it works" steps, footer, a hidden product-detail `.modal-overlay`, and a `.toast` for transient messages. Most of these are static HTML; only `#productGrid` is populated dynamically.
- **`PRODUCTS` array** (top of the `<script>` block): the single source of truth for all product/pricing data. Each entry:
  ```js
  { id, brand, name, category, emoji, badge, badgeText, prices: [{ store, price, link }, ...] }
  ```
  - `category` must match one of the filter categories used in `catLabel()` / the category cards (`sneakers`, `running`, `gym`, `padel`).
  - `badge` is optional (`null`, `"deal"`, `"hot"`, or `"new"`) and maps to a `.badge-*` CSS class + `badgeText` label.
  - `prices` is a list of per-retailer offers; there is no canonical "current price" field — it's always derived.
  - There's an in-file comment documenting how to add a product ("Copy a product object below and fill in...").
- **Derived-data helpers**: `bestPrice(product)` (lowest price across retailers) and `savings(product)` (max − min price) are computed on the fly wherever a product is rendered — they are not precomputed or cached on the product objects.
- **Rendering**: `renderCard(p)` builds a product card's HTML (including a price row per retailer, highlighting the best one); `renderGrid()` filters `PRODUCTS` by the current `activeCategory` / `activeBrand` / `searchQuery` state and re-renders `#productGrid`, also updating the result count and total product count.
- **Filter/search state**: three module-level `let` variables (`activeCategory`, `activeBrand`, `searchQuery`) are mutated by `filterCategory()`, `filterBrand()`, `handleSearch()`, and `quickSearch()`, each of which also toggles `.active` classes on the corresponding UI chips/cards and calls `renderGrid()`. There is no framework/virtual DOM — filtering always does a full innerHTML re-render of the grid.
- **Product detail modal**: `openModal(id)` looks up a product by id and renders its full price comparison into `#modalBody`; `closeModal(e)` closes it when the overlay backdrop (not the modal itself) is clicked or the close button is used.
- **Affiliate click tracking**: `trackAndGo(url, productName, price)` is the stub for outbound affiliate clicks — currently just `console.log`s the click and opens the link in a new tab after a short delay. The comment `// In production: send click event to your analytics` marks where real analytics wiring would go.
- **Email capture**: `subscribeAlert()` validates the email input client-side and shows a success toast, but does not actually submit anywhere (`// In production: POST to your backend / Mailchimp / ConvertKit API`).
- **Toast**: `showToast(msg)` is a shared helper for both the affiliate-click and email-subscribe confirmations.

## Conventions

- **Currency**: all prices are AED (UAE dirhams), rendered as `AED {price}` — no currency formatting/localization library is used, prices are plain numbers.
- **Adding a product**: append an object to `PRODUCTS` following the existing shape; pick an existing `category` value, and reuse existing `store` names/links if the retailer already appears elsewhere (store colors are hardcoded separately in the "Stores We Compare" section's inline `style="background:#..."` and are not derived from product data).
- **No dependencies**: everything is vanilla JS/CSS/HTML with inline `onclick=` handlers wired directly in the template strings — there is no module system, no `import`/`export`, and nothing to `npm install`.
- **SEO/meta**: the `<head>` carries hand-maintained Open Graph tags and a JSON-LD `WebSite` schema block; keep these in sync with any title/description changes.

## Development workflow

There is no build, lint, or test tooling configured in this repo. To preview the (unwrapped) page locally, serve the directory with any static file server, e.g.:

```bash
python3 -m http.server 8000
```

then open `http://localhost:8000/index.html`. There are currently no automated tests — verify changes manually in a browser (search, category/brand filters, product modal, affiliate click, email alert toast).
