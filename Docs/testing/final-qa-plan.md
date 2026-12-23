# FundTrail: final end-to-end QA plan

The last full QA pass before ship. It runs **unattended**: the steps a person has to do are moved
out to a "Needs you" list at the end, and the run carries on without them.

- **Build under test:** one fixed commit, written in the report header. Default is the current
  `feature/animated-logo-skeletons-empty-states` tip (`aaea88d`, = `Dev` + logo/skeleton/empty-state work).
- **Baseline:** the 116 cases in [`regression.md`](regression.md) across 17 groups, plus the extra
  coverage below (static gates, rules, stress, perf, security, sync edge cases).
- **Output:** `Docs/testing/qa-report-2026-11.md` plus screenshots and logs in
  `Docs/testing/qa-evidence/`. Each case gets Pass, Fail, Blocked or Needs-you, and the evidence for it.

## 0. Environment and tooling

| Item | Value |
|---|---|
| Device A | `Pixel_10_Pro` AVD, API 37 (installed). Driven over `adb` from `%LOCALAPPDATA%\Android\Sdk\platform-tools` |
| Device B (min SDK) | API 26 Play image **not installed**. See N-1. Without it, column A is marked Blocked |
| Driving the UI | `adb shell uiautomator dump` → parse node bounds/text → `adb shell input tap/text/swipe/keyevent`; `screencap` for evidence; `logcat` for crashes |
| Accounts | Throwaway email accounts created through the app's own sign-up (`qa.fresh.<ts>@example.com`, `qa.demo.<ts>@example.com`) in the project's Firebase Auth. Passwords are generated and kept in `qa-evidence/accounts.local` (gitignored, never committed) |
| `demo` data | Seeded **through the UI** on an emulator account (accounts, categories, 30 days of expenses, 4 income sources, 1 project with milestones, recurring items, goal LKR 490,000 / saved 11,200) so the seeding itself tests the UI |
| Clock control | Emulator auto-time off + `adb shell date` / `cmd alarm` to move time for overdue milestones, 90-day reviews, 7-day welcome-back, expected salary day |

Crash watch runs the whole time: `logcat -b crash` plus `FATAL EXCEPTION` / `ANR` grep. Any hit is a P0 bug.

## 1. Static and automated gates (no device)

| # | Check | Command | Pass bar |
|---|---|---|---|
| G-1 | CI parity | `./gradlew assembleDebug testDebugUnitTest lintDebug` | Green, 0 lint errors |
| G-2 | Unit tests ×3 (catch flaky races) | `testDebugUnitTest --rerun-tasks` ×3 | Same result every run |
| G-3 | Release build / R8 | `./gradlew assembleRelease` | Builds. Unsigned without `keystore.properties` (N-4) |
| G-4 | Dependency / config sanity | `./gradlew :app:dependencies`, manifest merge report | No debug-only libs in release; `allowBackup`/exported components reviewed |
| G-5 | Secrets in repo/APK | grep tree + `apkanalyzer` / unzip of the APK for keys, tokens, `google-services.json` in git | None committed |
| G-6 | Firestore rules | `cd rules-tests && npm i && npm run test:rules` (emulator, offline) | All rules cases pass. Also closes the open evidence item in `rules.md` |

## 2. Instrumented tests (device A)

| # | Check | Command |
|---|---|---|
| I-1 | Existing androidTests (`DaoTest`, `QuickAddSheetTest`, example) | `./gradlew connectedDebugAndroidTest` |
| I-2 | Room migration / fresh install / upgrade install | Install previous `Dev` APK, add data, install the build under test over it: no crash, data kept |

## 3. Functional E2E: the 116 regression cases

Run every group in `regression.md` on device A through `adb`. Order, so later groups have data:

1. **REG-AUTH** (9): sign-up, duplicate email, wrong password keeps email, sign-out clears cached figures, persistence across force-stop, user isolation (FR-07), skip all onboarding. Password reset (FR-04): triggers it and checks the confirmation; receiving the email is N-2. Google Sign-In is N-3.
2. **REG-QA** (12): FAB → amount focused + numeric keypad, defaults (FR-31), amount-only save → Uncategorised, chip order, suggestion and learned correction (FR-23/24), back-dating, save-and-add-another, edit/delete/undo, FX expense, inline validation (0, negative, empty, huge, decimals).
3. **REG-TXN** (10): history grouping, pagination, filters, search, add/rename/archive accounts, balance formula (FR-12), transfers excluded from totals (FR-61/62).
4. **REG-INC** (7), **REG-FX** (6), **REG-INV** (5): sources, expected salary confirm + variance, AdSense EXPECTED→ACTUAL, crypto signed YTD, **stored LKR never recomputed** (FR-48), milestones overdue after a clock jump, mark received links income.
5. **REG-GOAL** (9), **REG-STS** (6): required monthly (39,900 for the scenario), pace, status, projection, infeasible banner + adjustments, revision history, crypto toggle, what-if, goal reached/archive.
6. **REG-REC** (6): templates, due prompt confirm with edited amount, unconfirmed not counted, monthly total, 90-day review, pause/end keeps history.
7. **REG-INS** (11): dashboard month summary, split, ranked categories, month switch, pending strip, live update after every change, one-day data, no streak or "incomplete" wording (FR-106), welcome-back after 7 days.
8. **REG-NOTIF** (4): off by default, reminder fires (set 2 min ahead), API 33+ permission grant **and** deny, tap opens the right screen.
9. **REG-WID** (5): add widget through the launcher with scripted long-press/drag. If the launcher fights automation the case is N-5. Then values update and locked state.
10. **REG-LOCK** (6): set emulator PIN (`locksettings set-pin`) + enrol fingerprint, `adb emu finger touch 1` to unlock, wrong finger, background → relock, notification deep-link behind lock.
11. **More / settings**: income estimate (FR-58), CSV export (FR-116, pull the file and check columns, transfers, currency fields), **delete account** (FR-117) last, on a throwaway account, then confirm sign-in fails and data is gone.

