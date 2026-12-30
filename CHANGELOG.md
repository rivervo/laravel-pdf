# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 0.7.0 — 2026-12-30

- Requires laravel-rust 0.7 (`laravel-rust = "0.7"`). No code changes: the crate uses none of the APIs 0.6 and 0.7 changed. Applications on laravel-rust 0.5 keep using 0.6.x. Applications follow the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.7.0/docs/upgrade.md) (sections 0.6.0 and 0.7.0).

## 0.6.0 — 2026-12-24

- Requires laravel-rust 0.5 (`laravel-rust = "0.5"`). No code changes: the crate uses none of the APIs 0.5 changed; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.5.0/docs/upgrade.md) for the application side.
- Dependencies: printpdf 0.14 (#10).

## 0.5.0 — 2026-12-17

- Requires laravel-rust 0.4 (`laravel-rust = "0.4"`). No code changes: the crate uses none of the APIs 0.4 changed; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.4.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #9.

## 0.4.1 — 2026-12-10

- Updated `lopdf` to 0.48.

## 0.4.0 — 2026-12-09

- Requires laravel-rust 0.3 (`laravel-rust = "0.3"`; unified database API without sqlx, CSRF mismatches answered with 403). The crate uses none of the changed APIs; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.3.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #6.

## 0.3.0 — 2026-12-04

- Requires laravel-rust 0.2 (`laravel-rust = "0.2"`). The crate declares no migrations, so `migrations!` moving to module level needs no change here; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.2.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #5.
- dompdf's `download` and `stream` quote the file name in `Content-Disposition` only when Symfony's `HeaderUtils::makeDisposition` does: `attachment; filename=invoice.pdf`, not `attachment; filename="invoice.pdf"`. Thanks @MElkmeshi, #3.
- A `dejavu` feature that bundles DejaVu Sans regular and bold, the fonts dompdf ships, so `font-family: DejaVu Sans` and non-Latin text work without embedding a font. Thanks @MElkmeshi, #4.
- Dependencies: base64 0.23, sha1 0.11.

## 0.2.0 — 2026-12-02

- Images: `data:` URIs, files under the public path, given bytes (`with_image`) and remote images (`load_remote_images`).
- HTML headers and footers in the page margins, with page numbers.
- Document metadata (`meta`, `add_info`), encryption (`encrypt`, `set_encryption`), `page_ranges` and `scale`.
- Caching (`cache`, `dont_cache`, `render`), queued saving (`save_queued`) with fake assertions, and `to_mail_attachment`.

## 0.1.0 — 2026-12-02

First release.
