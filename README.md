# bundle-size-doctor

**See it:** real sample output from a real run below · **More skills by Mas Boy on Agensi:** [Mas Boy on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria) (affiliate link)

![logo](logo.png)

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Sample output (real run, excerpt)

From `predarena-report.md`:

```markdown
# Bundle weight report — app

node_modules (pnpm): **276.77 MB** across 313 packages.

## Heaviest packages (measured bytes on disk)

| Package | Size | Versions | Direct? |
|---|---|---|---|
| next | 183.39 MB | 16.4.6 | yes |
| typescript | 22.54 MB | 5.9.3 | yes |
| lightningcss-linux-x64-gnu | 9.59 MB | 1.32.0 | transitive |
| react-dom | 7.69 MB | 19.3.0 | yes |
| zod | 5.86 MB | 4.6.7 | transitive |
| eslint-plugin-react-hooks | 3.92 MB | 7.1.1 | transitive |
| axe-core | 3.28 MB | 4.14.1 | transitive |
| eslint | 2.88 MB | 9.39.5 | yes |
| es-abstract | 2.66 MB | 1.24.2 | transitive |
| jiti | 1.67 MB | 2.7.0 | transitive |
| pako | 1.58 MB | 2.2.0 | transitive |
| language-subtag-registry | 1.47 MB | 0.3.23 | transitive |

## Duplicate versions (17)

- **superstruct** × 2 (0.15.5, 2.0.2) — 0.64 MB total, ~0.17 MB is redundant copies (estimate)
- **minimatch** × 2 (11.0.9, 3.1.5) — 0.52 MB total, ~0.04 MB is redundant copies (estimate)
- **commander** × 3 (12.1.0, 14.0.2, 2.20.3) — 0.44 MB total, ~0.24 MB is redundant copies (estimate)
- **json5** × 2 (1.0.2, 2.2.3) — 0.31 MB total, ~0.08 MB is redundant copies (estimate)
- **globals** × 2 (14.0.0, 16.4.0) — 0.3 MB total, ~0.11 MB is redundant copies (estimate)
- **ws** × 2 (7.5.14, 8.23.1) — 0.27 MB total, ~0.12 MB is redundant copies (estimate)
- **semver** × 2 (6.3.2, 7.8.6) — 0.19 MB total, ~0.07 MB is redundant copies (estimate)
- **uuid** × 2 (14.0.3, 8.3.2) — 0.18 MB total, ~0.07 MB is redundant copies (estimate)
- **ignore** × 2 (5.3.2, 7.0.17) — 0.18 MB total, ~0.05 MB is redundant copies (estimate)
- **picomatch** × 2 (2.3.2, 4.0.7) — 0.18 MB total, ~0.09 MB is redundant copies (estimate)

## Build output: .next/static

17 JS/CSS files · 1257.9 KB raw · **364.4 KB gzip**

| File | Raw | Gzip |
|---|---|---|
| chunks/41cfhkau1j55p.js | 595 KB | 163.4 KB |
| chunks/0sec7lnnzd9g_.js | 223.9 KB | 70.1 KB |
| chunks/1g27q_c5qm78g.js | 160.6 KB | 44.3 KB |
| chunks/0cz1d0mv5g_q7.js | 110 KB | 38.7 KB |
| chunks/128l48q3rv1lj.js | 29.6 KB | 8 KB |
| chunks/15ud_9pd0boel.js | 26.8 KB | 7.1 KB |
| chunks/0c2hzlruqxsrh.js | 22.3 KB | 6.6 KB |
| chunks/2m51x_q6g-flg.css | 24.5 KB | 5.7 KB |

## Source scan (24 files, 9 packages imported)

Every direct runtime dependency is imported somewhere in source or required as a framework peer.
- KEPT (not a trim): react-dom (7.69 MB) is never imported directly but is a peerDependency of next — removing it breaks the framework.

## Ranked trim list

1. Dedupe commander: 3 versions installed (12.1.0, 14.0.2, 2.20.3) — align to one via overrides/dedupe — saves 0.24 MB (estimate (all but the largest copy))
2. Dedupe superstruct: 2 versions installed (0.15.5, 2.0.2) — align to one via overrides/dedupe — saves 0.17 MB (estimate (all but the largest copy))
3. Dedupe ws: 2 versions installed (7.5.14, 8.23.1) — align to one via overrides/dedupe — saves 0.12 MB (estimate (all but the largest copy))
4. Dedupe globals: 2 versions installed (14.0.0, 16.4.0) — align to one via overrides/dedupe — saves 0.11 MB (estimate (all but the largest copy))
5. Dedupe picomatch: 2 versions installed (2.3.2, 4.0.7) — align to one via overrides/dedupe — saves 0.09 MB (estimate (all but the largest copy))
6. Dedupe json5: 2 versions installed (1.0.2, 2.2.3) — align to one via overrides/dedupe — saves 0.08 MB (estimate (all but the largest copy))
7. Dedupe semver: 2 versions installed (6.3.2, 7.8.6) — align to one via overrides/dedupe — saves 0.07 MB (estimate (all but the largest copy))
8. Dedupe uuid: 2 versions installed (14.0.3, 8.3.2) — align to one via overrides/dedupe — saves 0.07 MB (estimate (all but the largest copy))
9. Dedupe eslint-visitor-keys: 3 versions installed (3.4.3, 4.2.1, 5.0.1) — align to one via overrides/dedupe — saves 0.06 MB (estimate (all but the largest copy))
10. Dedupe ignore: 2 versions installed (5.3.2, 7.0.17) — align to one via overrides/dedupe — saves 0.05 MB (estimate (all but the largest copy))
11. Dedupe debug: 2 versions installed (3.2.7, 4.4.3) — align to one via overrides/dedupe — saves 0.04 MB (estimate (all but the largest copy))
12. Dedupe eventemitter3: 2 versions installed (4.0.7, 5.0.4) — align to one via overrides/dedupe — saves 0.04 MB (estimate (all but the largest copy))

## Honest limits

Disk bytes ≠ shipped bytes: node_modules includes dev-only code, source maps and unminified files; build gzip totals count every static chunk, not per-route first-load. Unused-dependency detection is import-based — packages loaded via config files, plugins or dynamic strings can be missed, which is why config-only tools are excluded and every removal should be verified by a rebuild. Savings marked "estimate" need a rebuild to confirm.
```

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

The weight trio: Dependency Auditor asks "should these packages be here?", Bundle Size Doctor asks "what do they cost?", Project Doctor asks "why won't it start?" — run all three before a release. See the creator profile.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
