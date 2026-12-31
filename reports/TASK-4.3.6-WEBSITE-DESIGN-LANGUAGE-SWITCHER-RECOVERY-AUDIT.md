# Task 4.3.6 — Website Design & Language Switcher Recovery Audit

Date: 2026-12-31
Status:
`TASK 4.3.6 AUDIT COMPLETE — MISSING DESIGN ASSETS IDENTIFIED; RESTORATION PLAN READY`

## 1. Executive finding

The redesigned industrial visual system and the data-driven language switcher
exist and are preserved locally. They were never committed to any branch.

They live in the dirty development worktree:

`C:\Users\Ansonzhang\.codex\worktrees\alumcasting-design-system-t1-1\alumcasting`

- Branch: `codex/alumcasting-design-system-t1-1`
- HEAD: `9e843064f349377fa5cfc90ca543b8c1c44b73b7`
- Working-tree status: 260 entries — 27 tracked modifications, 530 untracked
  files, 0 staged.
- No stash exists.
- Production `origin/main` is
  `7a84fc028c6567ffc451b8d9429b02037d3710e9`; its only change from the
  branch parent `9e84306` is `A layouts/404.html`.
- Therefore no redesign, language selector, localized page or later visual
  template was present in the commit deployed during the production cutover.

This is an integration/release omission, not a missing-design problem.

## 2. Repository and branch evidence

| Location | Branch / HEAD | State relevant to design |
| --- | --- | --- |
| Production `origin/main` | `7a84fc0` | Parent `9e84306`; adds only 404 |
| Design worktree | `codex/alumcasting-design-system-t1-1` at `9e84306` | Contains complete local visual/localization work, uncommitted |
| Original main worktree | `main` at `8fef6d8`, behind origin/main by 9 | Not used; no design work modified there |
| Other release worktrees | older feature branches | No language-selector/design commit found |
| Stashes | none | No hidden stash to recover |

`git log --all -- layouts/partials/language-selector.html
data/language_navigation.yaml` returns no commits. The selector has never
existed in Git history.

The only commits touching `static/css/main.css` end in September 2026 with the
older WordPress-parity style. The redesigned CSS is an uncommitted worktree
change.

## 3. Production versus preserved design

### Current production evidence

Real-time production HTML still contains:

- old `<main class="home">` page wrapper;
- old full-width photo-overlay hero;
- no `language-selector`, `data-language-code` or new multilingual header;
- no new split editorial hero markers;
- no redesigned mobile navigation implementation.

Repository production CSS:

- 879 lines / 29,269 bytes;
- SHA-256 `F759B164B0E85E3A99B21E7FE9A6C9D498E01594BF750664B87F94900C268944`.

Production header has the older flat WordPress-parity navigation, no language
selector and no Request-a-Quote navigation CTA. Production homepage still has
the previous visual composition and old badge/content blocks.

### Preserved redesigned version

Preserved local CSS:

- 3,199 lines / 94,544 bytes;
- SHA-256 `9C3D7529ABAAB4F4B019F5146B5DFD5E4796CAEB30EC1DC9B91155CEC4E29FB3`;
- 70 CSS custom properties, 23 media queries and 13 `:focus-visible` rules.
- deep-navy/aluminum/graphite palette, display/sans typography, button, card,
  form, navigation, footer, focus and responsive systems.

Preserved local homepage:

- `layouts/index.html` — `.home--redesigned`, editorial split hero with
  `.hero-layout`, `.hero-content`, `.hero-visual`, responsive real image,
  primary RFQ and services CTAs;
- `layouts/partials/home-sections.html` — proof band, capabilities, materials,
  industries, process, engineering review, factory/quality, resources and RFQ
  sections;
- `layouts/partials/cta-band.html` and `related-cards.html` — shared redesigned
  closing/content components.

Preserved local shell/interior system:

- `layouts/partials/site-header.html` — brand tagline, desktop mega/details
  navigation, labeled mobile Menu control, keyboard/touch behavior, CTA and
  language selector;
- `layouts/partials/site-footer.html` — redesigned global footer;
- `layouts/_default/baseof.html`, `single.html`, `list.html`,
  `layouts/blog/list.html` — shared page shells, breadcrumb/article/list
  typography and responsive templates;
- `layouts/partials/head.html`, `seo-jsonld.html` — production URL/hreflang/
  localized head integration.

The existing Task 1.1–1.4 completion evidence is recorded in
`MASTER_STATUS.md` as “COMPLETE LOCALLY — UNCOMMITTED; PRESERVED”.

## 4. Language switcher audit

### Implementation found

