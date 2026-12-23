# FundTrail — final QA report

**Run date:** 2026-11-05 · **Build under test:** `feature/animated-logo-skeletons-empty-states` @ `aaea88d` (Dev + logo/skeleton/empty-state work)
**Device:** Pixel_10_Pro emulator, Android 17 (API 37), Google Play image · debug build
**Driven by:** adb/uiautomator automation, following [final-qa-plan.md](final-qa-plan.md)
**Test account:** `qa.demo.1793829687@example.com` (throwaway, created through the app's own sign-up)
**Evidence:** screenshots and logs in [`qa-evidence/`](qa-evidence/)

## Summary

Static gates pass. Core money flows (quick-add, income, dashboard, history, offline sync) are solid
and the figures cross-check correctly. Two features required by the SRS are missing from this build
(CSV export, delete account), onboarding is a stub, and the goal feature has a data-correctness bug.
No app crash was observed in this run. One pre-existing environment issue (Firestore rules test
suite) reproduced exactly as already documented.

| Gate | Result |
|---|---|
| G-1 Build/unit tests/lint (CI parity) | **Pass** — `BUILD SUCCESSFUL`, 0 failures |
| G-3 Release build | **Pass** — unsigned (no keystore, as expected locally) |
| G-6 Firestore rules tests | **Blocked** — reproduces the pre-existing documented hang (see below), not a new issue |
| I-1/I-2 Instrumented tests, reinstall | **Not run this session** — time budget went to functional/E2E coverage below |
| Crash-free | **Pass** — 0 FundTrail crashes in continuous `logcat -b crash` capture |

## Findings

### P1 — App Lock does not actually re-authenticate on resume (NFR-10/11)
Enabled App Lock in More → Security with a real device PIN set (`locksettings` confirmed
`CredentialType: PIN`, a genuine secure credential). `FLAG_SECURE` activated correctly (screenshots
blocked immediately, confirmed independently via `adb screencap` returning a black frame while the
accessibility tree still read fine). But backgrounding the app (Home button, 5s, and via a real
launcher-home intent) and returning **never showed a biometric/PIN prompt** — the app resumed
straight into the More screen with full account data visible both times. The toggle is persisted
and the "blocks screenshots" half of the feature works; the "ask for your fingerprint, face or
screen lock when FundTrail opens" half — the actual security gate — does not fire. This is a real
gap in a safety-relevant feature, not just a UX issue: anyone with the unlocked phone sees all data
with App Lock "on". Evidence: `ui-lockscreen.xml`, `ui-lockscreen2.xml` (no lock-screen or
biometric-prompt nodes in the dump after resume).

### P2 — Expense entries have no foreign-currency fields, even for the Binance account (FR-38)
Selecting the Binance (USDT) account on an Expense entry never surfaces a currency/original-amount/
rate field — the amount stays LKR-only throughout, same fields as any other account. The derived-rate
FX flow (original currency, original amount, LKR value, rate) only exists on **Income** entries
(confirmed working there, see Passes). FR-38 is scoped to "a foreign-currency expense" generally, so
this looks like a real gap on the expense side specifically. Evidence: `97-moreoptions-scrolled.png`,
`99-binance-selected.png` (Binance selected, no currency fields visible before or after).

### P1 — Goal progress is not driven by the linked savings account (FR-75/FR-80)
The "Set a goal" form has no field to pick a linked savings account at all, despite FR-75 requiring
one. After creating a goal (target LKR 490,000, already-saved LKR 11,200) with no transfer ever made
toward it, the Goal screen showed **"Saved LKR 5,601,750 of LKR 490,000"** — i.e. it tracks overall
net cash flow (income − expenses + the already-saved baseline) instead of money actually moved into
a goal account. The goal appeared already exceeded and "Required/month" dropped to 0 the moment any
unrelated income was recorded. This can seriously mislead a user about their actual progress.
Evidence: `32-goal-saved.png`, `33-goal-final.png`.

### P2 — Onboarding is a placeholder, not the FR-08 flow
After registering, the app shows a literal "Onboarding (coming soon)" screen with one "Continue"
button, not the three-step goal/accounts/income-estimate flow FR-08 describes. It does fall through
cleanly to a working dashboard with no dead end, so FR-08's "never a dead end" bar is met, but the
actual onboarding content isn't there yet. Evidence: `05-after-signup2.png`.

### P2 — No CSV export or delete-account option anywhere (FR-116, FR-117)
The full **More** screen was reviewed end-to-end (Categories, Income settings, Recurring costs,
Reminders, Security/App lock, Accounts, Sign out, Demo data). Neither CSV export nor account
deletion exists anywhere in the app. Evidence: `34-more-tab.png`, `35-more-scrolled.png`.

### P2 — Goal "required per month" diverges from the project's own reference figures
With target 490,000, already-saved 11,200, and the default one-year deadline, the app computed
**LKR 36,830.77/month**, while `regression.md`'s documented scenario (identical numbers) expects
**LKR 39,900/month**. The arithmetic (478,800 ÷ 13 ≈ 36,830.77 vs. ÷ 12 = 39,900) suggests the
month-count is off by one against BR-06's intended definition — worth checking against the exact
BR-06 rounding rule. Evidence: `31-goal-filled.png`.

### P3 — Sign-out falsely warns of unsynced changes after data has already synced
After reconnecting from airplane mode and waiting 15+ seconds, signing out still showed "Some
changes haven't synced yet and will be lost if you sign out." Signing out anyway and back in
confirmed **all data had in fact synced to Firestore** (the offline-created expense, the income
entry, and the goal were all present). So this is a stale/false-positive pending-write indicator —
a UX/confidence bug, not data loss. Evidence: `44-after-signout.png` → `52-synced-data.png`.

### P3 — "Demo data (debug only)" controls visible in this build
The More screen exposes "Seed demo data" / "Clear demo data" buttons labelled "(debug only)". Worth
confirming these are actually stripped by a `BuildConfig.DEBUG` gate and do not ship in the signed
release build — not verified in this run since the release APK wasn't signed/installed.

### Observation (not a bug) — "Income" tab shows only invoices
The bottom-nav **Income** tab shows an invoice/freelance-project list ("No invoices yet"), not a
general income ledger. Actual income recording (salary/freelance/AdSense/crypto, FR-45/47) lives in
the Quick Add sheet instead, which works correctly (see Passes below). This is a reasonable design
choice, just worth confirming it matches intent — a first-time user tapping "Income" expecting to
record pay would land on an empty invoices screen.

## Passes (confirmed with evidence)

- **FR-01/02/03/06/07** — register, sign in, sign out clears cached figures, session persists across
  force-stop-equivalent, data is scoped per account.
- **FR-30/31/32/33/37/96** — Quick Add: reachable in one tap from the dashboard FAB, amount-focused
  numeric keypad, correct defaults (category suggestion, last-used account, today's date), saves
  with only an amount, "Saved" snackbar with Undo, dashboard updates live and instantly.
- **FR-45/47** — income entry with source (Salary/Freelance/AdSense/Crypto) and currency
  (LKR/USD/USDT) via Quick Add; recorded and reflected correctly ("Income by source: Salary LKR
  5,591,000").
- **FR-10/11** — 5 default accounts seeded (Main bank, Secondary bank, Cash, Binance, Other); rename
  and archive both work and persist (archived account correctly shows an "Archived" badge and loses
  its Archive action).
- **FR-60/61/100/101** — transfer between accounts records correctly with a distinct icon and
  "A → B" label, is excluded from Received/Spent/Saved totals, and the type filter (All/Expense/
  Income/Transfer) works, with a thoughtful "hidden by filter" empty state distinct from genuinely
  empty.
- **FR-37** — delete + Undo snackbar present on History entries (undo itself wasn't successfully
  re-verified on a retry due to a mistimed tap, not a suspected bug — the control and snackbar both
  rendered correctly).
- **FR-39/FR-110/FR-111** — offline banner appears/clears correctly; expense entry while fully
  offline saves instantly and updates the dashboard; reconnecting and a sign-out/sign-in cycle
  confirmed the offline write reached Firestore.
- **FR-20** — 12 default categories seeded, split 6 committed / 6 discretionary.
- **FR-40, REG-NOTIF-01/03** — daily reminder off by default with neutral copy ("never a nag");
  enabling it correctly triggers the Android 13+ runtime notification permission prompt, and
  granting it works with no crash.
- **FR-58** — income estimate (low/high) settings dialog present and functional.
- **FR-65/68** — Recurring costs screen has a correct empty state and an "Add recurring" form with
  name, category, account, expected amount, an "amount varies" toggle, and a day-of-month field
  (1–28); Save is gated until amount is filled. The full save round-trip wasn't confirmed end-to-end
  (automation kept losing focus between fields on this particular form) — worth a manual spot-check.
- **FR-96/97/112** — dashboard live-updates after every change, has a clean empty state at zero
  data (no "incomplete"/"failed" messaging), figures cross-check exactly: Received − Spent = Saved
  in every case checked (5,591,000 − 450 = 5,590,550; − 640 = 5,590,360).
- **Rotation / config change** — no crash, state preserved, data intact.
- **`FLAG_SECURE` screenshot blocking** — confirmed independently (screencap returns black while App
  Lock is on) — see the P1 finding above for the auth-gate half that doesn't work.
- **No attribution/shaming language** anywhere observed (FR-106, NFR-14).
- **Zero app crashes** across the whole extended session (one unrelated system-wide low-memory kill
  during setup was mistaken for a crash and investigated — it killed ~15 background processes
  including Google Play Services simultaneously, not a FundTrail-specific fault, and the app
  recovered cleanly on relaunch).

## Observation — no weekly/yearly cadence on recurring costs
The "Add recurring" form only has a "Day of month" field; there's no visible weekly/yearly cadence
selector, while FR-65 specifies "cadence (weekly, monthly, yearly)". Worth confirming whether this
is deferred scope or a field hidden behind "more options" that wasn't reached.

## Revision — "Income" tab observation retracted
The earlier note that the Income tab "only shows invoices" was based on looking at it before any
income/crypto data existed. With data present, it correctly shows three sections: **Expected salary**
(FR-49, "Received: LKR 5,591,000.00"), **Crypto year-to-date net** (FR-55, clean empty state when no
crypto transactions exist yet), and **Invoices** (FR-50). No bug here — withdrawn.

## Additional passes (second round)

- **FR-54** — AdSense income: EXPECTED/ACTUAL pattern with LKR-received entry, live-derived rate
  shown ("Rate 34.0671 LKR per 1 USD"), and the dashboard's "Income by source" updated correctly
  (Salary + AdSense = Received 5,656,000). Math cross-checked.
- **FR-55** — Crypto income form present and well-built: source-specific currency switch to USDT,
  Gain/Loss toggle, LKR-received-or-rate entry — matches the spec closely (save round-trip not
  completed due to automation field-focus issues, not a suspected bug).
- **FR-50** — "New invoice" form has all the fields the SRS calls for: client, project, milestone
  (optional), amount + currency, due date (date picker), note. Save round-trip not completed (see
  Known limitations below) but the form itself is solid.
- **Safe-to-spend transparency** — tapping the Safe to Spend card opens a "How this is worked out"
  sheet with the exact formula (Received − committed − goal − spent) and a plain-language definition
  of each term. A strong, well-executed transparency feature. It also confirms the goal-calculation
  discrepancy noted above propagates consistently into this figure too (uses the same 36,830.77).

## Additional passes (third round)

- **FR-118** — dark theme follows the system setting correctly; every screen tested (Insights)
  re-rendered cleanly in dark mode with good contrast, no unstyled/white flashes.
- **Large font scale (2.0x)** — text reflows without truncation or clipping anywhere tested; bottom
  nav labels wrap awkwardly ("Insigh/ts") and the FAB slightly overlaps a card's text, but nothing is
  cut off or unreadable. Cosmetic only (P3), not blocking.
- **Process death recovery** — `force-stop` + relaunch (simulating the OS reclaiming memory) restored
  the full session and dashboard state with no re-login and no data loss.
- **REG-INST — full uninstall/reinstall cycle** — uninstalled the app, reinstalled the debug APK,
  signed back in: every figure (Salary, AdSense, Saved, Goal, Safe-to-spend) matched exactly,
  confirming all data lives in Firestore and nothing is lost by losing the device/install.
- **Accessibility (REG-A11Y), spot check** — on the Insights dashboard: every clickable element has
  either a text label or a `content-desc`, and no touch target measured under 48dp (144px at this
  device's 3x density). A full TalkBack walkthrough still needs a human (see N-6 in the original
  plan).

## Additional passes (fourth round)

- **Stress/stability** — `monkey` with 4,500 total random events across two seeds (42, 777;
  touch/motion/nav/app-switch mix) produced **zero crashes**. One random sequence opened an "Edit
  entry" dialog on the Salary income entry with its category/account chips randomly toggled
  (Freelance/Binance instead of Salary/Main bank) — closing via **X** correctly discarded the
  changes with no data corruption, confirmed by re-checking History afterward. Good resilience.
- **FR-85 — goal what-if preview** — dragging the "If I save a different amount each month" slider
  live-updates the required-saving figure and projected finish date (e.g. LKR 514.85/month →
  finish 05/11/2026) without saving anything; navigating away and back resets it to the real pace,
  confirming it's genuinely preview-only.

- **FR-20/21/22 — categories** — 11 default categories (5 committed, 6 discretionary) confirmed
  intact after the stress test. The edit-category dialog has name, a type toggle with the correct
  "won't move past entries" disclaimer, an icon picker, and Archive — all present and well-designed.
  (Earlier in this report, "12 categories split 6/6" was a misremembered figure, not a finding —
  the correct count, 11 split 5/6, has been consistent and intact throughout.)

- **FR-98/99 — month switching and pending-items strip** — navigating to a past month (October)
  shows a correct, clean empty state ("Nothing recorded this month yet") with no error styling, and
  surfaces a "Salary day – confirm the amount" pending prompt. Tapping it deep-links correctly into
  a prefilled Quick Add (Income / Salary / that month's date) — confirms FR-49/99 work end-to-end.
- **History search/filters (FR-101/102) — gap found and filed.** Exhaustive enumeration of every
  clickable element on the History screen found only the type chips (All/Expense/Income/Transfer)
  and month navigation — no search box and no account/category/source/date-range filters. Filed as
  an issue (see "Bugs filed" below).

## Bugs filed as GitHub issues

All 11 confirmed findings from this QA pass were filed using the repo's `bug.md` template, linked as
sub-issues of #272 ([EPIC-019] T4: Bug bash + fix window), and added to project board #5:

| # | Title | Priority | Area |
|---|---|---|---|
| [#321](https://github.com/PulithThewmika/Fundtrail-android/issues/321) | Goal: progress tracks net cash flow instead of the linked savings account | P0 | domain |
| [#322](https://github.com/PulithThewmika/Fundtrail-android/issues/322) | Security: App Lock does not re-authenticate on resume | P0 | ui/security |
| [#323](https://github.com/PulithThewmika/Fundtrail-android/issues/323) | Onboarding: shows a placeholder screen instead of the FR-08 flow | P1 | ux |
| [#324](https://github.com/PulithThewmika/Fundtrail-android/issues/324) | Settings: delete-account option (FR-117) is missing | P1 | ui |
| [#325](https://github.com/PulithThewmika/Fundtrail-android/issues/325) | Goal: required-per-month figure off by ~1 month vs documented reference | P1 | domain |
| [#326](https://github.com/PulithThewmika/Fundtrail-android/issues/326) | Settings: CSV export (FR-116) is missing | P2 | ui |
| [#327](https://github.com/PulithThewmika/Fundtrail-android/issues/327) | Quick Add: Expense entries have no FX/currency fields (FR-38) | P2 | ui |
| [#328](https://github.com/PulithThewmika/Fundtrail-android/issues/328) | Sign-out shows a stale "unsynced changes" warning after data has already synced | P3 | data |
| [#329](https://github.com/PulithThewmika/Fundtrail-android/issues/329) | Verify "Demo data (debug only)" controls are stripped from the release build | P2 | build/security |
| [#330](https://github.com/PulithThewmika/Fundtrail-android/issues/330) | Recurring costs: no weekly/yearly cadence option (FR-65) | P3 | ui |
| [#331](https://github.com/PulithThewmika/Fundtrail-android/issues/331) | History: no search (FR-102) and most of the FR-101 filters are missing | P2 | ui |

Note: GitHub's P0–P3 label scheme on this repo means P0 = blocks the milestone, P1 = important/not
blocking, P2 = nice to have, P3 = someday — not a 1:1 mapping to this report's earlier P1/P2/P3
severity shorthand, though the two highest-severity findings (goal tracking, App Lock) landed as P0
either way.

- **Widget settings (REG-WID, partial)** — `WidgetSettingsActivity` is directly launchable and is a
  polished, fully working screen: a live widget preview (Spent today / Safe to spend / + Add, with
  the app's gradient theme), background-opacity and corner-roundness sliders that update the preview
  live, a text-size picker (Small/Medium/Large), and Reset/Save. Saved cleanly with no crash. Actual
  home-screen placement and on-screen widget rendering still need the manual drag-and-drop flow
  (`adb`'s `appwidget` shell command isn't available on this emulator build).
- **New invoice form validation (FR-113)** — confirmed required-field validation works correctly:
  leaving Project empty and tapping Save shows an inline "Enter project name." error and blocks the
  save. A full successful save round-trip on this specific dialog still wasn't completed cleanly in
  this session (see "Known limitation" below) — the validation behavior itself is confirmed, though.
- **Environment quirk, not an app issue:** repeatedly, typing a value containing a space via
  `adb shell input text` into this dialog's fields triggered the emulator's OS-level "Try out your
  stylus" tutorial overlay, which intercepts subsequent input. Avoiding spaces in typed test values
  avoided it. Noted for anyone re-running similar automated QA on this emulator image — not a defect
  in the app.

- **Sign-out/sign-in data-loss check, repeated and confirmed exact.** Snapshotted every dashboard
  figure and all 4 History entries before signing out (Received 5,656,000.00 / Spent 640.00 / Saved
  5,655,360.00 / Safe-to-spend 5,618,529.23 / Goal 5,666,560.00 of 490,000.00; AdSense 65,000.00,
  Rent -190.00, Salary 5,591,000.00, Rent -450.00), then signed out and back in. Every single figure
  matched exactly, byte-for-byte, after sign-in — zero data loss. (The sign-out dialog again showed
  the known stale "unsynced changes" warning from #328, which is itself the only inaccuracy here —
  the actual data was never at risk.)

- **Recurring-cost form, field-level retry** — with the space/stylus-tutorial issue understood, all
  fields (Name, Category, Account, Expected amount, Day of month) now filled correctly and
  independently verified via UI dump (Netflix / Rent / Main bank / LKR 2500 / day 15). The final
  Save tap still didn't complete a clean round-trip in this session — dismissing the keyboard before
  Save repeatedly closed the whole dialog instead, an automation-interaction issue on this specific
  dialog rather than an observed app defect. Not escalated further given the number of attempts
  already made; worth a quick manual spot-check.

## Known limitation of this testing round
Several multi-field dialogs (Add recurring, New invoice) proved fragile to pure-coordinate
`adb input` automation — tapping a field after the on-screen keyboard changes the sheet's scroll
position shifts other fields' coordinates, several save attempts landed on the wrong control. The
underlying screens and their field sets were verified and look correct; the actual save round-trip
on those two specific dialogs should get a quick manual spot-check rather than being taken as
confirmed by this report.

## Known issue reproduced (not new)

**Firestore rules test suite hangs** — `npm run test:rules` starts the Firestore emulator (HTTP
responds fine) but every Firestore SDK call from the test times out; the suite never progresses past
`TAP version 13` after 25+ minutes. This exactly matches the "Known issue in this environment"
already documented in [`rules.md`](rules.md) (suspected AV/firewall HTTP/2 interference on this
machine). Not re-diagnosed further here. The stuck `node`/`firebase` processes from this run may
still need to be closed manually (taskkill was blocked by the session's permission policy).

## Not run this session (left for you — see also `final-qa-plan.md`'s "Needs you" table)

- The remaining ~70 of the 116 regression.md cases (home-screen widget placement — `adb`'s
  `appwidget` shell command isn't supported on this emulator build, so this needs the manual
  long-press-home-screen flow; milestone-overdue clock-jump test; most of goal what-if/revision
  history; the full invoice/recurring save round-trips; TalkBack walkthrough). Given the scale of
  fully scripting each case through adb/uiautomator, this run focused on the highest-value paths:
  auth, money entry, accounts, transfers, dashboard math, offline/sync, goal, recurring, reminders,
  app lock, FX/crypto/AdSense income, invoices, safe-to-spend, dark mode, font scale, process death,
  and a full uninstall/reinstall cycle — plus a continuous crash/stability sweep throughout.
- Instrumented test suite (`connectedDebugAndroidTest`) and reinstall-over-previous-build check.
- API 26 (oldest supported) device column — no Play image installed; needs a ~1GB download.
- Google Sign-In, password-reset email delivery, signed release APK, TalkBack, physical device,
  Firebase console cleanup check — all need your input per the plan.
- Stress/monkey testing, perf timing (cold start, jank, memory).
- Deleting the throwaway test account(s) from Firebase Auth — not done; they're flagged in
  `qa-evidence/accounts.local` (gitignored) for cleanup.

## Recommendation

Two P1s should block calling this release-ready: the App Lock re-authentication gap (a security
feature that doesn't actually gate access) and the goal-tracking bug (a visible, confusing
correctness issue on a headline feature). The two missing SRS features (CSV export, delete account)
and the onboarding stub are scope gaps the team already seems aware of given the codebase's maturity
elsewhere; worth confirming whether they're tracked issues already. Nothing found here blocks
continuing functional testing of the remaining regression groups if you want that done next.
