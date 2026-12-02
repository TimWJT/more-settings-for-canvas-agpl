# Audit Report: More Settings for Canvas (`more-settings-for-canvas-agpl`)

- **Extension Name / ID:** More Settings for Canvas (`more-settings-for-canvas@timwjt`)
- **Manifest Version / Extension Version:** MV3 / `1.0.1`
- **Audit Date:** 2026-11-27
- **Target Path:** `c:\Users\Tim\Documents\Coding\Browser Extensions\more-settings-for-canvas-agpl`
- **Repository Remote & Revision:** `https://github.com/TimWJT/more-settings-for-canvas-agpl.git` (`main`, HEAD `b9d3e48823ec902ba5f212c4fae0ffa7a2180fd1` — unchanged since the `2026-11-16` audit)
- **Scope Read (all files read in full unless noted):**
  - Root & Metadata: `manifest.json` (79 lines), `icon.svg` (10 lines), `LICENSE` (AGPL-3.0, 661 lines — verified header & structure), `README.md` (50 lines), `STORE-LISTING.md` (50 lines), `.gitignore` (4 lines), `.git/HEAD`, `.git/config`, `.git/refs/heads/main`, `AUDIT-REPORT-2026-11-16.md` (371 lines).
  - HTML: `html/popup.html` (145 lines), `html/downloader.html` (34 lines).
  - CSS: `css/content.css` (97 lines), `css/popup.css` (103 lines), `css/downloader.css` (83 lines).
  - JS: `js/background.js` (116 lines), `js/content.js` (1,121 lines), `js/downloader.js` (266 lines), `js/popup.js` (124 lines), `js/reminders.js` (160 lines).
  - Cross-Repo Context: `c:\Users\Tim\Documents\Coding\Browser Extensions\DESIGN.md` (101 lines), `c:\Users\Tim\Documents\Coding\Browser Extensions\more-settings-for-canvas\manifest.json` (`1.1.1`), `c:\Users\Tim\Documents\Coding\Browser Extensions\more-settings-for-canvas\README.md`.
- **Static Checks Run & Outcomes (read-only via PowerShell):**
  - `manifest.json` JSON parse (`ConvertFrom-Json`): **PASS** (`name=More Settings for Canvas`, `version=1.0.1`, `manifest_version=3`, `id=more-settings-for-canvas@timwjt`).
  - `node --check` (`C:\Users\Tim\AppData\Local\hermes\node\node.exe`) across all 5 JS files (`background.js`, `content.js`, `downloader.js`, `popup.js`, `reminders.js`): **PASS** (exit code `0` for all 5 files).
  - Artifact SHA-256 comparison (`web-ext-artifacts/more_settings_for_canvas-1.0.1.zip` vs working tree): **PASS** — all 13 packaged files match the working tree byte-for-byte (`diffs=0`, `missing=0`).
  - Artifact SHA-256 comparison (`web-ext-artifacts/more_settings_for_canvas-1.0.0.zip` vs working tree): **STALE (legacy archive)** — 9 diffs, 1 missing (`css/reminders.css`), 4 matches.
  - HTML duplicate-ID scan: **PASS** — `html/popup.html` (29 IDs, 0 duplicates), `html/downloader.html` (13 IDs, 0 duplicates).
  - CSS/JS defect scan on `js/content.js:589` (30,300 chars): confirmed `},.muted-notice{` syntax error, `,ic-tokeninput-input,` missing leading dot, 3 `--bcbuttons` occurrences (all with `var(--bcbackground-2)` fallback), and leftover removed-feature selectors (`hypodivcalc`, `bettercanvas-gpa`, `bettercanvas-card-grade`, `bettercanvas-course-credit`).
  - Runtime note: No live browser / Canvas DOM / AMO lint run was executed.

---

## Executive Summary & Overall Verdict

**Overall Verdict: Conditionally Acceptable (Legacy/Archived AGPL Fork) — Sound Core Security Model in `1.0.1`, but 0 Issues Fixed Since `2026-11-16`; Multiple Runtime Bugs, Lifecycle Races, and an AGPL/Store-Listing Mismatch Remain Open.**

The repository has had **no commits since the `2026-11-16` audit** (HEAD remains `b9d3e48823ec902ba5f212c4fae0ffa7a2180fd1`, version `1.0.1`). Every `1.0.1` security hardening win holds up on re-verification:
- Due-soon reminders on `https://*/*` render inside a **`closed` shadow root** (`js/reminders.js:79`), preventing arbitrary web pages from reading assignment titles/links or tampering with DOM elements.
- Course file scanning executes in `world: "ISOLATED"` (`js/downloader.js:44`), and `js/background.js:53-76` validates `sender.url`, `https:` protocol, Canvas host match, and relative path segments before invoking `chrome.downloads.download`.
- All `innerHTML` calls in `js/content.js` and `js/reminders.js` insert only fixed static strings/SVGs; dynamic Canvas data is written via `textContent`.
- All 5 JavaScript files pass `node --check`, and `more_settings_for_canvas-1.0.1.zip` is 100% SHA-256 synchronized with the working tree.

However, **all 14 prior findings remain open**, and this deep-dive identified additional concrete issues (expanding/refining the list to **6 Medium, 7 Low, 3 Info**):
1. **Uncaught `TypeError` crashes in `js/content.js` (`[M1]`, `[L2]`):** Submitting a custom to-do without choosing a course, hovering a quiz/discussion or an assignment with `description: null`, clicking an SVG while the actions menu is open, or running with uninitialized `options.dark_preset` / `options.assignment_states` all throw uncaught exceptions.
2. **Permission/storage desync & race condition (`[M2]`):** Saving a custom `canvas_host` persists to `storage.sync` even if the user denies Firefox's host-permission prompt, clearing it never revokes optional host permissions, and `syncCanvasScripts()` lacks concurrency serialization.
3. **Reminders logic & multi-tab polling storm (`[M3]`):** Reminders silently stop updating when both Card Assignments and Better Todo are off, yet still sync assignment titles when Reminders is off; every open HTTPS tab polls `storage.sync` every 60 s and simultaneously writes back on expiry.
4. **Downloader error-lockout & pagination/security gaps (`[M5]`):** A transient scan error permanently sticks `scanning === id` on reload; `decodeURIComponent` crashes the whole scan on any `%` in a filename; `getAll()` lacks a same-origin check and `maxPages` cap on `Link: rel="next"`; `scanCourse` omits `r.ok` and `Accept: application/json` on course/file fetches.
5. **AGPL-3.0 & sibling-repo mismatch (`[M6]`, `[I3]`):** This AGPL-3.0 fork (`1.0.1`) shares Gecko ID `more-settings-for-canvas@timwjt` with the sibling rewrite `more-settings-for-canvas` (now at `1.1.1`), yet `STORE-LISTING.md` here still points `Source` and `Support website` to `TimWJT/more-settings-for-canvas` instead of `TimWJT/more-settings-for-canvas-agpl`, and modified Better Canvas files lack AGPL-3.0 §5(a) modification headers.

