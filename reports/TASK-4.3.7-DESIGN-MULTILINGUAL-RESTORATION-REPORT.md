# Task 4.3.7 — Design System & Multilingual Restoration Report

Date: 2026-12-31
Status:
`TASK 4.3.7 COMPLETE — DESIGN SYSTEM AND MULTILINGUAL RESTORATION READY FOR PRODUCTION REVIEW`

## 1. Integration branch and commits

- Base: `origin/main`
- Base SHA: `7a84fc028c6567ffc451b8d9429b02037d3710e9`
- Worktree:
  `C:\Users\Ansonzhang\.codex\worktrees\alumcasting-design-restore-t4-3-7\alumcasting`
- Branch: `codex/alumcasting-design-restore-4-3-7`
- Runtime commit:
  `2f73d06a9597a677f4470a3c1eedc804b7c4982b`
- Commit message: `Restore industrial design system and multilingual navigation`
- Runtime diff: 85 files, 9,538 insertions, 743 deletions.
- Original 260-entry design worktree was read only and remains untouched.
- No push, merge, deployment or production configuration action was taken.

## 2. Runtime whitelist integrated

### Core design and shell

- Deep-navy/aluminium CSS system:
  - 70 custom properties, 23 media queries, 13 focus-visible rules;
  - new `static/css/main.css` SHA-256
    `9C3D7529ABAAB4F4B019F5146B5DFD5E4796CAEB30EC1DC9B91155CEC4E29FB3`.
- Redesigned homepage `layouts/index.html` with `.home--redesigned` split
  editorial hero and `layouts/partials/home-sections.html`.
- Redesigned Header/Navigation:
  `layouts/partials/site-header.html`.
- Redesigned Footer: `layouts/partials/site-footer.html`.
- Shared CTA/related cards/JSON-LD/head/base/single/list/blog templates.
- EN/Korean/DE/ES IT/JA/KO rendering assets required by those templates.

### Language selector and localized pages

- `data/language_navigation.yaml`.
- `layouts/partials/language-selector.html` and `hreflang.html`.
- Localized Header/Footer/home/RFQ partials and form shortcodes.
- `layouts/sitemap.xml`.
- `data/i18n/{it,ja,ko}.yaml`.
- `content/de/`, `content/es/`, `content/it/`, `content/ja/`,
  `content/ko/` — nine pages each.

All 85 exact runtime paths and SHA-256 values are recorded in:

`reports/TASK-4.3.7-RUNTIME-FILE-MANIFEST.csv`

The already production-approved `layouts/404.html` was not copied or changed;
the runtime commit contains no 404 change.

## 3. Content diff review — 10 preserved-worktree modifications

Only the two Korean modifications required for localized recovery were
included:

- `content/ko/aluminum-die-casting.md`
- `content/ko/contact.md`

They provide approved Korean project-review wording, `noindex, follow`,
sitemap exclusion and localized RFQ/privacy wording. They are required by the
approved multilingual recovery and do not broaden claims beyond the preserved
localization package.

The following eight English content changes were deliberately excluded from
the design commit and remain unchanged from production baseline:

- `content/_index.md`
- `content/about-alumcasting-die-casting-expert.md`
- `content/cold-chamber-die-casting-services.md`
- `content/contact.md`
- `content/custom-aluminum-die-casting-for-ev-powertrain-components.md`
- `content/ev-battery-housing-die-casting.md`
- `content/large-scale-5000t-aluminum-die-casting-factory-china.md`
- `content/maximum-wall-thickness-projected-area-limits-5000t-die-casting.md`

These are claim/privacy/Korean-adjacent remediation edits outside the approved
visual/localization restoration. Excluding them avoids silently changing
business/legal statements.

No reports, screenshots, scratch scripts, staging output or credentials from
the dirty worktree were copied into the runtime commit.

## 4. Six-language route inventory

Each active locale exposes the same nine-route family:

| Locale | Output prefix | Routes |
| --- | --- | --- |
| EN | `/` | `/`, `/manufacturing-capabilities/`, `/aluminum-die-casting/`, `/magnesium-die-casting-services/`, `/precision-cnc-machining/`, `/die-casting-tooling/`, `/surface-finishing-aluminum-magnesium-casting/`, `/services/`, `/contact/` |
| DE | `/de/` | same nine slugs under `/de/` |
| ES | `/es/` | same nine slugs under `/es/` |
| IT | `/it/` | same nine slugs under `/it/` |
| KO | `/ko/` | same nine slugs under `/ko/` |
| JA | `/ja/` | same nine slugs under `/ja/` |

Built output contains 129 HTML routes: all 87 baseline HTML routes remain,
plus 42 newly added localized output routes (45 localized source pages minus
three Korean outputs already present in production). No baseline route was
removed.

## 5. Language selector acceptance

The selector renders six codes in order:

`en`, `de`, `es`, `it`, `ko`, `ja`.

- FR and PT remain unavailable; no directories, output or links exist.
- Current locale is identified from path.
- Nine generated translation route groups produce exact targets.
- `about-alumcasting-die-casting-expert` falls back for DE/ES/IT/KO/JA to their
  locale home with `data-fallback="true"` and localized note; EN self-links
  without fallback.