| File | Role | Current SHA-256 |
| --- | --- | --- |
| `data/language_navigation.yaml` | locales, landing/fallback and nine translation route groups | `2C14CA1F3B01C2E4E45647E2153E571416CD76A9F30007E6536CC532FAA2A148` |
| `layouts/partials/language-selector.html` | current-locale detection, exact route lookup and labeled landing fallback | `B200D80B75D1DCA98232FEF1320A331F23EA0004F45CDE576E43C6C892106149` |
| `layouts/partials/hreflang.html` | reciprocal EN/DE/ES only | `9EE39ACB54FDEAD77D9055A89F1A7342F52F4C1A1324170383A39124696C3855` |
| `layouts/partials/site-header.html` | desktop/mobile selector integration | `303E13B07707F5CE5E553CE05D9068FE916B316335D8B0A79F4DCCCE244A23A1` |
| localized headers | selector integration on DE/ES/IT/JA/KO shells | in preserved worktree |
| `static/css/main.css` | dropdown, focus, 44–48px touch targets, mobile disclosure | `9C3D7529ABAAB4F4B019F5146B5DFD5E4796CAEB30EC1DC9B91155CEC4E29FB3` |

### Active language behavior

The selector renders exactly six active codes:

`en`, `de`, `es`, `it`, `ko`, `ja`.

- `fr` and `pt` are explicitly `unavailable` with no landing route and are not
  rendered.
- No `/zh/`, `/en/`, `/fr/` or `/pt/` content directory exists.
- Portuguese remains research-only; no Portuguese page or SEO activation was
  added.

Current locale detection uses the request path against locale landings
(`/`, `/de/`, `/es/`, `/it/`, `/ko/`, `/ja/`).

Translation lookup uses exact generated routes from the central data file.
The route map contains home, manufacturing capabilities, aluminum die casting,
magnesium, CNC, tooling, surface finishing, services and contact for each
active locale.

When no corresponding route exists, the link defaults to the target locale’s
real landing page and is visibly marked:

- `data-fallback="true"`;
- localized parenthetical note such as “(start page)”;
- never a guessed or malformed translated slug.

The current language item is self-referencing and carries
`aria-current="page"`.

### Desktop, mobile and accessibility

- Desktop: native `<details>` dropdown inside the primary navigation.
- Mobile: same disclosure becomes an inline/static menu inside the existing
  mobile navigation at `<=1100px`.
- Summary exposes accessible language name/current locale.
- Escape closes and returns focus to summary; outside click and mobile-menu
  close dismiss it.
- Focus-visible outlines exist; mobile links use 44px minimum targets.
- No third-party language plugin, framework, flag or external dependency.

### Indexing and SEO safeguards

- DE and ES source pages are indexable with self-canonicals.
- IT, JA and KO carry `robots: "noindex, follow"` and
  `sitemap.disable: true`.
- `hreflang.html` emits reciprocal EN/DE/ES alternates plus x-default only;
  review-pending IT/JA/KO routes are excluded.
- Central sitemap renderer respects `sitemap.disable` and excludes alternate
  links for disabled translations.
- Canonical URLs derive from the production Apex via `produrl.html`.
- The selector is navigation only; exposing IT/JA/KO does not grant indexing
  approval.

The preserved Task 4.0 unified regression report records:

- 129 HTML and 70 sitemap locations in the local full multilingual build;
- 27/27 JA/IT/KO routes present, noindex/canonical failures 0;
- hreflang/sitemap leaks 0;
- French/Portuguese directories and output absent;
- browser tests 81 PASS, selector codes `en,de,es,it,ko,ja`;
- Escape/focus/mobile-menu behavior pass; 0 overflow/runtime/asset errors.

The current production old commit contains only two legacy Korean files and
none of the new localized template/data family. Production currently renders
neither the redesigned shell nor the six-language selector.

## 5. Complete design/localization runtime inventory

### Tracked files modified in preserved worktree (17 design/runtime files)

- `layouts/_default/baseof.html`
- `layouts/_default/list.html`
- `layouts/_default/single.html`
- `layouts/blog/list.html`
- `layouts/index.html`
- `layouts/partials/cta-band.html`
- `layouts/partials/head.html`
- `layouts/partials/home-sections.html`
- `layouts/partials/related-cards.html`
- `layouts/partials/seo-jsonld.html`
- `layouts/partials/site-footer.html`
- `layouts/partials/site-header.html`
- `layouts/robots.txt`
- `layouts/shortcodes/formspree.html`
- `layouts/shortcodes/formspree-ko.html`
- `layouts/shortcodes/quality-trust.html`
- `static/css/main.css`

### Untracked runtime files (24)

- `data/language_navigation.yaml`
- `data/i18n/it.yaml`, `data/i18n/ja.yaml`, `data/i18n/ko.yaml`
- `layouts/partials/language-selector.html`, `hreflang.html`,
  `rfq-localized.html`
- `layouts/partials/site-header-de.html`, `site-header-es.html`,
  `site-header-localized.html`
- `layouts/partials/site-footer-de.html`, `site-footer-es.html`,
  `site-footer-localized.html`
- `layouts/partials/home-sections-de.html`, `home-sections-es.html`
- `layouts/_default/german-home.html`, `spanish-home.html`,
  `localized-home.html`
- `layouts/shortcodes/formspree-de.html`, `formspree-es.html`,
  `formspree-it.html`, `formspree-ja.html`
- `layouts/sitemap.xml`
- `layouts/404.html` — already separately committed to production as part of
  `7a84fc0`; do not duplicate or regress it.