---

## Summary Severity Table

| Dimension | Critical | High | Medium | Low | Info | Total |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Security & Privacy | 0 | 0 | 2 | 0 | 0 | 2 |
| Performance & Lag | 0 | 0 | 0 | 1 | 0 | 1 |
| Functionality & Correctness | 0 | 0 | 4 | 4 | 0 | 8 |
| Code Quality & Packaging | 0 | 0 | 0 | 2 | 3 | 5 |
| **Total** | **0** | **0** | **6** | **7** | **3** | **16** |

---

## Prior Audit (`2026-11-16`) Delta Table

All 14 findings from `AUDIT-REPORT-2026-11-16.md` were re-verified line-by-line against the current working tree (HEAD `b9d3e48823ec902ba5f212c4fae0ffa7a2180fd1`).

| Prior ID (`2026-11-16`) | Summary | Current Status | Mapped ID (`2026-11-27`) | Verification Notes |
| --- | --- | --- | --- | --- |
| `[M1]` | `TypeError` crashes & stale state in Custom To-Do, Hover Preview, Actions Menu | **Still Open** | `[M1]` | Verified at `js/content.js:204-253, 386, 435-488, 492-503`. Also noted `storage` fetched on line 386 is unused. |
| `[M2]` | Custom host permission/storage desync & unserialized `syncCanvasScripts()` race | **Still Open** | `[M2]` | Verified at `js/popup.js:116-123` and `js/background.js:93-116`. |
| `[M3]` | Reminders gating mismatch, `NaN` due date, and all-tabs 60 s polling/write storm | **Still Open** | `[M3]` | Verified at `js/content.js:21-26, 90-104, 1068-1082` and `js/reminders.js:104-106, 154-158`. |
| `[M4]` | Dashboard observer misses parent subtrees, premature disconnect before Notes, no SPA nav | **Still Open** | `[M4]` | Verified at `js/content.js:4-6, 116-155`. |
| `[M5]` | Downloader stuck on errors, missing `r.ok`, `%` filename crash, 429-as-locked | **Still Open** | `[M5]` | Verified at `js/downloader.js:21-31, 72, 90-92, 99`. Expanded to include missing `Link: rel="next"` origin/`maxPages` guard (`lines 66-67`). |
| `[M6]` | `STORE-LISTING.md` points to non-AGPL repo; incomplete AGPL-3.0 §5(a) notices | **Still Open** | `[M6]` | Verified at `STORE-LISTING.md:26, 40`, `.git/config:9`, and sibling `more-settings-for-canvas/manifest.json` (now `1.1.1`). |
| `[L1]` | Full-DOM contrast walk, dark-mode CSS syntax defects, incomplete iframe observer, dead CSS | **Still Open** | `[L1]`, `[L3]`, `[L7]` | Split cleanly by dimension (Performance `[L1]` + `contrastTouched` leak; Correctness `[L3]` + Canvas API quirks; Dead Code `[L7]`). |
| `[L2]` | `setAssignmentState` string/numeric `expire` mix, undefined crash, `item.submissions` null safety | **Still Open** | `[L2]` | Verified at `js/content.js:182-197, 407-408, 884`; added `options.dark_preset` crash (`line 591`). |
| `[L3]` | Accessibility, keyboard, and invalid nested `<a>` HTML gaps | **Still Open** | `[L4]` | Verified across `html/popup.html`, `css/popup.css`, `html/downloader.html`, `css/downloader.css`, `js/content.js`. |
| `[L4]` | Host/port normalization, missing popup defaults, cross-host `courseId` collisions, notes collapse | **Still Open** | `[L5]` | Verified across `js/popup.js`, `js/background.js`, `js/reminders.js`, `js/downloader.js`, `js/content.js:1014`. |
| `[L5]` | `DESIGN.md` power button reload requirement & popup/downloader styling divergence | **Still Open** | `[L6]` | Verified at `js/content.js:34-35`, `css/popup.css`, `css/downloader.css`. |
| `[I1]` | No automated tests or lint/packaging scripts | **Still Open** | `[I1]` | Verified: no `package.json`, tests, or `tools/`. |
| `[I2]` | Firefox-only MV3 manifest and WebExtension APIs | **Still Open** | `[I2]` | Verified (by design). |
| `[I3]` | Older `1.0.0` zip and preview PNG remain in `web-ext-artifacts/` | **Still Open** | `[I3]` | Verified; added note on shared Gecko ID with `more-settings-for-canvas` `1.1.1`. |

**Delta Summary:** `0` Fixed, `0` Partially Fixed, `14` Still Open, `0` Regressed (plus new sub-findings added under `[M5]`, `[L1]`, `[L2]`, `[L3]`, `[L7]`, `[I3]`).

---

## Detailed Findings

### Medium Severity

#### `[M1]` Unhandled `TypeError` crashes and stale state in Custom To-Do, Hover Preview, and Actions Menu