- Every selector target was checked against generated output.
- Desktop uses native disclosure; mobile `<=1100px` uses an inline disclosure
  with 44–48px touch targets.
- Escape closes and restores focus; outside click/mobile close dismiss it.
- Browser suite reports codes `en,de,es,it,ko,ja`, focus failures 0.

No selector link points to a non-generated locale page.

## 6. SEO and indexing verification

- Sitemap: 70 production URLs.
- DE/ES: nine pages each, indexable, reciprocal EN/DE/ES + x-default hreflang.
- IT/JA/KO: 27/27 pages generate with `noindex, follow`; none appears in
  sitemap or has hreflang output.
- FR/PT/ZH: absent.
- Old sitemap had 55 URLs. New sitemap adds the 18 DE/ES URLs and removes the
  three legacy Korean URLs that are now governed `noindex, follow`; all other
  52 old sitemap URLs remain.
- Canonicals in all tested production output use
  `https://alumcasting.com/...`; no GitHub Pages or `pages.dev` leak.
- No `/en/`, `/zh/`, `/fr/` or `/pt/` route was created.

## 7. Tests executed

### Hugo builds

- Production environment, Hugo Extended `0.163.3`, baseURL
  `https://alumcasting.com/`: PASS.
- Local staging environment with localhost baseURL: PASS.
- Both: 129 HTML, 31 aliases, 70 sitemap URLs.
- Staging-only safety: 129/129 HTML contain `noindex, nofollow`; analytics HTML
  count 0.

### Static and SEO checks

Custom production-output validation: **PASS — 202 assertions, 0 failures**.

Covered:

- six selector codes on exact home/contact translations;
- all exact targets generated;
- landing fallback for unmapped English page;
- 27 IT/JA/KO noindex pages and hreflang exclusion;
- 18 DE/ES pages with reciprocal hreflang;
- sitemap locale/host rules;
- canonical production host;
- internal anchor targets and local assets;
- FR/PT/ZH absence;
- branded 404 artifact;
- redesigned homepage/CSS and preserved Formspree/`rfq_id`.

### Browser / responsive / keyboard / RFQ

Existing `scripts/task40-browser.mjs` was run from the preserved source harness
against the integration staging output. It executed:

- 81 page/viewport combinations:
  27 localized JA/IT/KO routes × desktop 1440×1100, tablet 1024×1000,
  mobile 390×844;
- 21 screenshots generated in temp test evidence;
- 18 keyboard tab stops, 0 focus failures;
- language selector open/close/Escape/focus-return pass;
- mobile menu/submenu checks pass under the suite’s assertions;
- 9 RFQ mock scenarios (success/http failure/network failure × JA/IT/KO);
- Spanish RFQ validation messages pass;
- 0 suite failures, 0 overflow/runtime error/resource failures.

An initial browser run against production-baseURL output was intentionally
discarded as a test-harness mismatch because local browser assets still targeted
the live production host. The valid staging-baseURL run above is authoritative
for browser acceptance.

### Local branded 404 behavior

Local static-server test:

- `/` → 200 homepage;
- `/contact/` → 200 real Contact page;
- `/task-437-missing-test/` → 404 branded “This page is not available.”;
- no homepage fallback.

## 8. Production preservation

- Production baseline `7a84fc0` runtime 404 file unchanged.
- Existing 31 aliases all remain in output.
- Contact Formspree endpoint `https://formspree.io/f/xpqgbdly` and `rfq_id`
  retained. Browser form tests were mock-intercepted only; no real RFQ was sent.
- Existing English URLs remain.
- Canonical host remains `https://alumcasting.com`.
- No DNS, Cloudflare, redirect rule, SSL/TLS, analytics, Formspree provider,
  email or production deployment was modified.

## 9. Remaining review risks

- DE and ES pages will become public/indexable on release, as already designed;
  Spanish regional/owner sign-off remains separate.
- IT and JA remain native-review-pending; KO remains native-review-pending.
  They are noindex but will be visible via selector after release.
- The excluded eight English content changes mean production English claim and
  privacy copy remains at baseline until separately released.
- Full visual difference is intentionally large: CSS increases from the legacy
  879-line system to the preserved 3,199-line design system and all major
  templates change.
- Production release still requires Owner approval, Cloudflare Pages preview
  validation and post-deploy HTTP/canonical/indexing checks.

## 10. Production release checklist

1. Review runtime commit
   `2f73d06a9597a677f4470a3c1eedc804b7c4982b` and manifest.
2. Approve publication scope: six visible locales with IT/JA/KO noindex and
   DE/ES indexing.
3. Build/deploy only through an approved release branch/PR and Cloudflare Pages
   preview first.
4. Re-run production-preview smoke for all locale families, selector, RFQ,
   404, canonical/robots/sitemap/hreflang, assets and redirects.
5. Do not bundle the excluded eight English claim/privacy edits or unrelated
   dirty governance files.
6. After production approval, verify live Apex/WWW redirects and no index leak
   before monitoring.

No production deployment was performed by Task 4.3.7.