### Localized content already present

- `content/de/`: 9 pages
- `content/es/`: 9 pages
- `content/it/`: 9 pages
- `content/ja/`: 9 pages
- `content/ko/`: 9 pages, including the two older tracked files modified
- `content/fr/`, `content/pt/`: absent

The remaining dirty files are not automatically part of a visual cherry-pick:
10 modified English/Korean content files contain separately governed claim,
disclosure, RFQ and Korean-review changes; `scripts/`, `staging/`,
implementation reports and screenshots are validation/governance artifacts,
not runtime design. They must be reviewed by path rather than copied wholesale.

## 6. Why the redesigned site was missing in production

1. Design/localization work was intentionally performed in a dirty isolated
   worktree and recorded as locally complete.
2. It was never staged, committed, pushed or merged to `main`.
3. Production cutover required an already approved remote SHA; `7a84fc0` was
   that approved revision.
4. `7a84fc0` is exactly parent `9e84306` plus `layouts/404.html`.
5. Cloudflare Pages correctly built the approved SHA. It therefore served the
   old baseline design, not the uncommitted worktree.
6. The production cutover process did not export the dirty worktree, by design,
   so no uncommitted design could leak into production.

## 7. What can be recovered directly

Directly recoverable, without redesign:

- full CSS token/component/responsive system;
- redesigned Header/Navigation and mobile behavior;
- redesigned homepage Hero and home sections;
- interior single/list/blog templates and long-form typography;
- redesigned Footer and CTA/related components;
- six-locale data-driven selector, desktop/mobile CSS and keyboard behavior;
- DE/ES/IT/JA/KO localized page family and templates already locally tested;
- hreflang/sitemap/canonical governance wiring;
- existing branded 404 remains production baseline.

No visual or selector feature needs to be recreated from scratch. Required work
is clean-branch porting and regression, not design recreation.

## 8. Minimal restoration plan

### Step 0 — Preserve evidence and create a clean integration branch

Create a new clean worktree from current `origin/main` (`7a84fc0`). Do not
commit, clean, reset or export the entire 260-entry worktree. Keep the dirty
source worktree untouched as rollback/reference.

### Step 1 — Runtime whitelist only

Port only runtime assets from the preserved worktree:

1. the 17 tracked design/runtime files listed above;
2. the 23 new runtime templates/data files excluding duplicate 404;
3. localized page directories only under a separately reviewed localization
   slice.

Do not copy `reports/`, `TASK_LOG/`, screenshots, temporary staging output,
scripts or credentials.

### Step 2 — Separate content/governance changes

Review the 10 tracked content diffs independently before inclusion. The visual
templates can be ported first without silently bundling claim/privacy changes.
If a layout depends on a content field, add only that required field and
record the dependency.

### Step 3 — Choose one coherent language publication scope

Recommended coherent restoration:

- restore all six active locales already designed and tested:
  EN/DE/ES/IT/JA/KO;
- keep DE/ES indexable only as already governed;
- keep IT/JA/KO noindex/follow, sitemap-excluded, hreflang-excluded;
- omit FR/PT entirely.

Because changing selector data to only EN/KO would alter the recovered design,
this decision should be Owner-confirmed before source integration. Publishing
the localized routes is required; a selector pointing to non-deployed locale
routes is forbidden.

### Step 4 — Verification gate

On the clean branch:

- Hugo Extended 0.163.3 production and staging builds;
- compare route/sitemap/canonical/alias sets against approved expectations;
- 9 routes per active locale, PT/FR absent;
- IT/JA/KO noindex and sitemap/hreflang exclusion;
- desktop/tablet/mobile selector behavior and exact/fallback links;
- Header/Footer/home/interior visual regression;
- keyboard Escape/focus/touch checks, 0 overflow/errors;
- RFQ DOM field/options and Formspree endpoint unchanged;
- analytics unchanged, no real RFQ;
- `git diff --check`, file allowlist and clean diff review.

Only after local verification should a separate production-release approval be
requested. This audit does not push, deploy or modify production.

## 9. Expected impact of recommended restoration

- Production CSS grows from legacy 879-line system to preserved 3,199-line
  design system.
- Every page shell, homepage, card/list/single layout and footer changes to
  the approved redesign.
- Selector adds no new dependency and only links to generated pages.
- Full multilingual restoration introduces the 45 preserved localized pages;
  IT/JA/KO remain noindex, so only previously governed DE/ES pages become
  indexable. Owner must approve that publication scope.
- Existing production 404 and Cloudflare hosting stay intact.
- No DNS, Cloudflare, analytics, Formspree, Portuguese, Chinese or business
  claim change is part of visual recovery.

## 10. Audit limitation / status

This task performed read-only repository/live production inspection and wrote
only this audit/governance record. No website source, branch, commit, push,
deployment, DNS, Cloudflare, SSL, RFQ or analytics setting was changed.

`TASK 4.3.6 AUDIT COMPLETE — MISSING DESIGN ASSETS IDENTIFIED; RESTORATION PLAN READY`