- **Severity:** Medium
- **Category:** Functionality & Correctness
- **Confidence:** High
- **Location:** `js/content.js:204-253`, `js/content.js:386`, `js/content.js:435-488`, `js/content.js:492-503`
- **Evidence:**
  1. **Custom assignment creation (`js/content.js:204-231`):** `#bettercanvas-custom-course` initializes to `<option value="" disabled selected>Select course</option>` (`line 269`). Clicking **Create** without selecting a course evaluates `options.custom_cards[""].default` (`line 208`), throwing `TypeError`. Empty title, date, or time inputs are also accepted without validation. On `line 231`, `storage[current_overflow].push(assignment)` throws if `storage[current_overflow]` is undefined. In `reload()` (`lines 221-225`), `loadBetterTodo()` and `loadCardAssignments()` run without updating `options[current_overflow]` or calling `cardAssignments = preloadAssignmentEls()`, and `applyOptionsChanges` (`lines 39-87`) has no case for `custom_assignments*` keys. (Separately, `loadBetterTodo` at `line 386` fetches `storage` from `chrome.storage.sync.get(options.custom_assignments_overflow, storage => ...)` and never uses `storage`; `combineAssignments` reads `options[overflow]` instead.)
  2. **Hover preview (`js/content.js:437-487`):**
     - `loadBetterTodo()` renders `"quiz"` and `"discussion_topic"` items (`lines 396-397`), but `hover_preview` (`lines 464-470`) only builds `apiLink` for `"assignment"` and `"announcement"`. Hovering a quiz or discussion calls `getData(domain + "/api/v1/")` (404) with no `try/catch`, producing an unhandled promise rejection.
     - If an assignment fetch succeeds without matching `announcements[i].id === item.plannable_id`, `while (searchCount < 5 && found === false)` (`lines 452-474`) fetches the identical assignment URL 4 times.
     - `line 458` runs `description === "" ? "No details given" : description.replace(...)`. When Canvas returns `description: null` or `undefined`, `.replace(...)` throws `TypeError`.
     - `mouseleave` (`lines 484-487`) does not call `clearTimeout(delay)`, and after `await getData(apiLink)` (`line 470`) the callback does not re-check `listItem.classList.contains("bettercanvas-todo-hover")` before setting `preview.style.display = "block"` (`line 479`), allowing the tooltip to pop open after the cursor has already left.
  3. **Actions click-out (`js/content.js:492-496`):** `if (e.target.className.includes("bettercanvas")) return;` throws `TypeError: e.target.className.includes is not a function` whenever the user clicks an `<svg>` or `<path>` element (where `className` is an `SVGAnimatedString`) while the to-do actions menu is open.
- **Impact:** Common dashboard interactions (clicking Create early, hovering quizzes/discussions/descriptionless assignments, clicking icons while a menu is open) throw uncaught exceptions and break UI state; new custom to-dos fail to appear on course cards until a full page reload.
- **Concrete Suggested Fix:**
  - Validate course ID (`options.custom_cards?.[courseVal]`), non-empty title, and valid date/time before saving; update `options[current_overflow]` in memory and rebuild `cardAssignments = preloadAssignmentEls()` before `loadCardAssignments()`.
  - Wrap `await getData(apiLink)` in `try/catch`, handle `"quiz"` / `"discussion_topic"` (or show `"No preview available"`), use `(description || "").replace(...)`, exit the loop after a single-item assignment fetch (`break`), call `clearTimeout(delay)` on `mouseleave`, and re-check `listItem.classList.contains("bettercanvas-todo-hover")` after `await`.
  - Replace `e.target.className.includes("bettercanvas")` with `e.target.closest?.('[class*="bettercanvas"]')`.
- **How to Verify:** On Canvas Dashboard with Better Todo on: (1) open `+ Add` and click `Create` without selecting a course; (2) hover a quiz and an assignment with `description: null`; (3) open `...` actions on a to-do item and click any Canvas SVG icon. Confirm zero Console errors and that newly created custom to-dos immediately appear on course cards.

---

#### `[M2]` Custom host permission/storage desync, unrevoked optional permissions, and unserialized `syncCanvasScripts()` race

- **Severity:** Medium
- **Category:** Security & Privacy *(also Functionality & Correctness)*
- **Confidence:** High
- **Location:** `js/popup.js:116-123`, `js/background.js:93-116`
- **Evidence:**
  1. `js/popup.js:116` writes `chrome.storage.sync.set({ canvas_host: host })` **before** calling `browser.permissions.request({ origins: [https://${host}/*] })` (`line 121`). If the user denies or dismisses the Firefox permission prompt, `canvas_host` remains saved in `storage.sync`. Because `js/reminders.js:153` checks `isCanvasHost(location.hostname, canvas_host)`, reminders silently stop on that host while `content.js` never runs there, and `js/downloader.js:25` treats it as Canvas and attempts `executeScript` (which fails).
  2. Clearing or changing `canvas_host` (`js/popup.js:117-119`) never calls `browser.permissions.remove(...)` to revoke previously granted optional host permissions, violating least privilege.
  3. `js/background.js:110-116` invokes `syncCanvasScripts()` at top-level startup AND on `permissions.onAdded`, `permissions.onRemoved`, and `storage.onChanged` (with no `.catch()` on listener invocations). `syncCanvasScripts()` (`lines 93-108`) is `async` with no concurrency lock and unconditionally unregisters then re-registers `CUSTOM_ID`. Concurrent triggers (such as `storage.onChanged` + `permissions.onAdded` when saving a host) can interleave after `unregisterContentScripts` and fail with a duplicate-ID error on `registerContentScripts`. Unconditionally re-registering on every event-page wake also conflicts with `DESIGN.md:43`.
- **Impact:** Denied permission prompts leave the extension in a split-brain state; old custom hosts retain granted host permissions indefinitely; rapid background events can fail script registration; every background wake unnecessarily churns content-script registration.
- **Concrete Suggested Fix:**
  - Only persist `canvas_host` after `permissions.request` resolves `true` (or reconcile against `permissions.contains` in `background.js` / `popup.js`), and revoke the old origin via `browser.permissions.remove` when clearing or replacing `canvas_host`.
  - Serialize `syncCanvasScripts()` behind a promise queue (`syncQueue = syncQueue.then(...)`), skip unregister/register when `existing[0]?.matches?.[0] === match`, and attach `.catch()` to all listener calls.
- **How to Verify:** Enter a custom host in the popup, click Save, and deny the Firefox permission prompt; inspect `storage.sync.get("canvas_host")`. Also clear a previously granted host and check `browser.permissions.getAll()`.

---

#### `[M3]` Reminders fail to update when Cards & Better Todo are off, yet sync data when Reminders is off; cross-tab polling & write storm

