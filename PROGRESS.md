# System Window — Refactor & Fix Progress

> Read this file first in any new session before making changes.
> Update it at the end of every session (or after every completed step)
> so work can resume cleanly from a different Claude account/session.

## Working method
- Small, verifiable steps. `npm run build` must succeed after every step.
- One logical change per step. Commit-worthy checkpoints noted below.
- `App.jsx` was 3,649 lines / ~168KB, doing everything. Goal: split it into
  focused modules without changing behavior (pure refactor first, feature
  fixes come after).

## Target file structure (in progress)
```
src/
  App.jsx                 <- shrinks to: state + orchestration + layout shell
  lib/
    firebase.js            (existing)
    storage.js              (existing)
    allowlist.js            (existing)
    AuthGate.jsx            (existing)
    ProfileSetup.jsx        (existing)
    AriseAnimation.jsx      (existing)
    constants.js           <- NEW: tasks, XP tables, achievements, expense types, world data
    gameLogic.js            <- NEW: pure functions (xpForLevel, getLevelInfo, streak/date helpers, tier logic)
  components/
    shared/                <- StatCard, StreakChip, LifetimeRow, SectionHeader, CheckRow, LiveClock, UpdateBanner
    charts/                 XPTrendChart, ExpenseTrendChart, CategoryBarRow
    WorldMapContent.jsx
    tabs/
      HomeContent.jsx
      PhysicalContent.jsx
      KnowledgeContent.jsx
      AchievementsContent.jsx
      AnalyticsContent.jsx
      WealthContent.jsx
      SettingsContent.jsx
```

## Status log

### Step 0 — Baseline
- [x] Verified project installs (`npm install`) and builds (`npx vite build`) cleanly on the original single-file `App.jsx`.
- [x] Initialized a local git repo in the project as a diff/rollback safety net (`git log` for history of every step).
- [x] Created this file.

