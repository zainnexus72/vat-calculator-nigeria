# VAT Calculator Nigeria

Single-file static site (inline CSS/JS, no external assets) built to Zain's website method and engineering rules bundle. Placeholder live URL: https://vat-calculator-nigeria.pages.dev/ — replace canonical/OG/sitemap/robots if Cloudflare assigns a different (suffixed) subdomain.

## Files
- `index.html` — calculator, guide, How It Works, FAQ, official sources, disclaimer, cross-links to the other six Nigeria calculators, 13 placeholder ad slots.
- `404.html` — `noindex,follow`, home link.
- `sitemap.xml` — homepage, lastmod 2026-12-30.
- `robots.txt` — allow all, sitemap line on placeholder URL.
- `og.svg` — unique share image (percent logo + invoice card), 1200×630.

## Inputs / outputs
Inputs: mode (add VAT / remove VAT), supply type (standard 7.5% / zero-rated 0% / exempt), amount per item in ₦ (label switches ex-/incl. VAT by mode), quantity (whole number, default 1) for invoice total.
Outputs: invoice total incl. VAT (headline), amount ex-VAT (net), VAT amount, total incl. VAT (gross), per-item net/VAT/gross, and a check line. Instant results, `aria-live` breakdown, copy-result and reset buttons. Financial inputs are never stored; only the theme preference uses localStorage.

## Formula
- Standard rate 7.5% (Nigeria Tax Act 2025, from 1 Jan 2026).
- Add: `VAT = ex × 7.5%`, `incl = ex × 1.075`.
- Remove: `VAT = incl × 7.5/107.5`, `ex = incl ÷ 1.075`. Never 7.5% of the inclusive total.
- Zero-rated and exempt: VAT ₦0, with different explanation text (input-VAT recoverability differs). The calculator does not decide the user's VAT registration status (research item I12); the widely reported ₦50m small-business threshold is not stated on-page because it was not verified in the Administration Act text.
- Quantity: VAT is worked out on the full invoice line (amount × quantity), rounded to the nearest kobo; per-item figures are derived from the line totals.

## Sources
- Nigeria Revenue Service, VAT: https://www.nrs.gov.ng/tax-services/value-added-tax
- Nigeria Tax Act 2025 gazette: https://lirs.gov.ng/assets/docs/Gazette%20-%20NIGERIA%20TAX%20ACT,%202025.pdf
- Research brief: `~/workspace/nigeria-calculators/research.md` section 6 + item I12.

Checked 30 Dec 2026. A VAT Modification Order is reported for 1 Jan 2027 subject to gazetting — not applied and not presented as law. **Mandatory re-check of rate/lists in Jan 2027 before presenting as current.**

## Test results (scripted, 30 Dec 2026)
All research known-value tests pass:
- T1 add: ₦200,000 ex-VAT → VAT ₦15,000, total ₦215,000. PASS
- T2 remove: ₦537,500 incl. VAT → VAT ₦37,500, ex-VAT ₦500,000. PASS
Extra edge tests pass: zero-rated add (₦200,000 → VAT ₦0), exempt remove (₦200,000 → VAT ₦0), quantity add (₦1,000×3 → net ₦3,000, VAT ₦225, gross ₦3,225), quantity remove (₦1,075×2 → net ₦2,000, VAT ₦150, gross ₦2,150), kobo rounding (₦99.99 → VAT ₦7.50, gross ₦107.49), zero amount.
Also verified: JS syntax (`node --check`), no duplicate IDs (34 IDs), JSON-LD parses (Organization + WebSite + BreadcrumbList + FAQPage), sitemap/OG XML parses, all six cross-links present, ad slot count exactly 13 (728×90 ×4 with 320×50 mobile fallback, 300×250 ×5, 160×600 rails ×2 desktop-only, 320×50 ×2 incl. sticky bottom with close button), no ad scripts/fake keys, theme-only localStorage.

## Enemy-eye pass — flaws found and fixed
1. Only 12 ad slots on first build → added below-calculator 320×50 banner; recount = 13.
2. Sticky ad close button was inside an `aria-hidden` container (focusable but hidden from assistive tech) → removed `aria-hidden` from the sticky slot.
3. Sticky close button could clip off-screen on a 320px viewport → repositioned inside the slot edge.
4. Breakdown table values used `white-space:nowrap`, risking overflow with very large amounts on mobile → allow wrapping.
5. Mode confusion risk (inclusive amount typed in add mode) → amount label/hint switch with mode, per research edge case.

## TODOs before launch
- Replace placeholder URL everywhere if Cloudflare assigns a suffixed subdomain; re-check canonical, OG, sitemap, robots, cross-links.
- Add the real Google Search Console verification meta tag at the marked TODO comment in `index.html` (same tag on all seven sites; do not invent one).
- Re-verify VAT rate/lists and the reported 1 Jan 2027 modification order at launch; update the checked date.
- Live mobile verification at 390px after deploy (buttons, toggle, sticky close, no overflow) before calling it done.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