- **Severity:** Medium
- **Category:** Functionality & Correctness *(also Privacy & Performance)*
- **Confidence:** High
- **Location:** `js/content.js:21-26`, `js/content.js:90-104`, `js/content.js:1068-1082`, `js/reminders.js:104-106`, `js/reminders.js:154-158`
- **Evidence:**
  1. `js/content.js:26` calls `if (assignments) updateReminders();`, but `getAssignments()` (`line 1069`) only initializes `assignments` when `options.assignments_due === true || options.better_todo === true`. If a user enables **Todo reminders** (`remind: true`) while turning off both Card assignments and Better todo list, `assignments` remains `null` and reminders are never populated or updated.
  2. Conversely, `updateReminders()` (`lines 90-104`) does not check `if (options.remind !== true) return;`. Even when **Todo reminders** is disabled, every Canvas Dashboard visit still writes up to 10 days of assignment titles and URLs into `storage.sync` (`insertReminders(list)`).
  3. At `js/content.js:96-98`, if `item.plannable_date` is missing or invalid (`due` is `NaN`), `due < now || due > now + tenDays` evaluates to `false`, pushing `{ d: NaN, ... }` into `storage.sync` (`line 100`), which `reminders.js:105` then immediately deletes via `storage.sync.set`.
  4. `js/reminders.js:154-158` schedules `setInterval(reminderWatch, 60000)` in **every open non-Canvas HTTPS tab**. When an assignment passes its due time (`r.d < now`), every open tab simultaneously calls `chrome.storage.sync.set({ "reminders": upcoming })` (`line 106`), firing `storage.onChanged` -> `reminderWatch()` across all tabs.
- **Impact:** Users who only want reminders receive none; users who opt out of reminders still have coursework titles written to Firefox Sync; multi-tab sessions perform redundant per-minute storage reads and synchronized write storms on expiration.
- **Concrete Suggested Fix:**
  - Guard `updateReminders()` with `if (options.remind !== true) return;` and `if (!Number.isFinite(due)) return;`, and include `options.remind === true` in `getAssignments()`'s condition (line 1069).
  - Prune expired reminders in a single place (`background.js` via `alarms` or `content.js` on update) rather than calling `storage.sync.set` from every open tab's 60 s interval.
- **How to Verify:** Disable `assignments_due` and `better_todo` with `remind: true`, reload Canvas Dashboard, and inspect `storage.sync.get("reminders")`. Then set `remind: false` with `assignments_due: true`, clear `reminders`, reload Canvas Dashboard, and confirm `reminders` is still populated.

---

#### `[M4]` Dashboard observer misses parent-subtree insertions, can disconnect before Notes initialize, and ignores SPA navigation

- **Severity:** Medium
- **Category:** Functionality & Correctness
- **Confidence:** Medium
- **Location:** `js/content.js:4-6`, `js/content.js:116-155`
- **Evidence:**
  1. `checkDashboardReady()` (`lines 120-129`) only reacts when `mutation.target.id === "DashboardCard_Container"` or `mutation.target.id === "right-side"`. If Canvas mounts `#DashboardCard_Container` (with `.ic-DashboardCard` children already attached) or `#right-side` as a single React subtree into a parent container, `mutation.target.id` is the parent, so the observer ignores it.
  2. Look at the disconnect guard (`lines 135-137`):
     ```js
     const cardsDone = options.assignments_due !== true || document.querySelector(".bettercanvas-card-container");
     const todoDone = options.better_todo !== true || document.querySelector(".bettercanvas-todosidebar");
     if (cardsDone && todoDone && document.querySelector(".bettercanvas-dashboard-notes, #DashboardCard_Container")) observer.disconnect();
     ```
     When `assignments_due !== true` and `dashboard_notes === true`, if `#DashboardCard_Container` is present before cards load (so `ready()` on `line 142` skips `loadDashboardNotes()` because `.ic-DashboardCard` is absent), the first mutation on `#right-side` makes `cardsDone && todoDone` true and matches `#DashboardCard_Container` in the third clause — **disconnecting the observer before `loadDashboardNotes()` ever runs**. Conversely, if `assignments_due === true` and the user has 0 dashboard cards, `.bettercanvas-card-container` never appears and the document-wide observer never disconnects.
  3. `current_page` and `onDashboard` (`lines 5-6`) are `const` values computed once at `document_start`, with no `popstate`/`hashchange` handling.
- **Impact:** Dashboard notes or card assignments can fail to appear depending on Canvas render order or option combinations; an empty dashboard leaves a document-wide `MutationObserver` running for the lifetime of the tab.
- **Concrete Suggested Fix:** Check `document.getElementById("DashboardCard_Container")` and `document.getElementById("right-side")` directly inside the observer callback, require `.bettercanvas-dashboard-notes` specifically when `options.dashboard_notes === true` before disconnecting, and add a timeout fallback to disconnect the observer on empty dashboards.
- **How to Verify:** Trace `js/content.js:135-154` with `assignments_due: false, dashboard_notes: true, better_todo: true` when `#DashboardCard_Container` mounts empty and `#right-side` mutates first.

---

#### `[M5]` Downloader sidebar gets stuck on errors, lacks `r.ok`/origin/pagination guards, and crashes on `%` in filenames

- **Severity:** Medium
- **Category:** Functionality & Correctness *(also Security & Privacy)*
- **Confidence:** High
- **Location:** `js/downloader.js:21-31`, `js/downloader.js:60-72`, `js/downloader.js:90-92`, `js/downloader.js:99`
- **Evidence:**
  1. **Stuck error state & tab-switch race (`js/downloader.js:27-30`):** `refresh()` sets `scanning = id` before `init(tab, id)` resolves and returns early if `scanning === id`. If `init()` fails (transient network error, Canvas login redirect, or denied `executeScript`) and the user reloads the Canvas tab (`tabs.onUpdated`), `scanning === id` is still true, so `refresh()` returns early and never retries. Rapid tab switches can also interleave concurrent `refresh()` runs.
  2. **Unbounded, unvalidated `Link: rel="next"` pagination (`js/downloader.js:60-68`):** Unlike `js/content.js:1093-1094`, `getAll()` does not verify `new URL(next[1]).origin === location.origin` and has no `maxPages` cap.
  3. **Missing `r.ok` check (`js/downloader.js:72`):** `const info = await (await fetch(`${base}/courses/${courseId}`)).json();` does not check `r.ok` (unlike `getAll` on `line 64`).
  4. **`URIError` crash on `%` (`js/downloader.js:99`):** `decodeURIComponent(f.filename || "")` has no `try/catch`. Any Canvas file whose `f.filename` contains an unencoded `%` (e.g., `100% solution.pdf`) throws `URIError` and aborts the entire course scan (`line 125`).
  5. **Rate-limit / network errors masked as `"locked"` (`js/downloader.js:90-92`):** Any non-OK status (`429` rate limit, `401`, `5xx`) or fetch error in the 6-worker loop stores `{ locked_for_user: true }`, displaying the file as `"locked"`.