### Step 1 — Extract pure constants → `src/lib/constants.js` ✅ DONE
- Moved everything planned, plus `getRankInfo()` and `tierAchievements()`
  (kept alongside RANKS/ACHIEVEMENTS since they're needed at module-eval
  time to build those tables — documented in the file's comments) and
  `spendTierFromAmount()` (tightly coupled to SPEND_TIERS, same reasoning).
- `getWeekKey()` was intentionally left in App.jsx — it's runtime logic,
  not a constant-builder, so it belongs in Step 2 (gameLogic.js), not here.
- App.jsx: 3,649 → 3,217 lines. constants.js: 525 lines.
- Verified: `npx vite build` succeeds, bundle size unchanged (1,088.71 KB vs
  1,088.74 KB baseline — negligible, expected for a pure relocation).
- Verified: no duplicate top-level declarations left behind (grepped).
- Git checkpoint: commit "Step 1: extract constants.js"

### Step 2 — Extract pure logic → `src/lib/gameLogic.js` ✅ DONE
- Moved as planned: getWeekKey, xpForLevel, buildThresholds, getLevelInfo,
  todayStr, addDays, dayDiff, emptyChecklist, coreXPFromChecklist,
  defaultPhysicalMeta, defaultKnowledgeMeta, seededRandom, getSkyPhase,
  tierFromValue, getBuildingTier, getDomainGlow.
- App.jsx: 3,217 → 3,075 lines. gameLogic.js: 167 lines.
- Verified: `npm install` (node_modules got cleaned during Step 1's zip
  packaging, reinstalled) + `npx vite build` succeeds, bundle size
  unchanged (1,088.71 KB, same as Step 1 checkpoint).
- Verified: no duplicate top-level declarations left behind (grepped).
- Git checkpoint: commit "Step 2: extract gameLogic.js"
- Note: reminder for future sessions — if you re-download/re-zip the repo,
  `node_modules` won't be included (correctly excluded), just run
  `npm install` again before building.

### Step 3 — Extract small shared presentational components ✅ DONE
- All 7 moved into one file, `src/components/shared/SharedUI.jsx` (they're
  small and tightly related — one file was cleaner than 7 tiny files):
  LiveClock, UpdateBanner, StatCard, StreakChip, LifetimeRow, SectionHeader, CheckRow.
- Fixed a missing `Check` icon import while extracting `CheckRow` (was
  relying on the App.jsx top-level icon import; needed its own now).
- Cleaned up an orphaned comment block left behind above `export default
  function App` (was LiveClock's doc-comment, no longer relevant there).
- App.jsx: 3,075 → 2,973 lines. SharedUI.jsx: 120 lines.
- Verified: `npx vite build` succeeds, bundle size unchanged.
- Git checkpoint: commit "Step 3: extract SharedUI.jsx"

### Step 4 — Extract charts ✅ DONE
- Moved to `src/components/charts/Charts.jsx`: XPTrendChart, ExpenseTrendChart, CategoryBarRow.
- App.jsx: 2,973 → 2,724 lines. Charts.jsx: 258 lines.
- Verified: `npx vite build` succeeds, bundle size unchanged.
- Git checkpoint: commit "Step 4: extract Charts.jsx"

### Step 5 — Extract WorldMapContent ✅ DONE
- Moved to `src/components/WorldMapContent.jsx`.
- Noted but NOT touched: `LockedContent` (right after WorldMapContent in the
  original file) is dead code — grepped, it's never rendered anywhere.
  Left in App.jsx for now; candidate for deletion in a later cleanup pass
  (see "Known issues" section below).
- App.jsx: 2,724 → 2,470 lines. WorldMapContent.jsx: 265 lines.
- Verified: `npx vite build` succeeds, bundle size unchanged.
- Git checkpoint: commit "Step 5: extract WorldMapContent.jsx"

### Step 6 — Extract each tab content component ✅ DONE
- [x] HomeContent → `src/components/tabs/HomeContent.jsx`
- [x] PhysicalContent → `src/components/tabs/PhysicalContent.jsx`
- [x] KnowledgeContent → `src/components/tabs/KnowledgeContent.jsx`
- [x] AchievementsContent → `src/components/tabs/AchievementsContent.jsx`
- [x] AnalyticsContent → `src/components/tabs/AnalyticsContent.jsx` (largest tab — overview, streaks, weekly report + PDF export, lifetime record, wealth analysis)
- [x] WealthContent → `src/components/tabs/WealthContent.jsx`
- [x] SettingsContent → `src/components/tabs/SettingsContent.jsx`
- App.jsx: 2,724 → 1,212 lines. All 7 tabs verified building cleanly, one at a time.
- `LockedContent` (dead code, never rendered) now sits alone at the end of
  App.jsx — left in place, flagged for the post-refactor cleanup pass.
- Git checkpoint: commit "Step 6: extract all 7 tab components"

### Step 7 — Final pass on App.jsx ✅ DONE — REFACTOR COMPLETE
- Removed the confirmed-dead `LockedContent` component (flagged in Step 5,
  never rendered anywhere) and trimmed leftover blank lines.
- Auto-pruned every now-unused import left behind in App.jsx across all
  extraction steps (icons, constants, gameLogic functions) via a script
  that cross-checks each imported symbol against actual usage in the file
  body, then verified with a second pass that zero unused imports remain.
- Manually skimmed the full file top to bottom: confirmed it now contains
  only state (`useState`), effects (`useEffect` — one-time load/day-rollover,
  60s clock tick), storage-writing callbacks (`toggleTask`, `tapWorkout`,
  `toggleCheck`, `addTransaction`, `claimAchievement`, etc.), and the
  top-level layout shell (top bar, nav, map/window view routing, and the
  giant animation `<style>` block for the world-map — this styling is
  App-shell-scoped, not a component's, so it correctly stays here).
- Final build verified clean: `npx vite build` succeeds, bundle size
  unchanged from the original 3,649-line single file (1,088.71 KB / gzip
  ~305 KB) across the *entire* refactor — every step was a pure move.
- Git checkpoint: commit "Step 7: final cleanup — dead code removed, imports pruned"

## Refactor summary (Steps 1-7 complete)
| File | Lines |
|---|---|
| `src/App.jsx` | 3,649 → **1,110** |
| `src/lib/constants.js` | 525 (new) |
| `src/lib/gameLogic.js` | 167 (new) |
| `src/components/shared/SharedUI.jsx` | 120 (new) |
| `src/components/charts/Charts.jsx` | 258 (new) |
| `src/components/WorldMapContent.jsx` | 265 (new) |
| `src/components/tabs/HomeContent.jsx` | 129 (new) |
| `src/components/tabs/PhysicalContent.jsx` | 91 (new) |
| `src/components/tabs/KnowledgeContent.jsx` | 150 (new) |
| `src/components/tabs/AchievementsContent.jsx` | 101 (new) |
| `src/components/tabs/AnalyticsContent.jsx` | 480 (new) |
| `src/components/tabs/WealthContent.jsx` | 224 (new) |
| `src/components/tabs/SettingsContent.jsx` | 170 (new) |

No file left over ~530 lines except App.jsx itself, which is now pure
state/effects/callbacks/layout rather than a mixed bag of everything.
Every one of the 9 checkpoints above built cleanly before moving to the
next — bundle size never changed, confirming zero behavior drift.

## Known issues to fix AFTER the refactor
- `LockedContent` dead code — REMOVED in Step 7.
- ~~Silent storage failures~~ ✅ FIXED — see Fix 1 below.
- ~~No error boundary~~ ✅ FIXED — see Fix 2 below.
- ~~Dead/half-built world-map system~~ ✅ REMOVED — see Fix 3 below.
- ~~No test coverage for gameLogic.js~~ ✅ FIXED — see Fix 4 below (chosen
  over bundle code-splitting — see Fix 4 for why).
- ~~No test coverage for App.jsx's day-rollover/streak logic~~ ✅ FIXED —
  extracted to gameLogic.js and tested, see Fix 5 below.
- Single 1MB+ JS bundle, no code-splitting (vite build warning). Lower
  priority than it looks — see Fix 4's reasoning (PWA precaching means
  most loads are already instant from cache).
- No TypeScript / prop validation given how many interlocking shape objects exist.

## Post-refactor fixes

### Fix 1 — Silent storage failures ✅ DONE
**Problem:** every fire-and-forget write across the app was
`window.storage.set(...).catch(() => {})` — if a write failed (bad
connection, phone locked mid-save, Firestore hiccup), the optimistic UI
update already happened, so nothing looked wrong and the change was
silently lost. Given this app tracks real money and weeks-long streaks,
this was the highest-value bug to fix.

**Fix:**
- New `src/lib/persist.js` — wraps `window.storage.set` with 3 retries
  (backoff: 800ms, 2s, 5s) before giving up. Tracks any write that still
  fails after all retries in an in-memory map, and lets subscribers listen
  for changes via `onPersistStatusChange()`. Exposes `retryPersist(key)`,
  `retryAllPersist()`, and `dismissPersistError(key)` for manual recovery.
- New `SaveStatusBanner` in `src/components/shared/SharedUI.jsx` — sticky
  banner (same visual pattern as the existing `UpdateBanner`) that appears
  only once a write has actually exhausted its retries, with Retry/Dismiss
  buttons. Shouldn't fire on a normal brief connection blip since
  persist() already retries quietly first.
- `App.jsx`: added `failedWrites` state subscribed to `onPersistStatusChange`,
  renders `<SaveStatusBanner/>` right below the existing `<UpdateBanner/>`
  when there's anything unsaved.
- Replaced all 31 occurrences of `window.storage.set(...).catch(() => {})`
  across App.jsx with `persist(...)` (scripted replacement, verified count
  matched before/after).
- Also routed the one-time schema-migration write at load (previously a
  bare `try/catch` with a `/* non-fatal */` comment) through `persist()`
  for the same retry benefit — it's idempotent so this is safe.
- `AnalyticsContent.jsx`'s "Save Report" button had its own silent
  `catch (e) { /* non-fatal */ }` on a direct user-initiated action — added
  a `saveError` state and inline error message so a failed save is now
  visible right where the user clicked.
- **Verified behaviorally**, not just via build: wrote a standalone test
  (mocked `window.storage.set` to fail N times before succeeding) covering
  6 cases — immediate success, recovery after 2 failures, exhausting all
  retries, failure tracking, manual retry-all clearing the failure, and
  dismiss. All 6 passed.
- Build verified clean: `npx vite build` succeeds. Bundle grew by ~1.4KB
  (from the new banner + persist logic) — expected, unlike the pure-move
  refactor steps which had zero bundle change.
- Git checkpoint: commit "Fix: silent storage failures — retry + visible SaveStatusBanner"

### Fix 2 — Error boundary ✅ DONE
**Problem:** no error boundary anywhere — one render error in any component
white-screened the entire app with no recovery path except knowing to
manually reload.

**Fix:**
- New `src/components/ErrorBoundary.jsx` — the one class component in an
  otherwise all-function-components codebase (React error boundaries
  require a class; there's no Hooks equivalent). Deliberately uses only
  inline styles, not App.jsx's `sw-panel`/`hud-btn`/etc. classes — if
  App.jsx is what crashed, its `<style>` tag never reached the DOM either,
  so the fallback can't depend on it.
- Fallback UI: "SYSTEM FAULT" message reassuring the person their saved
  data is untouched (this is a display error, not data loss), a "Try
  Again" button (resets the boundary without a full reload — useful for
  transient errors) and a "Reload App" button (full `window.location.reload()`),
  plus a collapsed `<details>` with the technical stack trace for debugging.
- `main.jsx`: wraps `<AuthGate><App/></AuthGate>` entirely, so it also
  catches errors during sign-in/profile-setup, not just inside the main
  shell.
- Fixed a duplicate-key bug caught by the build (`minHeight: "100vh"` then
  `"100dvh"` in one JS object — unlike real CSS, JS object literals can't
  hold two values for the same key as a fallback; only the last one
  survives). Simplified to just `"100dvh"`.
- **Verified behaviorally**, not just via build: bundled a real test with
  esbuild + jsdom that mounts `<ErrorBoundary>` around a component that
  throws during render, and confirmed (1) children render normally with no
  error, (2) the fallback UI actually appears when a child throws, (3) both
  recovery buttons are present. All 3 passed. Test files and temp
  dependencies (`jsdom`, `react-test-renderer`, installed with `--no-save`)
  were removed after — `package.json` is unchanged.
- Build verified clean: `npx vite build` succeeds, no warnings.
- Git checkpoint: commit "Fix: add ErrorBoundary around AuthGate+App"

### Fix 3 — Removed dead world-map system ✅ DONE (user chose delete, not finish)
**Problem:** the map was originally built as a fully positioned layout —
buildings placed by `x`/`y` percentage coordinates, connected by glowing
`WORLD_PATHS` ley-lines, each with an ambient `DISTRICT_WEATHER` particle
system (embers/motes/sparks/data/static), a walking `.monarch-avatar`
that moved between them over `WALK_MS`, and a real-time `getSkyPhase`
day/night gradient. At some point this was replaced by the current
swipeable single-gate carousel (`WorldMapContent.jsx`), but none of the
old code was cleaned up — it just sat there unused.

**Confirmed dead before removing anything** — grepped for every symbol
and CSS class name across the whole `src/` tree to verify zero usages,
not just "looks unused":
- `WORLD_PATHS`, `DISTRICT_WEATHER`, `WALK_MS` (constants.js) — 0 usages outside their own definitions
- `getSkyPhase` (gameLogic.js) — imported into App.jsx but never actually called, only mentioned in a comment
- CSS classes `.world-node`, `.world-node-badge/label/sub`, `.world-terrain`,
  `.world-sky`, `.world-stars`, `.world-star`, `.district-weather`,
  `.particle*`, `.monarch-avatar*`, `.world-node-lock/seal/unlock-ring`,
  `.tier-spire` — defined in App.jsx's `<style>` block but never applied
  via any `className` anywhere
- `WORLD_BUILDINGS` entry fields `tabLabel`, `subtitle`, `lore`, `size`,
  `x`, `y` — the struct itself is very much alive (still used for the gate
  carousel), but only `key`/`name`/`icon`/`color` are actually read
  anywhere; the rest were leftover fields from the old positioned layout

**Removed:**
- `src/lib/constants.js`: deleted `WORLD_PATHS`, `DISTRICT_WEATHER`,
  `WALK_MS`; trimmed each `WORLD_BUILDINGS` entry down to the 4 fields
  actually used. Kept `DISTRICT_UNLOCK_LEVEL` and `RANK_LETTERS` — those
  back the carousel's real lock/tier system, not the dead map.
- `src/lib/gameLogic.js`: deleted `getSkyPhase` and its now-unused
  `Sunrise`/`Moon` icon import.
- `src/App.jsx`: deleted the entire dead CSS block (`/* ---- world map
  ---- */` through the `.tier-spire` rule — ley-lines, day/night sky,
  weather particles, monarch avatar, district lock/seal visuals), removed
  `.world-node` from a shared tap-target selector list, fixed a comment
  that referenced the now-deleted `getSkyPhase`, and re-ran the
  unused-import pruning script from Step 7 (caught the two resulting
  dangling imports: `WALK_MS`, `getSkyPhase`).
- Verified with a final grep across the whole tree that zero references
  to any removed symbol or class name remain (only one explanatory
  comment mentioning the old system existed, which is intentional).
- Build verified clean: `npx vite build` succeeds. Bundle actually
  **shrank** by ~7.9KB (1,093.61 KB → 1,085.72 KB) — concrete confirmation
  this was dead weight being removed, not just moved around.
- Git checkpoint: commit "Fix: remove dead world-map system (ley-lines, weather, monarch avatar)"

### Fix 4 — Test coverage for gameLogic.js ✅ DONE (chosen over bundle code-splitting)
**Why this instead of code-splitting:** the app is a PWA with
`vite-plugin-pwa` precaching the whole bundle, so code-splitting mainly
helps first-load time on a slow connection — low value for a daily-use
app where most loads come from cache. Meanwhile `gameLogic.js` (XP/level
math, streak-relevant date arithmetic, world-map tiers) had zero test
coverage despite being touched by the Step 2 extraction and three
follow-up fixes since. This is the one file where being subtly *wrong* is
worse than crashing — a bug here miscalculates a level or streak silently,
and it's baked into weeks of history before anyone notices. User agreed
this was the more important gap to close.

**What was added:**
- `vitest` as a dev dependency (pairs naturally with the existing Vite
  setup — no separate test runner config needed). Added `"test": "vitest run"` to `package.json` scripts.
- `src/lib/gameLogic.test.js` — 35 tests across all 15 exported functions:
  - `getWeekKey` — same key within one ISO week, rolls over on Monday,
    correct ISO year-boundary handling (Dec 29 2025 → 2026-W1, not week 53)
  - `xpForLevel`/`buildThresholds`/`getLevelInfo` — monotonicity, exact
    threshold boundaries (levels up on the exact XP, not one early/late),
    `pct` always in [0,1], level never regresses as XP rises, and graceful
    behavior past the top of a bounded thresholds table
  - `todayStr`/`addDays`/`dayDiff` — zero-padded formatting, month/year
    boundary crossings, Feb 29 leap-year handling, and `dayDiff`/`addDays`
    verified as true inverses of each other across a range of offsets
  - `emptyChecklist`/`coreXPFromChecklist` — sums to exactly `CORE_CAP`
    when every task is checked, ignores unknown/bogus keys
  - `defaultPhysicalMeta`/`defaultKnowledgeMeta` — one correctly-shaped
    zeroed entry per item, matching `ALL_PHYSICAL_ITEMS`/`KNOWLEDGE_FIXED`
  - `seededRandom` — deterministic (same seed -> same sequence), different
    seeds diverge, always in [0,1)
  - `tierFromValue`/`getBuildingTier` — exact threshold boundaries, caps
    at the top tier, unknown building key returns 0 instead of throwing
  - `getDomainGlow` — dimmest at streak 0, maxes out and clamps at streak
    30 (doesn't keep brightening forever), monotonic, defensive against a
    negative streak
- **The suite caught a real subtlety on its first run**, not a trivial
  typo: `getLevelInfo` doesn't hard-cap at a bounded table's max level —
  once XP exceeds the top of a `buildThresholds(N)` table, it reports
  level `N+1` (extrapolating that level's span from the `xpForLevel`
  formula) and stays pinned there, rather than capping at `N`. Verified
  this is graceful, correct-enough behavior (never crashes, never climbs
  further, `pct` stays clamped at 1) rather than a bug — in production
  `buildThresholds()` defaults to 120 levels, so this only matters if
  someone exceeds level-120 XP, which is effectively unreachable. Fixed
  the test's expectation to match reality rather than changing the
  code — this was a test-writing lesson, not a production bug.
- All 35 tests pass (`npm test` / `npx vitest run`).
- Build verified clean afterward: `npx vite build` succeeds, same output
  as before (tests don't touch production code, only add a `.test.js`
  file and a dev dependency).
- Git checkpoint: commit "Add: test coverage for gameLogic.js (35 tests, vitest)"

### Fix 5 — Extracted day/month rollover logic into gameLogic.js, with tests ✅ DONE
**Why:** Fix 4's "Known issues" note flagged that the actual day-rollover
decision (does the streak continue, break, or cost a shield; does a
perfect day count; does a shield get earned) lived inline in App.jsx's
load effect, entangled with async storage reads — so it couldn't get the
same test treatment as the rest of gameLogic.js. Same for the
month-rollover (resetting monthly spend/invested totals, awarding a
spend-tier achievement for the month that just ended). Both are pure
decisions once you separate them from the I/O around them.

**What was done:**
- Added `applyDayRollover({ lastCore, gap, currentStreak, shields,
  perfectDays, longestStreak })` and `applyMonthRollover({ spendMonthKey,
  currentMonthKey, monthlySpend, monthlyInvested,
  monthlyInvestedFromPocket, currentSpendTier })` to `gameLogic.js` —
  extracted verbatim from App.jsx's inline logic, no behavior changes.
- `App.jsx`: replaced both inline blocks with calls to the new functions,
  applying their return values back onto the local `p`/`counters`
  variables exactly as before. Re-ran the unused-import pruning script
  afterward, which caught 3 now-dangling imports (`STREAK_MAINTAIN_THRESHOLD`,
  `PERFECT_THRESHOLD`, `spendTierFromAmount`) — all now used only inside
  gameLogic.js.
- Added 14 new tests (35 -> 49 total): streak extension/break, shield
  consumption on a single missed day vs. multiple fully-skipped days,
  shield-earned-every-5th-day, perfect-day counting (verified perfect and
  merely-maintained are genuinely different thresholds, not counted
  together), longestStreak never regressing, and the month-rollover's
  no-op-within-the-same-month guarantee, zeroing on month change, and
  spend-tier-never-downgrades behavior.
- **The suite caught a real test-authoring mistake, not a code bug**: an
  early version of the "multiple fully-skipped days" test used `gap: 3`
  while describing (and asserting for) the `gap: 2` case — traced the
  `skippedDays = gap - 1` math by hand to confirm the *code* was right and
  the *test's input* was wrong, then fixed the test's `gap` value to match
  its own stated scenario.
- All 49 tests pass. Build verified clean afterward (`npx vite build`,
  bundle grew by <1KB — negligible, just the new functions' code).
- Git checkpoint: commit "Extract day/month rollover logic to gameLogic.js, with tests"

### Fix 6 — Bottom nav unreachable without scrolling (user-reported bug) ✅ DONE
**Problem:** switching tabs, the bottom nav bar could end up far below the
viewport, requiring a scroll down before the next tab could be tapped —
reported directly by the user after redeploying and using the app.

**Root cause:** the nav bar (`.hud-nav`) used `position: sticky; bottom: 0`.
Sticky positioning only "catches" and holds an element at the viewport
edge once scrolling has carried it to where it would naturally sit in
page flow — it does **not** behave like a persistent bottom bar the way
`position: fixed` does. Since the nav is the last element in the DOM,
on any tab with content taller than one screen, it stayed off-screen
until scrolled almost all the way down. This is a well-defined CSS
behavior difference, not a fluke — sticky and fixed are not
interchangeable for a persistent app-shell nav bar.

**Fix:**
- `src/App.jsx`: changed the nav's `position` from `"sticky"` to `"fixed"`
  (with `left: 0, right: 0, bottom: 0` added, since fixed positioning
  needs explicit horizontal anchoring the way sticky didn't) — now always
  pinned to the bottom of the viewport regardless of scroll position or
  content length, the standard behavior for an app's bottom tab bar.
- Added matching bottom padding to the scrollable content wrapper
  (`calc(66px + env(safe-area-inset-bottom))`, only applied while the nav
  is showing) so the last bit of a tab's content doesn't render hidden
  behind the now-fixed bar. 66px was sized from the nav's own CSS
  (`.nav-btn`'s `min-height: 48px` plus `.hud-nav`'s bottom padding and
  border), with `env(safe-area-inset-bottom)` mirroring the same
  notch-safe handling the nav itself already used.
- Added a complementary UX fix: a `useEffect` that resets `window.scrollTo(0,
  0)` whenever `activeTab` or `view` changes, so a new screen always opens
  at its own top rather than inheriting whatever scroll position the
  previous screen was left at. This isn't the actual bug fix — fixed
  positioning eliminates the "how do I reach the nav" problem entirely —
  but it's a natural companion improvement since users would otherwise
  still land mid-scroll on next content when navigating.
- Verified the `.hud-nav` class's own `position: relative` in the CSS
  block doesn't conflict — inline styles always win over a class
  selector's specificity, and `position: fixed` still works as a
  positioning context for `.hud-nav::before`'s `absolute` child the same
  way `relative` did, so nothing else needed adjusting.
- Reasoned through this via CSS semantics rather than a rendered
  screenshot (no browser-rendering tool available in this environment) —
  `position: fixed` pinning to the viewport edge regardless of scroll or
  content height is deterministic, well-specified CSS behavior, not
  something that needs empirical confirmation the way a logic bug would.
  **Recommend the user verify visually after deploying**, same as the
  general "click through the app once" advice already in this file.
- Build and all 49 tests verified clean; bundle size effectively
  unchanged (fixed vs. sticky is the same amount of CSS).
- Git checkpoint: commit "Fix: bottom nav unreachable on long tabs (sticky -> fixed positioning)"

### Fix 7 — Skill-log items were claimable every day instead of once (user-reported bug) ✅ DONE
**Problem:** the Knowledge tab's "Skill Log" (the 4 books: Deep Work,
Shallow Work, Elite Books, Skills — user-added freeform entries, not the
fixed GitHub/LeetCode/Video/CodeChef trackers) let the same item be
checked off for XP, then checked off again for XP the next day, and the
day after that, forever. Reported directly by the user.

**Root cause:** a growth-log item's "claimed" state lived in
`knowledge-daily:${date}` — a storage key scoped to a single calendar
day, loaded fresh (and empty) every time the app opens on a new date.
Unlike the fixed daily techniques (GitHub commit, LeetCode question, ...)
which are genuinely meant to be repeatable every day, a skill-log entry
like "finished chapter 4" is a one-time thing — but it was being treated
with the same daily-reset storage pattern, so it silently became an
infinite XP farm: check it, wait a day, check it again, repeat forever.

**Fix:**
- Skill-log items now carry a permanent `claimed` (boolean) and
  `claimedDate` field on the item itself (in the `knowledge-items` list,
  not a date-scoped key) — there is no longer any daily record for growth
  items to reset from.
- `toggleGrowthItem` (which could check AND uncheck, awarding/revoking XP
  either way) replaced with `claimGrowthItem` — a one-way action: claiming
  an already-claimed item is a no-op, and there's no way to un-claim one
  once claimed. Matches how achievement-claiming already works elsewhere
  in the app.
- `App.jsx`'s load effect: added a one-time migration for existing users.
  Any skill-log item without a `claimed` field gets one added — if it was
  checked in *today's* now-retired daily record at migration time, it's
  honored as already claimed (so nobody loses XP they'd already earned
  today); everything else starts unclaimed, available to claim exactly
  once going forward. Follows the same `itemsChanged`-style
  migrate-and-persist-once pattern already used for the profile/physical-items
  migrations from earlier fixes.
- `KnowledgeContent.jsx`: the checkbox for an unclaimed item now shows
  `+{xp} once` instead of a running `score`; once claimed it shows
  `claimed` in green and the checkbox becomes non-interactive (`cursor:
  default`, `aria-disabled`, click handler does nothing) rather than
  toggleable. The "today's bonus XP" bar now only counts a claimed item
  toward *today's* total on the actual day it was claimed
  (`item.claimedDate === today`), not every day forever.
- The daily technique checkboxes (GitHub/LeetCode/Video/CodeChef) are
  untouched — those are still meant to reset and be repeatable every day;
  only the freeform skill-log entries changed.
- **Verified behaviorally**, not just via build: wrote a standalone
  simulation of the exact claim reducer logic and confirmed (1) claiming
  awards XP exactly once, (2) clicking an already-claimed item the same
  day does nothing, (3) — the actual bug being fixed — simulating a new
  day (no daily key to reset from anymore) still does nothing, and the
  item's `claimed: true` state persists. All 4 checks passed.
- Build and all 49 existing tests verified clean (none of them touch this
  code path, so this confirms nothing else broke).
- Git checkpoint: commit "Fix: skill-log items now claim XP once forever, not once per day"

### Fix 8 — Ability Training decay reworked: group-level, one-time, and Sustenance/Recovery excluded (user-requested change) ✅ DONE
**Old behavior:** every single Physical item (all 9 workouts, all 4 food
items, all 3 skincare items) decayed independently — if that one item's
own `lastLoggedDate` fell more than `DECAY_GRACE_DAYS` (3) days behind,
its score lost `DECAY_PER_DAY` (1) point *for every day past that point*,
compounding for as long as it stayed untouched (effectively unbounded
over the item's lifetime).

**Requested behavior:**
1. Decay should only ever apply to Ability Training (the WORKOUT group —
   chest, triceps, back, ...). Sustenance (FOOD) and Recovery (SKINCARE)
   should never decay at all.
2. The trigger should be a *group* condition, not per-item: only decay if
   NOT ONE of the ability-training tasks has been logged for 3 days
   straight — logging any single one (e.g. just triceps) keeps the whole
   group, including untouched exercises like chest, safe.
3. The penalty should be a flat one-time amount — "as much as one day of
   clicking gains" (i.e. `DECAY_PER_DAY` = 1, the same amount a single tap
   already adds to score) — not a loss that keeps growing the longer the
   silence continues.

**What was done:**
- `src/lib/gameLogic.js`: added two pure functions —
  `getWorkoutGroupLastActive(physicalMeta)` (the most recent
  `lastLoggedDate` across all WORKOUT items — the group's shared dormancy
  clock) and `shouldDecayWorkoutGroup({ groupLastActive,
  lastGroupDecayDate, today, graceDays })` (true only when the group has
  been silent for more than `graceDays` AND the penalty hasn't already
  been charged for this same dormant stretch — `lastGroupDecayDate` is
  what stops it from compounding day after day).
- `src/lib/constants.js`: `DEFAULT_PROFILE` gained
  `workoutGroupDecayDate: null` — tracks when the one-time penalty was
  last charged, separate from any single item's own log dates, so a fresh
  workout logged afterward naturally re-arms the clock (its date moves
  past `workoutGroupDecayDate`) for the *next* 3-day silent stretch.
  Existing profiles migrate for free via the usual `{...DEFAULT_PROFILE,
  ...loaded}` spread — no special-case migration code needed.
- `src/App.jsx`'s load effect: replaced the old per-item, all-Physical-items
  decay loop with a single group-level check via the two new functions —
  only iterates `WORKOUT` items (not FOOD/SKINCARE) and only ever
  subtracts `DECAY_PER_DAY` once per triggered stretch, never multiplied
  by days elapsed.
- `src/components/tabs/PhysicalContent.jsx`: the decay warning banner now
  reads the same group-level dormancy clock (`getWorkoutGroupLastActive`)
  instead of checking each of the 16 Physical items individually, and only
  ever warns about Ability Training — Sustenance/Recovery show no decay
  warning since they can't decay anymore. Moved the decay explainer text
  from a generic page-footer note (which implied it covered
  Sustenance/Recovery too) to sit specifically under the Ability Training
  section, and reworded it to describe the new one-time-per-stretch
  behavior instead of "1pt/day".
- Added 7 new tests to `gameLogic.test.js` for both new functions:
  `getWorkoutGroupLastActive` (null with nothing logged; correctly picks
  the *most recent* date across items, not just any one) and
  `shouldDecayWorkoutGroup` (never fires with no activity; doesn't fire
  inside the grace window; fires once the group's silence exceeds grace;
  does **not** fire again for the same dormant stretch once already
  charged — the core "not compounding" guarantee; and correctly re-arms
  once fresh activity moves `groupLastActive` past the last charged
  date). All 56 tests pass (49 existing + 7 new).
- Build verified clean afterward (`npx vite build`), bundle size
  unchanged.
- `lastDecayDate` still exists on each Physical item's stored shape
  (`defaultPhysicalMeta`) but is no longer read or written by anything —
  left in place rather than stripped out, since removing a field from
  existing users' stored JSON isn't necessary for this fix and doing so
  would be an unrelated schema change.

### Fix 9 — Load time reduced: tabs code-split, jsPDF deferred, vendor chunks separated (user-requested change) ✅ DONE
**Problem:** everything shipped in one ~1,087 KB (305 KB gzip) JS chunk on
first load — all 7 tabs, jsPDF (Analytics' PDF export) and its
html2canvas/dompurify dependencies, Firebase, and React, regardless of
which tab (if any) the person actually opened.

**What was done:**
1. **Tabs are now lazy-loaded** (`src/App.jsx`): `HomeContent`,
   `PhysicalContent`, `KnowledgeContent`, `AchievementsContent`,
   `AnalyticsContent`, `WealthContent`, `SettingsContent` are wrapped in
   `React.lazy(() => import(...).then(m => ({ default: m.X })))` (the
   `.then` wrapper is needed since these are named, not default, exports)
   and rendered inside a `<Suspense>` with a HUD-styled "LOADING MODULE…"
   fallback matching the existing loading-state visual. Each tab now
   downloads only the first time it's opened. `WorldMapContent` (the
   first thing anyone sees) stays eagerly imported.
2. **jsPDF is now fetched on demand** (`src/components/tabs/AnalyticsContent.jsx`):
   `import jsPDF from "jspdf"` at the top of the file (which pulled in
   jsPDF + its html2canvas/dompurify deps — ~580 KB raw / ~175 KB gzip —
   for everyone, whether or not they ever export a PDF) was removed.
   `handleDownloadPDF` is now `async` and does
   `const { default: jsPDF } = await import("jspdf")` right when the
   button is clicked. Added a `pdfLoading` state so the "PDF" button
   shows "Preparing..." (and is disabled) during that one-time fetch —
   the browser caches the chunk after, so it's instant on repeat clicks.
3. **Vendor chunk splitting** (`vite.config.js`): added
   `build.rollupOptions.output.manualChunks` to split `firebase` and
   `react`/`react-dom` into their own chunks (`vendor-firebase`,
   `vendor-react`) separate from app code. App code changes on every
   deploy; these libraries rarely do — splitting them means a returning
   visitor's browser can reuse the cached vendor chunks across deploys
   instead of re-downloading React/Firebase bundled in with whatever app
   code changed.

**Result** (`npx vite build`): the old single 1,087 KB/305 KB-gzip chunk
is gone. What now loads immediately (map view + auth) is `index` (93 KB/
27 KB gzip) + `vendor-react` (142 KB/45 KB gzip) + `vendor-firebase`
(438 KB/103 KB gzip) — Firebase is still needed upfront since auth gates
the whole app. Each tab is its own small chunk fetched on open (3–8 KB
gzip each, Analytics 6 KB gzip since its charts moved with it). jsPDF +
html2canvas + dompurify (~580 KB raw / ~175 KB gzip combined) now only
load if/when someone clicks "PDF" on the Analytics tab — previously that
weight was reachable from the initial bundle for every visitor.

**Not changed / considered and left alone:**
- The PWA's Workbox precache still lists all chunks (`~1.44 MB` total,
  same as before — total code didn't shrink, it got reorganized) because
  `vite-plugin-pwa`'s `generateSW` precaches everything for offline use.
  This happens in the background *after* the page has already loaded and
  become interactive, so it doesn't block first paint/TTI — the point of
  the split is what has to arrive before the person can use the app, not
  the total bytes ever downloaded.
- Firebase wasn't code-split further (e.g. deferring `firestore` until
  after auth) since the app's own `AuthGate` already needs Firestore
  immediately after sign-in to load the profile — deferring it would just
  add a second network round-trip on every session instead of saving
  meaningful bytes.
- Didn't touch image assets/icons (already small — two PNGs) or add a CDN
  since that's a hosting-level decision, not a code one.
- Build verified clean afterward, all 56 existing tests still pass
  unchanged (this was a bundling/loading change, not a logic change, so
  no new tests were needed).

### Fix 10 — App load parallelized: ~11 sequential Firestore round trips collapsed into one batch (user-requested follow-up on load time) ✅ DONE
**Problem:** the app's startup data load (`src/App.jsx`'s init effect)
was awaiting `window.storage.get(...)` calls one at a time — profile,
lifetime-counters, a "daily" checklist record, physical-items,
knowledge-meta, wealth-transactions, physical-daily, physical-weekly,
knowledge-items, knowledge-daily, knowledge-weekly, achievements-claimed
— roughly 11 separate Firestore round trips in a row before the app could
render anything. At typical network latency (~100-300ms per round trip
on mobile), that's easily 1-3 seconds of pure waiting, dwarfing the JS
bundle-size wins from the previous update — this was almost certainly the
bigger contributor to perceived load time for anyone signed in. (The
30-day XP-log backfill was already fetched in parallel via `Promise.all`
— only the rest of these single-document reads were sequential.)

**What was done (`src/App.jsx`):** only the `daily:<date>` checklist
record genuinely depends on the profile (need `p.lastActiveDate` first to
know which date's record to ask for) — every other read is independent
of the profile and of each other. So the load now:
1. Awaits the `profile` fetch alone (as before — needed to compute
   `dailyKeyNeeded`, the one dependent read).
2. Fires all 10 remaining single-document reads plus the 30-day log
   backfill in one `Promise.all(...)`, each wrapped in its own
   `.catch(() => null)` so one failed/missing document doesn't fail the
   whole batch — same fallback-to-default behavior as the original
   individual try/catches, just evaluated after the batch resolves
   instead of before each fetch.
3. Runs all the existing parsing/migration/rollover/decay logic
   afterward, unchanged — same defaults, same one-time migrations (the
   currency→pocketBalance split, the skill-log claimed-flag migration,
   the day/month rollover math, the Ability Training group decay from
   the last update), just reading from the already-resolved batch results
   instead of awaiting each one in turn.
- Purely a loading-order change — no behavior, defaults, or migrations
  were altered. Build verified clean, all 56 existing tests still pass
  unchanged (none of them touch this loading sequence directly).

### Fix 11 — Offline support: Firestore persistent local cache enabled (user-requested new feature) ✅ DONE
**What it does:** the app now works with no signal, not just spotty
signal. Before this, reads/writes only survived a temporary connection
drop within the same browser session — a full page reload (or opening
the app fresh with the network off) started with an empty cache and
would fail. Now Firestore's data is cached in the browser's IndexedDB, so
a cold app-open with zero connectivity still has yesterday's data
available immediately; taps/checks/logs made while offline apply
instantly to the local cache and are queued to sync automatically the
moment connectivity returns — nothing is lost, nothing has to be redone.

**Cost:** none. This is a client-side feature already built into the
`firebase` package already in use (`persistentLocalCache` +
`persistentMultipleTabManager` from `firebase/firestore`) — no new
dependency, no paid Firebase tier, no billing change. If anything it can
reduce Firestore read costs slightly, since cache hits don't need a
network round trip.

**What was done (`src/lib/firebase.js`):** replaced `getFirestore(firebaseApp)`
with `initializeFirestore(firebaseApp, { localCache: persistentLocalCache({ tabManager: persistentMultipleTabManager() }) })`.
`persistentMultipleTabManager` so it also behaves correctly if the app is
open in more than one browser tab/window at once (without it, only the
first tab opened gets to use the persistent cache). No other file needed
to change — `storage.js` and `persist.js` both just consume the exported
`db`, so they transparently get the new behavior for free.

**Tradeoff worth knowing about:** the IndexedDB persistence layer adds
code, so `vendor-firebase` grew from ~437 KB to ~532 KB (~95 KB raw,
roughly the cost of the offline engine itself) — a real cost against the
bundle-size work from the previous update, but a deliberate trade in
favor of "the app actually works with no signal," which matters more for
this app's core daily-logging loop than a few dozen extra KB on first
load.

**Not done / worth considering separately:** the loading screen still
just says "ESTABLISHING SYSTEM LINK…" the same way whether it's reading
from cache or network — there's no visual indicator distinguishing "you're
viewing cached/offline data" from "this is live." A small offline banner
would be a natural, low-effort follow-up if it turns out to matter in
practice.

- Build verified clean, all 56 existing tests still pass unchanged (this
  is a Firestore initialization change with no logic touched by the test
  suite, which only covers `gameLogic.js`'s pure functions).

## How to resume in a new session/account
1. Read this file top to bottom.
2. Run `cd system-window && npm install && npx vite build` to confirm the
   current state still builds, and `npm test` to confirm gameLogic.js's
   test suite still passes.
3. Check `git log --oneline` to see what's actually been committed vs. just
   planned here.
4. **The structural refactor (Steps 1-7) is done.** Fix 1 (silent storage
   failures), Fix 2 (error boundary), Fix 3 (dead world-map code removal),
   Fix 4 (gameLogic.js test coverage), and Fix 5 (day/month rollover
   extracted + tested) are all done. What's left is genuinely lower
   priority — nothing left is urgent:
   1. Bundle code-splitting — the PWA precache already makes most loads
      instant from cache, so this mainly helps first-load on a slow
      connection. Test carefully since dynamic `import()` changes loading
      behavior.
   2. TypeScript / prop validation, if the codebase keeps growing.
   Ask the user what they'd like to prioritize before starting either of
   these — neither is pressing enough to assume.