**Cross-checks for every money figure:** the dashboard, history, account balance and CSV must agree.
A spreadsheet-style recomputation from the seeded data is the oracle.

## 4. Network and sync (REG-NET + extras)

`adb shell svc wifi/data disable|enable` and `cmd connectivity airplane-mode`.

- Offline banner on/off, offline add/edit/delete, force-stop while offline, reconnect → synced (verified by sign-out/sign-in, which clears Room and repopulates from Firestore).
- Extras: flaky network (toggle every few seconds while saving), two emulator sessions on one account (live listener update, last-write-wins on the same record), load-failure message + retry (FR-111).

## 5. Interrupts and configuration (REG-INT + extras)

Rotation on every screen with a form half-filled; process death (`am kill` in background) → state restored;
dark/light switch (`cmd uimode night`, FR-118); font scale 1.3 and 2.0; display size large; locale/RTL
pseudo-locale for clipping; incoming call/notification over quick-add; back-gesture from every screen
(no exits to blank screens, no back-stack loops).

## 6. Non-functional

| Area | How | Pass bar (SRS NFR) |
|---|---|---|
| Cold/warm start | `am start -W` ×10, median | Per NFR-01..04 |
| Quick-add save latency | timestamp tap → list update from logcat/screens | < 1 s (NFR) |
| Jank | `dumpsys gfxinfo com.fundtrail` after scrolling history with 500+ entries | Janky frames reported |
| Memory | `dumpsys meminfo` before/after long session | No unbounded growth |
| Stability | `monkey -p com.fundtrail --throttle 250 -s <seed> 10000` ×3 seeds, signed-in | 0 crashes/ANRs; seeds recorded to reproduce |
| Accessibility (REG-A11Y) | uiautomator dump: missing `content-desc` on icons, touch targets < 48dp, text at 2.0 font scale; TalkBack flow is N-6 | NFR-15 |
| Security | manifest exported components, `FLAG_SECURE` on lock, `run-as` look at prefs/DB for plaintext secrets, logcat for PII/tokens, cleartext traffic off | NFR-10..13, 25 |
| Privacy / tone | screenshot review for shaming copy, streaks, "failed" states (NFR-14, FR-97/106) | |

## 7. Installation and release (REG-INST)

Fresh install, upgrade over previous build, uninstall/reinstall (data comes back from Firestore),
clear-data, release APK install + smoke (needs a signed APK: N-4).

## 8. Bugs and reporting

- Each failure: ID, severity (P0 crash/data loss/wrong money → P3 cosmetic), repro steps, expected vs
  actual, screenshot, logcat excerpt, requirement ID.
- **Fixing:** none during the run (the build stays fixed). The fixes come after, with your OK.
- **GitHub:** nothing is filed or posted automatically. Bugs are drafted in the report; filing them as
  sub-issues of #272 happens only on your say-so.
- Report header: commit, devices, pass rate per group, P0/P1 list, the Needs-you list with exact steps.

## Needs you (left out of the run, reported with exact steps)

| ID | What | Why it needs you |
|---|---|---|
| N-1 | API 26 Google Play emulator image (~1 GB download) for column A | A download needs your OK. Say yes and I'll fetch it and run column A too |
| N-2 | Password-reset email arrives and the link works (FR-04) | Needs a real inbox |
| N-3 | Google Sign-In (FR-05, REG-AUTH-09) | Real Google account + consent screen |
| N-4 | Signed release APK smoke (REG-INST) | `keystore.properties` + keystore are yours; I won't touch the secrets |
| N-5 | Widget placement, if launcher automation fails | Drag-and-drop on the home screen |
| N-6 | TalkBack walkthrough + physical-phone pass (column C) | A human ear and a real device |
| N-7 | Firebase console check that test accounts/data were deleted afterwards | Console sign-in |

## Run order and estimated time

G-1..G-6 → I-1/I-2 → seed `demo` → §3 groups in order → §4 → §5 → §6 → §7 → delete-account case
→ cleanup of test accounts → report. Roughly 4–6 hours unattended on one emulator.