- **Impact:** A single transient error locks the sidebar on that course until navigating away; one `%` filename breaks scanning the whole course; rate-limited files silently appear as locked; pagination has no safety bound or same-origin check.
- **Concrete Suggested Fix:** Reset `scanning = null` in `init(...).catch(...)` (and track a monotonically increasing scan token to discard stale runs); enforce `new URL(next[1]).origin === location.origin` and a `maxPages` limit in `getAll()`; check `r.ok` on `line 72`; wrap `decodeURIComponent` in `try/catch`; distinguish `403` (`locked`) from `429`/network errors (with retry/backoff or an explicit error badge).
- **How to Verify:** Inspect `js/downloader.js:27-30, 60-72, 90-92, 99`; test scanning a course with a `%` filename or after forcing a failed `init()` and reloading the tab.

---

#### `[M6]` `STORE-LISTING.md` points Source and Support links to the non-AGPL `1.1.1` repo; incomplete AGPL-3.0 §5(a) modification notices

- **Severity:** Medium
- **Category:** Security & Privacy *(Licensing & AMO Compliance)*
- **Confidence:** High
- **Location:** `STORE-LISTING.md:26`, `STORE-LISTING.md:37`, `STORE-LISTING.md:40`, `.git/config:9`, `js/*.js`, `css/*.css`
- **Evidence:**
  - `.git/config:9` confirms this repository is `https://github.com/TimWJT/more-settings-for-canvas-agpl.git` (`v1.0.1`, AGPL-3.0).
  - The sibling repository `more-settings-for-canvas` is now at `v1.1.1` (a clean rewrite with a different file layout: `settings.js`, `content/canvas.js`, etc.).
  - `STORE-LISTING.md:26` and `STORE-LISTING.md:40` in this AGPL repo still point **Source** and **Support website** to `https://github.com/TimWJT/more-settings-for-canvas` rather than `https://github.com/TimWJT/more-settings-for-canvas-agpl`.
  - Under AGPL-3.0 §5(a), modified source files must carry prominent notices stating that you modified them and giving a relevant date. Only `js/content.js:1` has a brief fork comment (without author/date); `js/popup.js`, `js/reminders.js`, `js/background.js`, `css/content.css`, and `css/popup.css` carry no license or modification notice.
- **Impact:** Users or AMO reviewers following `STORE-LISTING.md` for `1.0.1` are directed to the non-AGPL `1.1.1` repository instead of the corresponding AGPL-3.0 source repository, creating a copyleft source-offer mismatch.
- **Concrete Suggested Fix:** Update `STORE-LISTING.md:26, 40` to `https://github.com/TimWJT/more-settings-for-canvas-agpl` (or clearly mark `STORE-LISTING.md` as archived/superseded), and add brief AGPL-3.0 + modification date notices to the modified Better Canvas JS/CSS files.
- **How to Verify:** Compare `STORE-LISTING.md:26, 40` against `.git/config:9` and `more-settings-for-canvas/manifest.json`.

---

### Low Severity

#### `[L1]` Full-DOM `contrastPass()` exceeds `DESIGN.md` speed budget, `contrastTouched` leaks detached nodes, and sequential module/unthrottled download fetches

- **Severity:** Low
- **Category:** Performance & Lag
- **Confidence:** High
- **Location:** `js/content.js:623, 645, 681-807`, `js/downloader.js:76-94`, `js/background.js:71-84`
- **Evidence:**
  1. `contrastPass()` (`js/content.js:684-759`) walks the entire `document.body` calling `getComputedStyle(el)` on every element and every direct child `<svg>` (comment at `line 682`: *"~150 ms on a big modules page"*). Although time-sliced into 8 ms chunks (`lines 768-778`), total main-thread CPU work far exceeds `DESIGN.md:38-46`'s ~5 ms budget, and interleaving `applyWrites()` every 32 elements forces repeated style recalculations. `contrastObserver` (`lines 799-803`) also re-scans every added DOM subtree (including `.bettercanvas-*` and `#bettercanvas-reminders`) with no node cap.
  2. **Detached-node memory leak (`js/content.js:623, 645`):** `contrastTouched` is a strong `Set` of DOM elements that is only cleared in `stopContrastFix()`. On long-lived Canvas tabs where React/Canvas dynamically mounts and unmounts modals, modules, or pagination views, removed elements remain retained in memory.
  3. **Large-course downloader bottlenecks:** `js/downloader.js:77-79` fetches missing module items sequentially (`for (const mod of mods) await getAll(...)`) rather than with bounded concurrency; `js/background.js:71-84` queues all selected files in a tight `for` loop with no concurrency/rate throttling on large selections.
- **Impact:** Extra main-thread CPU work on large Canvas pages, gradual memory retention on long-lived tabs, and slow module scanning / download bursts on very large courses.
- **Concrete Suggested Fix:** Skip `.bettercanvas-*` / `#bettercanvas-reminders` in `contrastObserver`, periodically prune `!el.isConnected` entries from `contrastTouched`, and fetch missing module items in `downloader.js` with bounded concurrency (e.g., 4–6 workers) while respecting `Retry-After` / `429` responses.
- **How to Verify:** Inspect `js/content.js:623, 645, 684-803` and `js/downloader.js:77-79`; profile a large Canvas Modules page in Firefox Performance DevTools.

---

#### `[L2]` `setAssignmentState`, `dark_preset`, and `item.submissions` null-safety & mixed string/numeric `expire` eviction bug

