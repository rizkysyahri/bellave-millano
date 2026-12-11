# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

BELLAVE MILANO is a single-page static storefront: a vanilla HTML/CSS/JS clothing catalog with a client-side "edit mode" and a WhatsApp checkout flow. No framework, no build step, no backend, no package manager. The whole app lives in `index.html` (~350 lines: inline `<style>` + inline `<script>`); `products.json` is the published catalog data.

This is a separate git repo (`github.com/ellviitooo/BELLAVE-MILANO`), independent of the parent `WEB-2` coursework repo it's nested under — the parent's `CLAUDE.md` (Pertemuan-N exercises, `project-crud` PHP/MySQL app) does not apply here.

## Running / previewing

No server needed — but `index.html` fetches `products.json` via `fetch()`, which fails under `file://`. Serve over HTTP, e.g.:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.

## Architecture

Everything is driven by one in-memory object `D` (`{settings, products, site}`), loaded in this priority order on `load()`:

1. A draft in `localStorage` under key `bellave_draft_v1` (unpublished admin edits), else
2. `products.json` fetched from the server (the published data), else
3. the hardcoded `SEED` object in the script as a last-resort fallback.

Every admin action (`persist()`) writes the *entire* `D` object back to `localStorage` — there is no separate per-field persistence. **"Publishing" is a manual, offline step**: the admin bar's "Download products.json" button serializes `D` to a file (or shows it in a copy-paste textarea if file download isn't available), which the site owner must then manually commit/upload to the repo to overwrite `products.json`. There is no server-side write-back anywhere.

Key shapes:
- `D.settings` — `wa` (order number), `pin` (edit-mode gate), `bank`/`no`/`name`/`qris`/`note` (payment info shown at checkout).
- `D.products[]` — `{id, name, cat, price, desc, img, sold}`; `img` is a base64 data URI (client-resized to ≤900px JPEG via `<canvas>` before storing — there is no separate image file/upload endpoint).
- `D.site` — editable copy for hero/collection/story/footer text, merged over `SITE_DEF` defaults.

Admin "edit mode" (`body.admin` class) is a **UI gate only, not real auth**: the PIN check happens entirely in client-side JS against `D.settings.pin`, which is itself stored in `products.json`/localStorage in plain text and visible to anyone who views source. Treat it as a convenience lock for a trusted single operator, not a security boundary — don't "fix" it by adding client-side hardening; a real fix would require a backend.

Entry points of interest when modifying behavior:
- `render()` / `renderBag()` — re-render product grid / cart drawer from `D` and `bag` (cart is a separate in-memory array, not persisted across reloads).
- `sendWa()` — builds the order text and opens `wa.me` with it; falls back to clipboard copy if no WhatsApp number is set.
- `openP()` / `$("pmS").onclick` — add/edit product modal logic.
- `$("expP")`/`$("impP")` — export (download/copy) and import `products.json`, including the `claude.use("downloads")` branch for environments with that API.

## Conventions

- Indonesian copy for user-facing text (`"Halo BELLAVE MILANO, saya mau pesan..."`, modal labels like "Pembayaran"), English for code/identifiers — match this split when editing.
- Minified/dense style throughout (single-line CSS rules, chained `.onclick=` assignments, no semicolons-as-style-choice in places) — match existing density rather than reformatting into multi-line idiomatic JS.
- `$(id)` is a `getElementById` shorthand defined at the top of the script; use it instead of `document.querySelector` for consistency.
- No test suite, linter, or build tooling — verify changes by loading the page in a browser (via a local HTTP server) and exercising the admin flow (dblclick logo or `#admin` hash to log in, PIN `1234` by default) plus the shopper flow (add to bag → checkout → WhatsApp).
