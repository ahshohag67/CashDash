# CashDash — Final audit report

## 1. What was read
All uploaded material: the MoneyFlow v2.10, v2.11, v2.14 and repository variants (`Moneyflow-main*`, `phase1-naming-themes`), the five Mistpier notebooks (design, bilingual, PWA standard, product, app patterns), the verified audit and feature list, the Cashew sample, the APK workflow, the CashDash mission text and the logo.

## 2. Verified vs proposed vs unsupported
| Claim | Status |
|---|---|
| Money maths (transfers/loans/adjustments not income or expense, balances derived) | Verified by node tests |
| Ledger auto-direction, duplicate-person merge | Verified |
| Offline via service worker | Verified in Chromium (offline reload, cache cleanup) |
| Backup/restore, CSV and Cashew import | Verified, incl. damaged and hostile files |
| Google Drive sync | Removed earlier at the owner's request; no code remains |
| Push notifications on a static site | **Unsupported** – not possible without a server or the native app |
| Music | Not shipped (needs a licensed track; never autoplays) |
| APK | Postponed by the owner; workflow not tested |
| "Green must never be in sepia/night" | Applied: income is gold in these two themes |

## 3. What was changed (v2.15 → CashDash 1.0)
- New name, repo layout, manifest, service-worker caches (`cashdash-app-v1.0.0`), PIN salt, backup file names.
- New storage key `cashdash_v1`; one-time **copy** from `moneyflow_v2` (old key never touched or deleted, old PIN dropped so nobody is locked out).
- Brand: icons built from the supplied logo (192, 512, maskable, brand mark, SVG), header with logo, "Cash" dark + "Dash" orange wordmark, tagline "Your money. Your moves." Default language English.
- Design: Mistpier clay layer applied (raised cards, sunken inputs, hero card never dark). **Sepia** (default light) and **Night** (default dark) re-coloured to the logo's brown / cream / caramel; the day/night button switches Sepia ⇄ Night. The other 5 themes are kept (they are placeholders until the owner supplies new theme data).
- Removed: Delius font (extra download), old "leaf" header icon, old cache-name cleanup rules for MoneyFlow.
- Kept from v2.15: service-worker fix (always fetch fresh files on install/update – cause of the broken header on the live MoneyFlow site was a mix of old and new files).

## 4. Honest note on "from scratch"
The money core, import code and forms were already verified by hundreds of automated checks, so they were carried over rather than rewritten – rewriting verified accounting code would add risk, not value. Everything user-visible (identity, theme, header, storage, SW, docs) is new. The code is still plain global scripts without a bundler; this keeps GitHub-Pages deployment simple but means a future refactor into modules would be the next structural step.

## 5. Tested
Node: 34 + 28 + 13 + 16 + 17 + 20 + 9 (migration) checks, XSS probe (no leaks), contrast (7 themes, 0 low-contrast pairs).
Chromium (Playwright, 390×844): all phase browser suites (forms, ledger, transfers, import, backup/restore, PIN, themes, sound, fake-Capacitor save), plus `phase7-browser`: migration, header/logo, manifest, no console errors on 8 pages, no horizontal scroll.
Screenshots checked by eye: Home and New transaction in Sepia, Home in Night.

## 6. NOT tested (cannot be, here)
Real Android/iPhone, installing the PWA, a real service-worker update on GitHub Pages, the Share sheet, battery, real speaker, APK build, fonts load (the sandbox blocks Google Fonts; fallback fonts were used), how the 5 untouched themes look with the clay layer on a phone.

## 7. Known limits
- Fonts come from Google Fonts on first load (then cached); offline first run falls back to system fonts.
- localStorage can be cleared by the browser under storage pressure; the app asks for persistent storage and a JSON backup is the real safety net. Back up regularly.
- No critical bug is known; none can be promised for untested devices.