- **Severity:** Low
- **Category:** Functionality & Correctness
- **Confidence:** High
- **Location:** `js/content.js:182-197`, `js/content.js:407-408`, `js/content.js:591`, `js/content.js:884`
- **Evidence:**
  - `setAssignmentState()` (`lines 183-184`) runs `let states = options.assignment_states; let length = JSON.stringify(states).length;`. If `options.assignment_states` is `undefined` (e.g., cleared sync storage), `JSON.stringify(undefined)` returns `undefined`, throwing `TypeError`.
  - When `length > 7400` (`line 187`), eviction sorts by `(a, b) => states[b].expire - states[a].expire`. `loadBetterTodo` (`lines 512, 518, 522`) stores `expire` as numeric ms, whereas `createCardAssignment` (`line 884`) stores `expire: assignment.plannable_date` (an ISO date string). Subtracting ISO strings evaluates to `NaN`, breaking oldest-entry eviction.
  - `generateDarkModeCSS()` (`line 591`) calls `Object.keys(options.dark_preset)`, which throws `TypeError` if `options.dark_preset` is `undefined`.
  - `loadBetterTodo` (`lines 407-408`) accesses `item.submissions.submitted` without optional chaining (unlike `line 409` which uses `item?.submissions?.submitted`), throwing if `item.submissions` is `null`/`undefined`.
- **Impact:** Storage-cap eviction drops arbitrary states; cleared/incomplete sync storage or null `submissions` crashes dark mode or to-do rendering.
- **Concrete Suggested Fix:** Default `options.assignment_states || {}` and `options.dark_preset || {}`; store `new Date(assignment.plannable_date).getTime()` in `createCardAssignment` (`line 884`); coerce `Number(states[x]?.expire) || 0` in the eviction sort; use `item.submissions?.submitted === true` on `lines 407-408`.
- **How to Verify:** Read `js/content.js:183-195, 407-408, 591, 884`.

---

#### `[L3]` Dark-mode CSS syntax defects, incomplete `runiframeChecker()`, and Canvas API `while(1);` / `Accept` header quirks

- **Severity:** Low
- **Category:** Functionality & Correctness
- **Confidence:** High
- **Location:** `js/content.js:589`, `js/content.js:830-861`, `js/content.js:1090`, `js/downloader.js:65, 72, 90-91`
- **Evidence:**
  1. `js/content.js:589` contains two verified CSS syntax bugs:
     - `},.muted-notice{background-image:none!important}` — the stray leading comma makes `,.muted-notice` an invalid selector list, so CSS parsers discard the rule.
     - `,.ic-tokens,ic-tokeninput-input,` — missing leading `.` on `ic-tokeninput-input` (matches a nonexistent `<ic-tokeninput-input>` tag instead of `.ic-tokeninput-input`).
  2. `runiframeChecker()` (`js/content.js:830-861`) only checks `mutation.addedNodes[0]` (`line 847`) when `nodeName == "IFRAME"`, missing `addedNodes[1..]` and any `<iframe>` nested inside a wrapper element, and has no `load` listener for iframes whose `contentDocument.body` isn't populated at insertion time. Lines `839` and `853` also toggle `"bettercanvas--darkmode--enabled"` (double dashes) whereas `line 604` uses `"bettercanvas-darkmode-enabled"`.
  3. **Canvas API quirks:** `js/downloader.js:72` and `90` call `fetch(...)` without `headers: { Accept: "application/json" }` (unlike `line 63` and `js/content.js:1088`). Neither `js/content.js:1090` nor `js/downloader.js:65, 72, 91` strips Canvas's `while(1);` anti-JSON-hijacking prefix if an endpoint or older Canvas instance returns it.
- **Impact:** `.muted-notice` and `.ic-tokeninput-input` stay unstyled in dark mode; dynamically loaded or wrapped same-origin iframes (e.g., RCE editors) can stay light; endpoints returning `while(1);` would fail JSON parsing.
- **Concrete Suggested Fix:** Fix `,.muted-notice` and `.ic-tokeninput-input` in `js/content.js:589`; iterate all `addedNodes` and descendant `iframe`s (with a `load` handler) in `runiframeChecker()`; send `Accept: application/json` on all Canvas API fetches and parse via a tiny `parseCanvasJson(res)` helper that strips `/^while\(1\);/` before `JSON.parse`.
- **How to Verify:** Search `js/content.js:589` for `},.muted-notice{` and `,ic-tokeninput-input,`; inspect `js/content.js:839-855` and `js/downloader.js:72, 90`.

---

#### `[L4]` Accessibility, keyboard operability, and invalid nested `<a>` HTML in Popup, Downloader, and Canvas UI

- **Severity:** Low
- **Category:** Functionality & Correctness *(Accessibility & UX)*
- **Confidence:** High
- **Location:** `html/popup.html:29-34, 56-59, 101-104, 135, 138`, `css/popup.css:20-21`, `html/downloader.html:10, 16-18`, `css/downloader.css`, `js/content.js:269, 279, 285, 416, 428, 437, 498, 872, 881`
- **Evidence:**
  1. **Popup:** `#numAssignmentsSlider` (`line 58`) and `#numTodoItemsSlider` (`line 103`) lack `<label>` or `aria-label`; clicking `.option-name` (`<span>`) does not toggle the switch; `#host_status` (`line 135`) lacks `aria-live="polite"`; `css/popup.css:20-21` styles `::-webkit-slider-thumb` without `::-moz-range-thumb` (native unstyled thumbs in Firefox); credit link (`line 138`) uses `target="_blank"` without `rel="noopener noreferrer"`.
  2. **Injected Canvas UI (`js/content.js`):** `loadBetterTodo` (`lines 416, 428`) nests `<a class="bettercanvas-todoitem-title">` inside `<a class="bettercanvas-todo-item">` (invalid HTML); `.bettercanvas-todo-actions-btn` (`lines 416, 498`) is an icon-only `<button>` with no `aria-label` or `type="button"`; `headerText` ("To Do"/"Done", `lines 279, 285`) and `assignmentDueAt` (`lines 872, 881`, `mouseup` only) are `<span>`s unreachable by keyboard; `hover_preview` (`line 437`) is mouse-only and `left: -400px` (`css/content.css:55`) clips on narrow viewports; `#bettercanvas-custom-*` inputs (`line 269`) lack labels.
  3. **Downloader:** `#back` (`line 10`) lacks `aria-label`; toolbar buttons (`lines 16-18`) lack `type="button"`; `css/downloader.css` has no `:focus-visible` rule.
