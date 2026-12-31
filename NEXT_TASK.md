# NEXT TASK — Owner Production Review for Design Restoration

## Completed local status

`TASK 4.3.7 COMPLETE — DESIGN SYSTEM AND MULTILINGUAL RESTORATION READY FOR PRODUCTION REVIEW`

- Branch: `codex/alumcasting-design-restore-4-3-7`
- Base: `7a84fc028c6567ffc451b8d9429b02037d3710e9`
- Runtime commit:
  `2f73d06a9597a677f4470a3c1eedc804b7c4982b`
- Worktree:
  `C:\Users\Ansonzhang\.codex\worktrees\alumcasting-design-restore-t4-3-7\alumcasting`
- 85 runtime files; all builds/tests pass; not pushed or deployed.

## Owner review required

Confirm publication scope before any push/preview/production task:

1. six visible locales EN/DE/ES/IT/JA/KO;
2. DE/ES indexable with reciprocal EN/DE/ES hreflang;
3. IT/JA/KO `noindex, follow`, absent from sitemap/hreflang;
4. FR/PT absent;
5. eight excluded English claim/privacy content edits remain outside this
   design restore.

After approval, create a controlled release/preview workflow from this exact
commit. Re-run production-preview HTTP, selector, RFQ mock, 404, canonical,
sitemap, hreflang, asset and redirect checks before requesting production
deployment.

## Prohibited until separate approval

- No push or merge to main.
- No Cloudflare Production deployment.
- No DNS/SSL/redirect changes.
- No claim/privacy/Korean English content edits beyond the two included
  required Korean localization files.
