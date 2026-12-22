# Changelog — TheyLovePDF

Notable product, SEO, privacy, and extension updates for [theylovepdf.com](https://www.theylovepdf.com).

## 2026-12-22
- **Technical SEO & Indexing Automation:** Added auto-generated RSS 2.0 feed (`/rss.xml`), automated `sitemap-blog.xml` syncing during builds, round-robin internal linking mesh across all guides, direct guide links from the homepage and matching tool pages, and daily IndexNow submission.
- **Real HTTP 404 Handling for Unknown Blog URLs:** Added Cloudflare Pages Functions so non-existent `/blog/*` slugs return HTTP `404` with `X-Robots-Tag: noindex, follow` instead of soft-404 homepage fallback.
- **UI & Billing Improvements:** Redesigned `/pricing`, `/compare`, `/for/business`, `/for/real-estate`, `/for/legal`, `/blog`, `/about`, `/contact`, `/privacy`, `/terms`, `/desktop`, and `/extension` with an architectural SaaS layout. Fixed an annual checkout normalization bug so annual Pro selections remain `annual`.
- **Compliance & Transparency:** Updated `/privacy`, `/about`, `/terms`, and `/pricing` with clear Google AdSense disclosure, 14-day refund window, real open-source stack details, and `support@theylovepdf.com` contact routing.

## 2026-12-20
- **Browser Extension (Manifest V3 v1.0.0):** Submitted minimal-permission (`contextMenus`, `storage`) quick-launch extension to **Firefox Add-ons** and **Opera Add-ons** (under review). Includes 41 quick tools and 6 right-click shortcuts.
- **Public Documentation Repository:** Launched `abbasroghani657/theylovepdf-docs` with tool index and community issue tracking.

## 2026-12-19
- **Multilingual Focus & Canonical Hardening:** Consolidated indexed pages to 11 major languages with clean self-canonicals and `X-Robots-Tag: noindex, follow` headers on retired locales.
- **Exact-KB Compression & Guides:** Published in-depth guides for 50 KB PDF compression and scanned PDF-to-Word conversion.