- **Impact:** Screen reader users miss slider/button/status labels; keyboard users cannot toggle "To Do"/"Done", cross off card assignments, or preview items; nested `<a>` tags produce undefined browser click/DOM behavior.
- **Concrete Suggested Fix:** Add `aria-label`/`<label>` to sliders, custom inputs, and icon buttons; replace clickable `<span>`s with `<button type="button">`; change inner `.bettercanvas-todoitem-title` from `<a>` to `<span>`; add `::-moz-range-thumb` in `css/popup.css`, `:focus-visible` in `css/downloader.css`, `aria-live="polite"` on `#host_status`, and `rel="noopener noreferrer"` on `html/popup.html:138`.
- **How to Verify:** Tab through the popup, downloader sidebar, and Canvas Dashboard to-do list using keyboard only and Firefox Accessibility Inspector.

---

#### `[L5]` Host/port normalization inconsistency, missing popup defaults, cross-host `courseId` collisions, and `notes` height collapse

- **Severity:** Low
- **Category:** Functionality & Correctness
- **Confidence:** Medium
- **Location:** `js/popup.js:6-51, 64, 109`, `js/background.js:60, 74-75, 97`, `js/reminders.js:5`, `js/downloader.js:25, 27, 52`, `js/content.js:429, 1014`
- **Evidence:**
  1. `js/popup.js:109` validates `canvas_host` with `/^[a-z0-9.-]+\.[a-z]{2,}$/` (rejecting ports and `localhost`, yet accepting invalid strings like `..com` or `-a.com`). Meanwhile `background.js:60`, `popup.js:64`, and `reminders.js:5` still do `canvasHost.split(":")[0]`, whereas `downloader.js:25` and `background.js:97` do not.
  2. `js/popup.js:6-51` does not merge default values when `storage.sync` keys are `undefined`, displaying all switches off and blank slider labels (`el.value = undefined`).
  3. `js/downloader.js:27, 52` keys `scanning` and `done_<courseId>` solely by numeric `courseId` without the Canvas hostname, so switching between two Canvas instances sharing a course ID skips re-scanning and collides on download history.
  4. `js/content.js:1014` sets `notes.style.height = notes.scrollHeight + 5 + "px"`. If `#DashboardCard_Container` is hidden/unlaid-out when `loadDashboardNotes()` runs, `scrollHeight` is `0`, collapsing the textarea to `5px`.
  5. *(Defense-in-depth)* `js/content.js:429` assigns `title.style = "color:" + ...` via string concatenation instead of `title.style.setProperty("color", ..., "important")`; `js/background.js:75` checks `part === ".."` and `part === ""` but does not also reject `\` or `.` independently of `downloader.js:clean()`.
- **Impact:** Edge-case host validation quirks, collapsed notes textarea if initialized hidden, and cross-host `courseId` collisions in the downloader.
- **Concrete Suggested Fix:** Parse/validate `canvas_host` uniformly (e.g., strict label regex `/^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+$/`), merge defaults in `popup.js`, include hostname in `scanning` / `done_<host>_<courseId>`, guard `notes.scrollHeight > 0` (plus CSS `min-height`), and use `style.setProperty` on `content.js:429`.
- **How to Verify:** Inspect `js/popup.js:44-45, 109`, `js/downloader.js:25-27, 52`, and `js/content.js:429, 1014`.

---

#### `[L6]` `DESIGN.md` compliance gaps: power button requires reload on Canvas; popup & downloader styling divergence

- **Severity:** Low
- **Category:** Code Quality & Packaging *(UX / `DESIGN.md`)*
- **Confidence:** High
- **Location:** `js/content.js:34-35`, `html/popup.html:12-26`, `css/popup.css`, `css/downloader.css`
- **Evidence:**
  - `DESIGN.md:88-94` specifies that toggling the power button should update open pages immediately where possible and only ask to reload when something cannot change live.
  - `js/content.js:35` (`if (changes.enabled || options.enabled === false) return;`) ignores `enabled` changes completely, forcing a manual reload even though `html.msfc-on`, `toggleDarkMode()`, `applyAestheticChanges()`, and `hideReminderBox()` can all revert immediately.
  - The popup omits the header gradient wash, subtitle, tabs, and switch hint text described in `DESIGN.md:9-15`, and `css/downloader.css` uses a `#ffffff` / `#1f2125` + `#b5232f` red theme instead of the `#161616` + `#8dd28d` theme.
- **Impact:** Toggling the power button off leaves Canvas dark until Reload is clicked (inconsistent with `reminders.js` on other sites and `DESIGN.md`).
- **Concrete Suggested Fix:** Handle `changes.enabled` in `applyOptionsChanges` to immediately toggle `html.msfc-on`, dark mode, aesthetic CSS, and reminders, prompting to reload only when dashboard DOM features were injected.
- **How to Verify:** Open Canvas with dark mode on, click the popup power button off, and observe Canvas remains dark until Reload is clicked.

---

#### `[L7]` Dead CSS, unused variables/storage reads, and 30 KB single-line inline CSS string

- **Severity:** Low
- **Category:** Code Quality & Packaging
- **Confidence:** High
- **Location:** `css/content.css:1-4, 8-17, 74-81`, `css/popup.css:1, 24-25, 33-37, 43-60`, `js/content.js:220, 386, 589`
- **Evidence:**
  - `css/content.css` retains unused rules from removed Better Canvas features (`.extension-weight_select`, `.hypodivcalc`, `.hypocalcform*`, `.extension-embed-hidden`, `.extension-linkpreview`, `.extension-aldue`, `.extension-update*`, `.extension-skeleton*`, and unused `@keyframes slide`).
  - `css/popup.css` has a duplicate `--inputbg` declaration (`line 1`), unused selectors (`a.option-container`, `h2`, `.tab`, `textarea`), Firefox-ignored `::-webkit-scrollbar*` rules (`lines 43-46`), and unused `@keyframes like` (`lines 48-60`).
  - `js/content.js:589` is a 30,300-character single-line CSS string containing removed Better Canvas selectors (`.hypodivcalc`, `.bettercanvas-course-credit`, `.bettercanvas-card-grade`, `.bettercanvas-gpa-*`).
  - `js/content.js:220` declares unused `let found = false;`; `js/content.js:386` performs an async `chrome.storage.sync.get(options.custom_assignments_overflow, storage => ...)` whose `storage` result is never read.
- **Impact:** Inflates maintenance and AMO review surface and adds unnecessary async storage latency to every `loadBetterTodo()` call.
- **Concrete Suggested Fix:** Remove dead CSS/selectors, remove unused `found` and the redundant `storage.sync.get` wrapper at `js/content.js:386`, and consider moving static dark-mode CSS to a dedicated `.css` file.
- **How to Verify:** Search for the listed selectors/variables across the repository.

---

### Info

#### `[I1]` No automated tests or lint/packaging scripts

- **Severity:** Info
- **Category:** Code Quality & Packaging
- **Confidence:** High
- **Location:** Repository root (`more-settings-for-canvas-agpl/`)
- **Evidence:** No `package.json`, test suite, linter config, or `tools/` directory exists in this repository.
- **Impact:** Regressions in host validation, custom to-dos, hover previews, and downloader error recovery have no automated safety net.
- **Concrete Suggested Fix:** If continuing active maintenance of this AGPL fork, add unit tests for `cleanHost`, `getData`, `withExtension`, `setAssignmentState`, and `queueDownloads` (or a headless Firefox Selenium harness per `DESIGN.md:50-57`).
- **How to Verify:** Inspect the repository root directory listing.

---

#### `[I2]` Firefox-only MV3 manifest and WebExtension APIs

- **Severity:** Info
- **Category:** Code Quality & Packaging
- **Confidence:** High
- **Location:** `manifest.json:15-19, 55-75`, `js/popup.js:94, 121`
- **Evidence:** Uses `background.scripts`, `sidebar_action`, `browser_specific_settings.gecko` (`strict_min_version: "128.0"`), `browser.sidebarAction.open()`, `browser.permissions.request()`, and promise-returning `runtime.onMessage` (`js/background.js:53-57`).
- **Impact:** Expected by design (Firefox-only per `README.md:3`).
- **Concrete Suggested Fix:** None required.
- **How to Verify:** Read `manifest.json:15-19, 55-75` and `js/popup.js:94`.

---

#### `[I3]` Legacy `1.0.0` zip and preview image in `web-ext-artifacts/`; shared Gecko ID with sibling `more-settings-for-canvas` (`1.1.1`)

- **Severity:** Info
- **Category:** Code Quality & Packaging
- **Confidence:** High
- **Location:** `web-ext-artifacts/`, `manifest.json:57`, `../more-settings-for-canvas/manifest.json:4, 76`
- **Evidence:**
  - `web-ext-artifacts/` (gitignored) still holds `more_settings_for_canvas-1.0.0.zip` (56,187 B, stale against working tree) and `power-pill-preview.png` (118,184 B) alongside the current `more_settings_for_canvas-1.0.1.zip` (57,148 B, 100% SHA-256 match).
  - Both this AGPL repo (`1.0.1`) and the sibling `more-settings-for-canvas` rewrite (`1.1.1`) declare the exact same `browser_specific_settings.gecko.id`: `"more-settings-for-canvas@timwjt"`.
- **Impact:** Installing or uploading both repos to the same AMO listing/profile will treat `1.1.1` as an upgrade over `1.0.1`. Leaving `1.0.0.zip` locally is benign.
- **Concrete Suggested Fix:** Optionally prune `more_settings_for_canvas-1.0.0.zip` and `power-pill-preview.png`, and keep a clear note in `README.md` / `STORE-LISTING.md` if `more-settings-for-canvas-agpl` is archived in favor of `1.1.1` (or assign a distinct Gecko ID if maintaining it as a separate public fork).
- **How to Verify:** List `web-ext-artifacts/` and compare `manifest.json:57` with `more-settings-for-canvas/manifest.json:76`.

---

## Prioritized Action Plan

*(Note: Because sibling `more-settings-for-canvas` (`1.1.1`) shares the same Gecko ID and supersedes this `1.0.1` AGPL fork, apply Priority 1 immediately for AGPL/listing hygiene, and apply Priorities 2–3 if releasing a `1.0.2` maintenance update.)*

1. **Priority 1 — AGPL & Store Listing Hygiene (`[M6]`):**
   - Point `STORE-LISTING.md:26, 40` to `https://github.com/TimWJT/more-settings-for-canvas-agpl` (or mark `STORE-LISTING.md` archived/superseded).
   - Add concise AGPL-3.0 + modification date headers to modified Better Canvas JS/CSS files (`js/content.js`, `js/popup.js`, `js/reminders.js`, `js/background.js`, `css/content.css`, `css/popup.css`).
2. **Priority 2 — High-Impact Bug Fixes (`[M1]`, `[M5]`, `[L2]`, `[L3]`):**
   - Fix `js/content.js` crashes: validate custom to-do inputs and refresh `options`/`cardAssignments`; guard `hover_preview` (`try/catch`, `description || ""`, quiz/discussion handling, `clearTimeout`, post-`await` hover check); fix `clickOutActions` SVG click (`e.target.closest?.('[class*="bettercanvas"]')`); fix `options.assignment_states || {}`, `options.dark_preset || {}`, `item.submissions?.submitted === true`, and numeric `expire` on `line 884`.
   - Fix `js/downloader.js`: reset `scanning = null` on error, add same-origin + `maxPages` check in `getAll()`, check `r.ok` on `line 72`, send `Accept: application/json`, wrap `decodeURIComponent` in `try/catch`, and separate `429`/network errors from `"locked"`.
   - Fix `},.muted-notice{` and `,ic-tokeninput-input,` in `js/content.js:589`.
3. **Priority 3 — Lifecycle, Permissions & Performance (`[M2]`, `[M3]`, `[M4]`, `[L1]`, `[L4]`–`[L7]`):**
   - Only save `canvas_host` after `permissions.request` succeeds, revoke old host permissions on clear/change, and serialize `syncCanvasScripts()` with a match-equality guard.
   - Gate `updateReminders()` on `options.remind === true`, allow `getAssignments()` to run when `remind === true`, guard `Number.isFinite(due)`, and centralize expired-reminder pruning out of per-tab `setInterval`.
   - Harden `checkDashboardReady()` observer/disconnect logic, prune detached nodes from `contrastTouched`, fix popup/content accessibility gaps (`[L4]`), remove dead CSS/redundant storage read (`[L7]`), and rebuild `web-ext-artifacts/` if bumping to `1.0.2`.
