# Audit Report: More Settings for Canvas (`more-settings-for-canvas-agpl`)

- **Extension Name:** More Settings for Canvas (`more-settings-for-canvas@timwjt`)
- **Manifest Version / Extension Version:** MV3 / `1.0.1`
- **Audit Date:** 2026-11-16
- **Target Path:** `C:\Users\Tim\Documents\Coding\Browser Extensions\more-settings-for-canvas-agpl`
- **Repository Remote (`.git/config`):** `https://github.com/TimWJT/more-settings-for-canvas-agpl.git` (branch `main`, HEAD `b9d3e48823ec902ba5f212c4fae0ffa7a2180fd1`)
- **Audit Scope (all files read in full unless binary):**
  - Root & Docs: `manifest.json` (79 lines, 1,781 B), `README.md` (50 lines, 3,632 B), `STORE-LISTING.md` (50 lines, 3,200 B), `LICENSE` (661 lines, 34,523 B), `.gitignore` (4 lines, 45 B), `icon.svg` (10 lines, 654 B), `AUDIT-REPORT.md` (243 lines, 32,317 B), `.git/HEAD`, `.git/config`, `.git/logs/HEAD`.
  - HTML: `html/popup.html` (145 lines, 8,424 B), `html/downloader.html` (34 lines, 946 B).
  - CSS: `css/content.css` (97 lines, 8,028 B), `css/popup.css` (103 lines, 6,278 B), `css/downloader.css` (83 lines, 2,730 B).
  - JS: `js/background.js` (116 lines, 4,999 B), `js/content.js` (1,121 lines, 95,957 B), `js/downloader.js` (266 lines, 10,569 B), `js/popup.js` (124 lines, 5,797 B), `js/reminders.js` (160 lines, 11,265 B).
  - Shared Reference Docs: `C:\Users\Tim\Documents\Coding\Browser Extensions\DESIGN.md` (101 lines), `C:\Users\Tim\Documents\Coding\Browser Extensions\RELEASES-2026-11-12.md` (99 lines).
- **Static Checks Run & Exact Outcomes (read-only):**
  - `manifest.json` JSON parse via PowerShell `ConvertFrom-Json`: **PASS** (`name=More Settings for Canvas`, `version=1.0.1`).
  - Artifact SHA-256 comparison (`web-ext-artifacts/more_settings_for_canvas-1.0.1.zip` vs working tree): **PASS** — all 13 files inside the zip match the working tree byte-for-byte.
  - HTML duplicate-ID scan via PowerShell regex over `html/popup.html` (29 IDs) and `html/downloader.html` (13 IDs): **PASS** — 0 duplicate IDs.
  - CSS/JS/HTML cross-reference & metrics check via PowerShell: verified `js/content.js` line 589 is 30,300 chars, contains 3 `--bcbuttons` occurrences (all with `var(--bcbackground-2)` fallback), and contains a `},.muted-notice{` selector syntax defect; verified unused Better Canvas classes remain in `css/content.css` and `js/content.js:589`.
  - Unavailable local tools: `node` and `web-ext` are not installed on PATH; WindowsApps `python.exe` stub failed with access error; `git` CLI returned `Permission denied` on `chdir` (git metadata was read directly via `.git/` files). No browser runtime / live Canvas DOM / AMO lint run was executed.

---

## Executive Summary & Overall Verdict

**Overall Verdict: Conditionally Acceptable for Personal/Legacy Maintenance — Major Security Fixes Landed in `1.0.1`, but Reliability, Lifecycle, and Documentation Gaps Remain.**

Between `1.0.0` (audited in `AUDIT-REPORT.md` on 2026-11-12) and `1.0.1` (current tree and `more_settings_for_canvas-1.0.1.zip`), the author resolved the highest-severity issues:
1. Due-soon reminders on `https://*/*` now render inside a **`closed` shadow root** (`js/reminders.js:79`), blocking page scripts from reading assignment titles/links or rewriting reminder `href`s in Firefox's isolated content-script world.
2. Course file scanning moved from `world: "MAIN"` to `world: "ISOLATED"` (`js/downloader.js:44`), and `js/background.js:53-76` now verifies `sender.url`, `https:` protocol, Canvas host match, and safe relative filename segments before calling `downloads.download`.
3. `getData()` (`js/content.js:1085-1097`) now checks `response.ok` and paginates `Link: rel="next"` (same-origin checked), and popup switches are now keyboard-operable with `role="switch"`, `aria-checked`, and `:focus-visible`.

However, this `1.0.1` AGPL codebase still has **6 Medium**, **5 Low**, and **3 Info** findings:
- **Runtime crashes & broken paths in `js/content.js`:** Creating a custom to-do without choosing a course throws `TypeError`; hovering over a quiz/discussion or an assignment with `description: null` crashes `hover_preview`; clicking an SVG while the to-do actions menu is open throws `TypeError` on `e.target.className.includes(...)`; and newly created custom to-dos don't update course cards without a reload.
- **State & permission sync bugs:** Saving a custom `canvas_host` persists to `storage.sync` even when the user denies Firefox's permission prompt (breaking both `content.js` and `reminders.js` on that host), `syncCanvasScripts()` lacks a concurrency lock and re-registers on every event-page wake, and `updateReminders()` fails to run if both card assignments and better to-do are turned off.
- **Performance vs. `DESIGN.md`:** `contrastPass()` still walks the entire Canvas `document.body` calling `getComputedStyle` (~150 ms total work, time-sliced into 8 ms chunks) and `reminders.js` polls `storage.sync` every 60 s from every open HTTPS tab.
- **AGPL-3.0 / Store-listing mismatch:** `STORE-LISTING.md` links `Source` and `Support website` to `TimWJT/more-settings-for-canvas` (which `RELEASES-2026-11-12.md` identifies as the `All Rights Reserved` `1.1.0` rewrite) rather than `TimWJT/more-settings-for-canvas-agpl`.

---

## Summary Severity Table

| Category | Critical | High | Medium | Low | Info | Total |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Security & Privacy | 0 | 0 | 1 | 0 | 0 | 1 |
| Correctness & Bugs | 0 | 0 | 4 | 2 | 0 | 6 |
| Efficiency & Performance | 0 | 0 | 0 | 1 | 0 | 1 |
| Code Quality & Maintainability | 0 | 0 | 0 | 0 | 0 | 0 |
| Accessibility & UX / `DESIGN.md` | 0 | 0 | 0 | 2 | 0 | 2 |
| Manifest / Packaging / AGPL / Docs / Tests | 0 | 0 | 1 | 0 | 3 | 4 |
| **Total** | **0** | **0** | **6** | **5** | **3** | **14** |

*(Note: several findings span two categories—e.g. code quality/dead CSS is grouped with performance/CSS defects in `[L1]`, and `STORE-LISTING.md` / AGPL compliance is `[M6]`.)*

---

## Detailed Findings

### `[M1]` Unhandled `TypeError` crashes and stale state in Custom To-Do, Hover Preview, and Actions Menu

- **Severity:** Medium
- **Category:** Correctness & Bugs
- **Confidence:** High
- **Location:** `js/content.js:204-253`, `js/content.js:435-487`, `js/content.js:492-503`
- **Evidence:**
  1. **Custom assignment creation (`js/content.js:204-216`):** The course `<select>` starts on `<option value="" disabled selected>Select course</option>` (`line 269`). Clicking **Create** without selecting a course evaluates `options.custom_cards[""].default` (`line 208`), throwing `TypeError`. Empty title/date/time inputs are also accepted without validation. Furthermore, `reload()` (`lines 221-225`) calls `loadBetterTodo()` and `loadCardAssignments()` without re-running `preloadAssignmentEls()` or updating `options[current_overflow]`, and `applyOptionsChanges` (`lines 39-87`) has no case for `custom_assignments*` keys.
  2. **Hover preview (`js/content.js:443-481`):**
     - `loadBetterTodo()` adds `"quiz"` and `"discussion_topic"` items (`lines 396-397`), but `hover_preview` (`lines 464-470`) only builds `apiLink` for `"assignment"` and `"announcement"`. Hovering a quiz or discussion calls `getData(domain + "/api/v1/")` (404), and because there is no `try/catch`, it causes an unhandled rejection and skips `preview.style.display = "block"`.
     - If an assignment fetch succeeds without matching `announcements[i].id === item.plannable_id` (or if `announcements` already doesn't match), the `while (searchCount < 5 && found === false)` loop fetches the exact same assignment URL 4 times.
     - Line 458 checks `description === "" ? ... : description.replace(...)`. When Canvas returns `description: null` (common for assignments with no description), `null.replace(...)` throws `TypeError`.
     - `mouseleave` (`lines 484-487`) removes `.bettercanvas-todo-hover` and hides `preview`, but does not abort or guard the async `setTimeout` callback after `await getData(apiLink)` (`line 470`), so `preview.style.display = "block"` (`line 479`) can re-open the tooltip after the cursor has already left.
  3. **Todo actions click-out (`js/content.js:492-496`):** `clickOutActions` checks `if (e.target.className.includes("bettercanvas")) return;`. When the user clicks any `<svg>` or `<path>` element anywhere on Canvas while a to-do actions menu is open, `e.target.className` is an `SVGAnimatedString` object, throwing `TypeError: e.target.className.includes is not a function`.
- **Impact:** Clicking Create without a course, hovering quizzes/discussions/descriptionless assignments, or clicking an icon while an actions menu is open throws uncaught exceptions and breaks the UI interaction; new custom to-dos fail to show on course cards until reload.
- **Suggested Fix:**
  - Validate `#bettercanvas-custom-course`, `#bettercanvas-custom-name`, date, and time before creating the item; update `options` in memory and call `cardAssignments = preloadAssignmentEls()` before `loadCardAssignments()`.
  - Wrap `await getData(apiLink)` in `try/catch`, handle `"quiz"` / `"discussion_topic"` (or show `"No preview for this item type"`), check `(description || "").replace(...)`, break on single-item assignment fetches (`searchCount = 5`), and re-check `listItem.classList.contains("bettercanvas-todo-hover")` after `await` before setting `preview.style.display = "block"`.
  - Replace `e.target.className.includes("bettercanvas")` with `e.target.closest?.('[class*="bettercanvas"]')`.
- **How to Verify:** Open Canvas Dashboard with Better Todo enabled: (1) click `+ Add` -> `Create` without choosing a course; (2) hover a quiz or an assignment with `description: null`; (3) open `...` actions on a todo item and click any Canvas SVG icon. Check Browser Console for `TypeError` / unhandled rejections.

---

### `[M2]` Custom host permission/storage desync and unserialized `syncCanvasScripts()` race on wake

- **Severity:** Medium
- **Category:** Security & Privacy *(also Correctness)*
- **Confidence:** High
- **Location:** `js/popup.js:116-123`, `js/background.js:93-116`
- **Evidence:**
  1. `js/popup.js:116` writes `chrome.storage.sync.set({ canvas_host: host })` **before** calling `browser.permissions.request({ origins: [https://${host}/*] })` (`line 121`). If the user clicks **Deny** (or closes the prompt), `canvas_host` remains persisted in `storage.sync`. Because `js/reminders.js:153` checks `isCanvasHost(location.hostname, canvas_host)`, `reminders.js` stops running on that site while `content.js` never runs there either, and `js/downloader.js:25` treats it as Canvas and attempts `executeScript` (which fails). Also, clearing `canvas_host` (`host === ""`) never revokes previously granted optional host permissions via `permissions.remove`.
  2. `js/background.js:110-116` invokes `syncCanvasScripts()` at top-level startup AND on `permissions.onAdded`, `permissions.onRemoved`, and `storage.onChanged` (without `.catch()`). `syncCanvasScripts()` (`lines 93-108`) is `async` with no lock/mutex and unconditionally calls `unregisterContentScripts` then `registerContentScripts`. Two concurrent triggers (e.g., `storage.onChanged` + `permissions.onAdded` when saving a custom host) can interleave after `unregisterContentScripts` and throw a duplicate-ID error on `registerContentScripts`. Running `syncCanvasScripts()` unconditionally on every event-page wake also violates `DESIGN.md:43` ("do setup checks once per browser session (flag in `storage.session`), not on every wake").
- **Impact:** Denying a host prompt leaves the extension in a split-brain state where reminders silently stop on that host and the downloader errors; rapid background events can fail custom script registration; every background wake unnecessarily tears down and re-registers content scripts.
- **Suggested Fix:**
  - In `popup.js`, only persist `canvas_host` if `browser.permissions.request` resolves `true` (and optionally call `permissions.remove` when clearing/changing the custom host). Note in Firefox, opening a permission prompt can close the popup, so consider requesting from a dedicated tab or persisting a pending flag only if needed, or checking `permissions.contains` on popup open to show accurate status.
  - In `background.js`, serialize `syncCanvasScripts()` behind a promise queue (`syncPromise = syncPromise.then(...)`), check whether `existing[0]?.matches[0] === match` before unregistering/re-registering, and attach `.catch()` on listener invocations.
- **How to Verify:** Type `canvas.unsw.edu.au` in the popup, click Save, and deny the Firefox permission prompt; inspect `storage.sync.get("canvas_host")` and observe `reminders.js` / `downloader.js` behavior on that host. Inspect `background.js:93-116` for missing serialization and unconditional unregister/register.

---

### `[M3]` Reminders fail to update when Cards & Better Todo are off, yet write to `storage.sync` when Reminders is off; cross-tab polling storm

- **Severity:** Medium
- **Category:** Correctness & Bugs
- **Confidence:** High
- **Location:** `js/content.js:21-26`, `js/content.js:90-104`, `js/content.js:1068-1082`, `js/reminders.js:104-106`, `js/reminders.js:154-158`
- **Evidence:**
  1. `js/content.js:26` calls `if (assignments) updateReminders();`, where `assignments` is only created by `getAssignments()` (`line 1069`) if `options.assignments_due === true || options.better_todo === true`. If a user enables **Todo reminders** (`remind: true`) while disabling both **Card assignments** and **Better todo list**, `assignments` stays `null`, so `updateReminders()` never runs and reminders go stale.
  2. Conversely, `updateReminders()` (`lines 90-104`) does not check `if (options.remind !== true) return;`. Even when **Todo reminders** is turned OFF, every Canvas Dashboard load still writes up to 10 days of assignment titles and URLs into `storage.sync` (`insertReminders(list)`).
  3. At `js/content.js:96-98`, if `item.plannable_date` is missing/invalid (`due` is `NaN`), `due < now || due > now + tenDays` evaluates to `false`, pushing `d: NaN` into `reminders` (`line 100`), which `reminders.js:105` then immediately deletes via `storage.sync.set`.
  4. `js/reminders.js:154-158` schedules `setInterval(reminderWatch, 60000)` in **every open non-Canvas HTTPS tab**. When an assignment passes its due timestamp (`r.d < now`), every open tab simultaneously calls `chrome.storage.sync.set({ "reminders": upcoming })` (`line 106`), triggering `storage.onChanged` -> `reminderWatch()` across all tabs.
- **Impact:** Users who turn off dashboard card/todo features silently lose due-date reminders; users who turn off reminders still have assignment data synced; multi-tab browsers perform redundant per-minute storage reads and simultaneous `storage.sync.set` writes on expiration.
- **Suggested Fix:**
  - In `content.js`, guard `updateReminders()` with `if (options.remind !== true) return;` and `!Number.isFinite(due)`, and have `getAssignments()` also fetch if `options.remind === true` (or trigger a lightweight planner fetch when `remind === true`).
  - Move expired-reminder pruning and periodic scheduling to `background.js` (e.g., `alarms` or session-gated check), or prune only in one place (`content.js` / `background.js`) rather than inside every tab's `setInterval`.
- **How to Verify:** Turn off `assignments_due` and `better_todo` while leaving `remind` on, load Canvas Dashboard, and confirm no planner request or `reminders` update occurs. Turn `remind` off with cards on and inspect `storage.sync.get("reminders")` after loading Canvas.

---

### `[M4]` Dashboard observer misses parent-subtree insertions, can disconnect before Notes initialize, and ignores SPA navigation

- **Severity:** Medium
- **Category:** Correctness & Bugs
- **Confidence:** Medium
- **Location:** `js/content.js:4-6`, `js/content.js:116-155`
- **Evidence:**
  1. `checkDashboardReady()` (`lines 120-129`) only reacts when `mutation.target.id === "DashboardCard_Container"` or `mutation.target.id === "right-side"`. If Canvas inserts `#DashboardCard_Container` (with `.ic-DashboardCard` children already attached) or `#right-side` as a single React subtree into `#content` / `#wrapper`, `mutation.target.id` is the parent element, so the observer ignores it.
  2. Look at the disconnect condition (`lines 135-137`):
     ```js
     const cardsDone = options.assignments_due !== true || document.querySelector(".bettercanvas-card-container");
     const todoDone = options.better_todo !== true || document.querySelector(".bettercanvas-todosidebar");
     if (cardsDone && todoDone && document.querySelector(".bettercanvas-dashboard-notes, #DashboardCard_Container")) observer.disconnect();
     ```
     If `options.assignments_due !== true` and `options.dashboard_notes === true`, and `#DashboardCard_Container` exists in the DOM before cards load (so `ready()` at `line 142` skips `loadDashboardNotes()` because `.ic-DashboardCard` isn't present yet), then the moment `#right-side` mutates, `cardsDone` is `true`, `todoDone` is `true`, and `#DashboardCard_Container` matches `querySelector(".bettercanvas-dashboard-notes, #DashboardCard_Container")` — **disconnecting the observer before `loadDashboardNotes()` ever runs**. Conversely, if `options.assignments_due === true` and the user has 0 dashboard cards, `.bettercanvas-card-container` is never created and the observer on `document.documentElement` never disconnects.
  3. `current_page` and `onDashboard` (`lines 5-6`) are `const` values evaluated once at `document_start`, with no `popstate` or `hashchange` listener.
- **Impact:** Dashboard notes or cards can fail to render depending on DOM render timing or option combinations, or the document-wide observer stays attached indefinitely on an empty dashboard.
- **Suggested Fix:** Check `document.getElementById("DashboardCard_Container")` / `document.getElementById("right-side")` directly inside the observer (or inspect `mutation.addedNodes` descendants), require `.bettercanvas-dashboard-notes` specifically when `options.dashboard_notes === true` before disconnecting, and disconnect after a reasonable timeout if the dashboard has 0 cards. Listen for `popstate` if Canvas uses client-side routing. *(Live Canvas DOM timing was not runtime-tested in a browser.)*
- **How to Verify:** Trace `lines 135-154` with `assignments_due: false, dashboard_notes: true, better_todo: true` when `#DashboardCard_Container` is initially empty and `#right-side` mutates first.

---

### `[M5]` Downloader sidebar gets stuck on errors, lacks course-fetch `r.ok` check, and crashes on `%` in filenames

- **Severity:** Medium
- **Category:** Correctness & Bugs
- **Confidence:** High
- **Location:** `js/downloader.js:21-31`, `js/downloader.js:72`, `js/downloader.js:90-92`, `js/downloader.js:99`
- **Evidence:**
  1. `refresh()` (`lines 27-30`) sets `scanning = id;` before `init(tab, id)` resolves and returns early if `scanning === id`. If `init()` fails (e.g., transient network error, `executeScript` denied, or Canvas still logging in) and the user reloads the same Canvas tab (`tabs.onUpdated` fires), `scanning === id` is still `true`, so `refresh()` returns early and never retries. Rapid tab switches can also interleave concurrent `refresh()` calls.
  2. `scanCourse()` (`line 72`) executes `const info = await (await fetch(`${base}/courses/${courseId}`)).json();` without checking `r.ok` (unlike `getAll` on `line 64`).
  3. `withExtension()` (`line 99`) calls `decodeURIComponent(f.filename || "")` without `try/catch`. Any Canvas file whose `f.filename` contains an unencoded `%` (e.g., `100% solution.pdf`) throws `URIError`, aborting the entire course scan (`line 125`).
  4. In the 6-worker file lookup (`lines 90-92`), any non-OK HTTP status (such as `429` rate limit or `401`/`5xx`) or network exception marks the file `{ locked_for_user: true }`, displaying it in the UI as `"locked"`.
- **Impact:** A transient error locks the sidebar in an error state for that course until switching to another course; a single filename containing `%` breaks scanning the entire course; rate-limited files masquerade as locked files.
- **Suggested Fix:** Reset `scanning = null` in `init(...).catch(...)` (or use a request counter/AbortController to drop stale `refresh()` runs); check `r.ok` on the course metadata fetch; wrap `decodeURIComponent` in a safe helper; distinguish `403`/`locked_for_user` from `429`/network failures.
- **How to Verify:** Inspect `js/downloader.js:27-30`, `72`, `90-92`, and `99`. Trigger a failed `init()` and reload the same course tab, or scan a module item whose `f.filename` is `"50%_off.pdf"`.

---

### `[M6]` `STORE-LISTING.md` points Source and Support links to the non-AGPL repository; incomplete AGPL-3.0 file modification notices

- **Severity:** Medium
- **Category:** Manifest / Packaging / AGPL / Docs
- **Confidence:** High
- **Location:** `STORE-LISTING.md:26`, `STORE-LISTING.md:37`, `STORE-LISTING.md:40`, `.git/config:9`, `RELEASES-2026-11-12.md:69-84`, `js/*.js`, `css/*.css`
- **Evidence:**
  - `.git/config:9` shows this repository is `https://github.com/TimWJT/more-settings-for-canvas-agpl.git`.
  - `RELEASES-2026-11-12.md:69-84` explains that `https://github.com/TimWJT/more-settings-for-canvas` now corresponds to the `All Rights Reserved` `1.1.0` rewrite, while *"earlier AGPL versions remain available at `https://github.com/TimWJT/more-settings-for-canvas-agpl`"*.
  - Yet `STORE-LISTING.md:26` and `STORE-LISTING.md:40` in this repo still list `https://github.com/TimWJT/more-settings-for-canvas` as the **Source** and **Support website** for the AGPL-3.0 `1.0.1` package.
  - Additionally, under AGPL-3.0 §5(a), modified source files must carry prominent notices stating that you modified them and giving a relevant date; only `js/content.js:1` has a brief fork comment (without date/author), while `js/popup.js`, `js/reminders.js`, `js/background.js`, `css/content.css`, and `css/popup.css` carry no license or modification header.
- **Impact:** Anyone following `STORE-LISTING.md` for the `1.0.1` AGPL release is directed to the proprietary `1.1.0` repo instead of the corresponding AGPL-3.0 source repository, creating an AMO reviewer / AGPL-3.0 source-offer discrepancy.
- **Suggested Fix:** Update `STORE-LISTING.md:26, 40` to `https://github.com/TimWJT/more-settings-for-canvas-agpl` (or mark this listing archived if superseded by `1.1.0`), and add standard short AGPL-3.0 + modification headers (with author/date) to the modified Better Canvas source files.
- **How to Verify:** Compare `STORE-LISTING.md:26, 40` with `.git/config:9` and `RELEASES-2026-11-12.md:69-84`.

---

### `[L1]` Full-DOM contrast walk exceeds `DESIGN.md` speed budget; dark-mode CSS has syntax errors, dead selectors, and incomplete iframe injection

- **Severity:** Low
- **Category:** Efficiency & Performance *(also Correctness & Maintainability)*
- **Confidence:** High
- **Location:** `js/content.js:589`, `js/content.js:681-807`, `js/content.js:830-861`, `css/content.css:1-17`, `css/content.css:74-81`, `css/popup.css:1, 24-25, 33-37, 43-60`
- **Evidence:**
  1. `contrastPass()` (`js/content.js:684-759`) walks the entire `document.body` calling `getComputedStyle(el)` on every element and child `<svg>` (comment at `line 682`: *"~150 ms on a big modules page"*). While chunked into 8 ms `setTimeout` slices (`runContrastSlice`, `lines 768-778`) to avoid a single long frame freeze, total CPU work far exceeds `DESIGN.md:38-46`'s ~5 ms budget, and `contrastObserver` (`lines 799-803`) re-scans any added DOM subtree (including the extension's own injected to-do/card elements) with no node cap.
  2. `generateDarkModeCSS()` (`js/content.js:589`, 30,300 chars on one line) contains:
     - A stray comma after a rule block: `...todo-details:after{display:none!important},.muted-notice{background-image:none!important}` — `,.muted-notice` is an invalid selector list, causing CSS parsers to discard that rule.
     - A missing dot on `ic-tokeninput-input` (`...,.ic-tokens,ic-tokeninput-input,.ftPBL_cuDj...`).
     - Leftover selectors for removed Better Canvas features (`.hypodivcalc`, `.extension-linkpreview`, `.extension-aldue`, `.bettercanvas-course-credit`, `.bettercanvas-course-percent`, `.bettercanvas-card-grade`, `.bettercanvas-gpa-*`).
  3. `runiframeChecker()` (`js/content.js:830-861`) only inspects `mutation.addedNodes[0]` (`line 847`) when `nodeName == "IFRAME"`, missing `addedNodes[1..]` and any `<iframe>` nested inside a wrapper element, and skips iframes whose `contentDocument.body` isn't loaded yet at insertion time (no `load` event handler). Lines `839` and `853` also toggle `"bettercanvas--darkmode--enabled"` (double dashes) whereas line `604` uses `"bettercanvas-darkmode-enabled"`.
  4. Dead CSS remains in `css/content.css:1-4, 8-17, 74-81` (`.hypodivcalc`, `.hypocalcform`, `.extension-linkpreview`, `.extension-update`, `.extension-skeleton`, unused `@keyframes slide`) and `css/popup.css:1` (duplicate `--inputbg`), `24-25` (`a.option-container`), `33-37` (`h2`, `.tab`, `textarea`), `43-46` (`::-webkit-scrollbar*`, ignored by Firefox), `48-60` (unused `@keyframes like`).
- **Impact:** Extra main-thread CPU work on large Canvas pages; `.muted-notice` dark-mode rule is ignored; dynamically loaded or wrapped Canvas iframes (e.g., TinyMCE/RCE editors) can stay light; dead CSS bloats review surface.
- **Suggested Fix:** Remove dead CSS/selectors, fix `,.muted-notice` and `ic-tokeninput-input`, inspect all added nodes/descendant `iframe`s (plus `load` listener) in `runiframeChecker`, skip `.bettercanvas-*` / `#bettercanvas-reminders` subtrees in `contrastObserver`, and consider moving static dark CSS to a separate `.css` file as suggested in `DESIGN.md` / prior audit.
- **How to Verify:** Search `js/content.js:589` for `},.muted-notice` and `ic-tokeninput-input`; check `js/content.js:847` and `css/content.css:1-17`.

---

### `[L2]` `setAssignmentState` mixes string and numeric `expire` values and crashes if `assignment_states` is undefined; `item.submissions` null safety

- **Severity:** Low
- **Category:** Correctness & Bugs
- **Confidence:** High
- **Location:** `js/content.js:182-197`, `js/content.js:407-408`, `js/content.js:884`
- **Evidence:**
  - `setAssignmentState()` (`line 183-187`) reads `let states = options.assignment_states;` and `let length = JSON.stringify(states).length;`. If `options.assignment_states` is `undefined` (e.g., cleared sync storage), `JSON.stringify(undefined)` returns `undefined`, throwing `TypeError`.
  - When `length > 7400`, line 187 sorts by `(a, b) => states[b].expire - states[a].expire`. `loadBetterTodo` (`lines 512, 518, 522`) stores `expire` as numeric ms (`new Date(item.plannable_date).getTime()`), whereas `createCardAssignment` (`line 884`) stores `expire: assignment.plannable_date` (an ISO date string). Subtracting ISO strings yields `NaN`, corrupting oldest-entry eviction.
  - At `js/content.js:407-408`, `item.submissions.submitted` assumes `item.submissions` is never `null` or `undefined` (safe only when Canvas returns `{submitted:...}` or boolean `false`, crashes on `null`/`undefined`).
- **Impact:** Storage-cap eviction evicts arbitrary states instead of the oldest when card assignments are crossed off; missing `assignment_states` or `item.submissions` crashes card/todo interactions.
- **Suggested Fix:** Default `let states = options.assignment_states || {};`, store `new Date(assignment.plannable_date).getTime()` in `createCardAssignment`, coerce `Number(states[x]?.expire) || 0` during sort, and use `item.submissions?.submitted === true`.
- **How to Verify:** Read `js/content.js:183-195, 407-408, 884`.

---

### `[L3]` Remaining accessibility, keyboard, and HTML validity gaps in Popup, Downloader, and Injected Canvas UI

- **Severity:** Low
- **Category:** Accessibility & UX / `DESIGN.md`
- **Confidence:** High
- **Location:** `html/popup.html:29-34, 56-59, 101-104, 135, 138`, `css/popup.css:20-21`, `html/downloader.html:10, 16-18`, `js/content.js:269, 279, 285, 416, 428, 437, 498, 872, 881`
- **Evidence:**
  1. **Popup (`html/popup.html`, `css/popup.css`):**
     - `#numAssignmentsSlider` (`line 58`) and `#numTodoItemsSlider` (`line 103`) have no `<label>` or `aria-label`.
     - Clicking `.option-name` (`<span>`, e.g., `"Dark mode"`) does not toggle the switch; only clicking the `40×22px` `.slider` box does.
     - `#host_status` (`line 135`) lacks `aria-live="polite"`.
     - `css/popup.css:20-21` styles `::-webkit-slider-thumb` but omits `::-moz-range-thumb`, leaving native unstyled range thumbs in Firefox.
     - Credit link (`line 138`) uses `target="_blank"` without `rel="noopener noreferrer"`.
  2. **Canvas injected UI (`js/content.js`):**
     - `loadBetterTodo` (`lines 416, 428`) nests `<a class="bettercanvas-todoitem-title">` inside `<a class="bettercanvas-todo-item">`, which is invalid HTML.
     - `.bettercanvas-todo-actions-btn` (`line 416`, `498`) is an icon-only `<button>` with no `aria-label` and no `type="button"`.
     - `headerText` ("To Do"/"Done" toggle, `lines 279, 285`) and `assignmentDueAt` (`lines 872, 881`, `mouseup` only) are `<span>`s rather than `<button type="button">`s, making them unreachable by keyboard.
     - `hover_preview` (`line 437`) only triggers on `mouseover`/`mouseleave`, not keyboard focus, and `left: -400px` (`css/content.css:55`) breaks when `#right-side` stacks on narrow screens.
     - `#bettercanvas-custom-*` inputs (`line 269`) lack `<label>` / `aria-label`.
  3. **Downloader (`html/downloader.html`):**
     - `#back` (`line 10`) has visible text `"←"` and `title` without `aria-label` (though hidden in sidebar mode); toolbar buttons (`lines 16-18`) lack `type="button"`; `css/downloader.css` has no `:focus-visible` styles.
- **Impact:** Screen reader users miss slider names, to-do actions button purpose, and host validation messages; keyboard users cannot toggle "To Do"/"Done", cross off card assignments, or trigger hover previews.
- **Suggested Fix:** Add `aria-label` / `<label>` to all sliders, custom inputs, and icon buttons; replace clickable `<span>`s with `<button type="button">`; remove nested `<a>` inside `<a>`; add `::-moz-range-thumb` in `css/popup.css`; add `aria-live="polite"` on `#host_status`.
- **How to Verify:** Tab through the popup and Canvas Dashboard to-do list with Keyboard/Accessibility Inspector; inspect `html/popup.html:56-59, 101-104` and `js/content.js:416, 428, 498`.

---

### `[L4]` Host/port normalization, fallback defaults, course-ID collisions across hosts, and `notes` height collapse

- **Severity:** Low
- **Category:** Correctness & Bugs
- **Confidence:** Medium
- **Location:** `js/popup.js:36-50, 64, 109`, `js/background.js:60, 74, 97`, `js/reminders.js:5`, `js/downloader.js:25, 52`, `js/content.js:1014`
- **Evidence:**
  1. `js/popup.js:109` changed the host regex to `/^[a-z0-9.-]+\.[a-z]{2,}$/` (rejecting ports and `localhost`, while still accepting invalid strings like `..com` or `-a.com`). Meanwhile, `js/background.js:60`, `js/popup.js:64`, and `js/reminders.js:5` still do `canvasHost.split(":")[0]`, whereas `js/downloader.js:25` (`m[1] === canvas_host`) and `js/background.js:97` do not strip ports.
  2. `js/popup.js:6-51` does not merge defaults if `storage.sync` keys are `undefined` (e.g., after storage reset), displaying all switches off and blank slider value labels (`el.value = undefined`).
  3. `js/downloader.js:27, 52` keys `scanning` and `done_<courseId>` solely by numeric `courseId` without the Canvas host, so switching between two Canvas domains that happen to share a course ID skips re-scanning and collides on `done_<courseId>`.
  4. `js/content.js:1014` sets `notes.style.height = notes.scrollHeight + 5 + "px"`; if `#DashboardCard_Container` is hidden/unlaid-out when `loadDashboardNotes()` runs, `scrollHeight` is `0`, collapsing the textarea to `5px`.
  5. *(Unverified live Canvas behavior)* `js/background.js:74` rejects any `f.url` whose hostname is not Canvas. If any Canvas deployment returns a direct pre-signed CDN/S3 URL in the Files API `url` field rather than a Canvas redirect URL, downloads will fail; this was not runtime-tested against live Canvas.
- **Impact:** Edge-case host validation quirks, collapsed notes textarea if initialized hidden, and cross-host `courseId` collisions in the downloader.
- **Suggested Fix:** Normalize `canvas_host` uniformly (or parse with `new URL("https://" + text)` and reject invalid labels/dots), apply defaults in `popup.js`, include `url.hostname` in `done_<host>_<courseId>` / `scanning`, and only set `notes.style.height` when `notes.scrollHeight > 0` (with CSS `min-height`).
- **How to Verify:** Inspect `js/popup.js:44-45, 109`, `js/downloader.js:25-27, 52`, and `js/content.js:1014`.

---

### `[L5]` `DESIGN.md` compliance gaps: power button requires reload on Canvas; popup & downloader styling divergence

- **Severity:** Low
- **Category:** Accessibility & UX / `DESIGN.md`
- **Confidence:** High
- **Location:** `js/content.js:34-35`, `html/popup.html:12-26`, `css/popup.css`, `css/downloader.css`
- **Evidence:**
  - `DESIGN.md:88-94` states: *"turning it off/on saves at once and changes open pages straight away where it can, but never reloads pages. Only when something can't change without a reload (e.g. set at page load) does the card add 'Reload to finish turning it off.' ... Don't ask for a reload when the page already changed."*
  - In `js/content.js:35`, `if (changes.enabled || options.enabled === false) return;` ignores `enabled` changes completely, forcing a manual page reload even though `dark_mode` (`toggleDarkMode` + `stopContrastFix`), `#bettercanvas-aesthetics`, `html.msfc-on`, and `hideReminderBox()` can all be toggled live without reloading.
  - Popup look (`DESIGN.md:9-15`): lacks a header gradient wash, subtitle under `"Canvas Settings"`, tabs, and short hint text under switches (this is the pre-rewrite `1.0.1` Better Canvas layout; `RELEASES-2026-11-12.md` notes the `1.1.0` rewrite added tabs). `css/downloader.css` uses a light/dark `#ffffff` / `#1f2125` + `#b5232f` red palette rather than the `#161616` + `#8dd28d` theme.
- **Impact:** Toggling the power button does not immediately restore dark/aesthetic styles on open Canvas tabs, unlike `reminders.js` on other sites.
- **Suggested Fix:** In `content.js:applyOptionsChanges`, handle `changes.enabled` by toggling `html.msfc-on`, `toggleDarkMode()`, `applyAestheticChanges()`, and `hideReminderBox()` immediately (still offering Reload in the popup only when dashboard DOM features were injected).
- **How to Verify:** Open Canvas with dark mode on, toggle the popup power button off, and observe Canvas stays dark until Reload is clicked.

---

### `[I1]` No automated tests or lint/packaging scripts

- **Severity:** Info
- **Category:** Testing & Tooling
- **Confidence:** High
- **Location:** Repository root (`more-settings-for-canvas-agpl/`)
- **Evidence:** No `package.json`, no test files (`*test*`), and no `tools/` directory exist in this repository (unlike sibling extensions described in `DESIGN.md:32-57`).
- **Impact:** Regressions in host matching, custom to-do validation, hover previews, and downloader error recovery have no automated coverage.
- **Suggested Fix:** If maintaining this branch, add lightweight unit tests (or a headless Firefox Selenium harness following `DESIGN.md:50-57`) for `cleanHost`, `getData`, `withExtension`, `setAssignmentState`, and `queueDownloads`.
- **How to Verify:** Inspect directory listing of the repository root.

---

### `[I2]` Firefox-only MV3 manifest and WebExtension APIs

- **Severity:** Info
- **Category:** Manifest / Build
- **Confidence:** High
- **Location:** `manifest.json:15-19, 55-65, 70-75`, `js/popup.js:94, 121`
- **Evidence:** Uses `background.scripts`, `sidebar_action`, `browser_specific_settings.gecko` (`strict_min_version: "128.0"`), `browser.sidebarAction.open()`, `browser.permissions.request()`, and promise-returning `runtime.onMessage` (`js/background.js:53-57`). Intended exclusively for Firefox (`README.md:3`).
- **Impact:** Will not load in Chrome MV3 (expected by design).
- **Suggested Fix:** None required; keep `README.md` clearly scoped to Firefox.
- **How to Verify:** Read `manifest.json:15-19, 55-75` and `js/popup.js:94`.

---

### `[I3]` Older `1.0.0` zip and preview image remain in `web-ext-artifacts/`

- **Severity:** Info
- **Category:** Packaging
- **Confidence:** High
- **Location:** `web-ext-artifacts/`
- **Evidence:** `web-ext-artifacts/` contains `more_settings_for_canvas-1.0.1.zip` (57,148 B, 2026-11-12), `more_settings_for_canvas-1.0.0.zip` (56,187 B, 2026-11-09), and `power-pill-preview.png` (118,184 B, 2026-11-09). `web-ext-artifacts/` is listed in `.gitignore`.
- **Impact:** Benign local build artifacts; does not affect the `1.0.1` package.
- **Suggested Fix:** Optionally prune `1.0.0` zip and `power-pill-preview.png` if no longer needed.
- **How to Verify:** List `web-ext-artifacts/`.

---

## Prior Audit Comparison (`AUDIT-REPORT.md` from 2026-11-12, v1.0.0)

| Prior ID | Summary (v1.0.0) | Status in v1.0.1 | Verification Notes |
| --- | --- | --- | --- |
| `[H1]` | Reminders written to open page DOM on `https://*/*` | **Fixed** | `js/reminders.js:79` now uses `attachShadow({ mode: "closed" })`; `css/reminders.css` removed and inlined inside shadow root. |
| `[M1]` | Downloader ran in `world: "MAIN"`; background accepted any URL/sender | **Fixed** | `js/downloader.js:44` uses `world: "ISOLATED"`; `js/background.js:55, 74-75` checks `sender.url`, `https:`, Canvas host, and filename parts. |
| `[M2]` | Dashboard setup missed existing nodes / SPA nav / `#right-side` wipe | **Partially Fixed** | Added `ready()` (`content.js:141-154`), regex `/\/courses\/(\d+)/` (`line 935`), and `child.hidden = true` (`line 348`). Observer target check, disconnect condition, and one-shot `onDashboard` remain (`[M4]`). |
| `[M3]` | `getData` ignored HTTP status and pagination; unhandled rejections | **Fixed** | `getData` (`content.js:1085-1097`) checks `response.ok` and paginates `Link: rel="next"`; `getAssignments` and `loadCardAssignments` catch errors. Adjacent `downloader.js:72` & `hover_preview` gaps filed in `[M1]`/`[M5]`. |
| `[M4]` | Popup switches mouse-only and shared duplicate `id="off"`/`"on"` | **Fixed** | Duplicate IDs removed (`0` duplicates); `.slider` has `role="switch"`, `tabIndex=0`, `aria-label`, `aria-checked`, `keydown`; `:focus-visible` added (`popup.css:103`). Minor slider label gaps remain (`[L3]`). |
| `[L1]` | All-tabs 60s reminder poll + un-disconnected observer + 30KB CSS + full contrast pass | **Partially Fixed** | Dashboard observer now disconnects (`content.js:137`) and `reminders.js:109-110` skips unchanged DOM rebuilds; 60s per-tab `setInterval`, 30KB CSS string, and full-DOM `contrastPass` remain (`[M3]`, `[L1]`). |
| `[L2]` | Dark-mode CSS used undefined `--bcbuttons` | **Fixed** | All 3 rules on `js/content.js:589` now fall back via `var(--bcbuttons,var(--bcbackground-2))`. |
| `[L3]` | Downloader marked failed files as downloaded; no `try/catch` on `sendMessage` | **Fixed** | `js/background.js:70, 78, 86` returns `done: ok`; `js/downloader.js:236-244` catches errors and marks only `res.done`. |
| `[L4]` | `storage.sync` stores coursework/notes while listing omitted it | **Fixed (Doc Updated)** | `STORE-LISTING.md:28, 43` now explicitly states settings, notes, and upcoming assignment titles are stored in Firefox (Sync) storage. |
| `[L5]` | Injected reminder/todo/notes controls inaccessible | **Partially Fixed** | Reminder dismiss has `aria-label`, `prefers-reduced-motion` added, todo Remove/Cross off are `<button type="button">`, notes textarea has `aria-label`. Actions `...` button, `To Do`/`Done` span, card `Due` span, nested `<a>`, and custom inputs remain (`[L3]`). |
| `[L6]` | Host with port compared inconsistently | **Partially Fixed** | `js/popup.js:109` disallowed ports in new inputs, though `split(":")` remains in 3 files while omitted in `downloader.js:25` and `background.js:97` (`[L4]`). |
| `[N1]` | No automated tests | **Still Open** | Filed as `[I1]`. |
| `[N2]` | Manifest is Firefox-only MV3 | **Still Open (By Design)** | Filed as `[I2]`. |
| `[N3]` | Dead Better Canvas CSS left in `popup.css`, `content.css`, `content.js` | **Partially Fixed** | `popup.css` trimmed from 15,298 B to 6,278 B; dead classes remain in `content.css` and `content.js:589` (`[L1]`). |

---

## Packaging & Artifact Sync Check

| Artifact / File | Result | Details |
| --- | --- | --- |
| `manifest.json` vs `more_settings_for_canvas-1.0.1.zip` | **In Sync** | Both are version `1.0.1`. SHA-256 hashes of all 13 files in the zip (`manifest.json`, `icon.svg`, `LICENSE`, `css/*`, `html/*`, `js/*`) match the working tree 100%. |
| Excluded working-tree files | **Clean** | `.gitignore`, `AUDIT-REPORT.md`, `README.md`, and `STORE-LISTING.md` are excluded from the zip as expected. |
| `LICENSE` | **Valid** | Full AGPL-3.0 text (661 lines, 34,523 B) present in root and zip. |
| `README.md` | **Accurate** | Accurately describes `1.0.1` features, `Better Canvas 5.12.0` fork status, AGPL-3.0, Firefox 128+ requirement, and storage behavior. |
| `STORE-LISTING.md` | **Out of Sync (`[M6]`)** | Reviewer notes (lines 46–50) and privacy notes (lines 28, 43) match `1.0.1`, **but Source and Support URLs (lines 26, 40) point to `TimWJT/more-settings-for-canvas` instead of `TimWJT/more-settings-for-canvas-agpl`.** |

---

## Test & Tooling Assessment

- **Current Coverage:** **0% automated coverage.** No unit tests, integration tests, linter config, or `web-ext` / Selenium scripts exist in this folder.
- **Highest-Risk Untested Paths:**
  - `js/content.js`: `createTodoCreateBtn` (empty course/fields), `hover_preview` (quiz/discussion/null description), `clickOutActions` (SVG clicks), `checkDashboardReady` (observer disconnect timing), `setAssignmentState` (string vs numeric `expire`).
  - `js/downloader.js`: `scanCourse` with `%` in filename and non-OK responses; `refresh` retry after error.
  - `js/background.js`: concurrent `syncCanvasScripts()` calls and denied optional host permission flows.

---

## Prioritized Action Plan

*(Note: per `RELEASES-2026-11-12.md`, `1.1.0` in `more-settings-for-canvas` supersedes this AGPL fork on AMO. Apply these if releasing `1.0.2` or maintaining `more-settings-for-canvas-agpl`.)*

### Quick Wins (Small, Low-Risk Fixes)
1. **Fix `STORE-LISTING.md:26, 40` (`[M6]`):** Point Source and Support URLs to `https://github.com/TimWJT/more-settings-for-canvas-agpl` (and add AGPL-3.0 + modification headers to modified JS/CSS files).
2. **Fix immediate `TypeError` crashes in `js/content.js` (`[M1]`, `[L2]`):**
   - Validate course/title/date/time in `createTodoCreateBtn`.
   - Fix `clickOutActions` (`e.target.closest?.('[class*="bettercanvas"]')`).
   - Guard `hover_preview` (`try/catch`, `(description || "").replace(...)`, handle quiz/discussion, break single-item fetch loop, re-check hover state after `await`).
   - Fix `options.assignment_states || {}` and `item.submissions?.submitted === true`, and store numeric ms for `expire` in `createCardAssignment`.
3. **Fix `js/downloader.js` scan & retry bugs (`[M5]`):** Reset `scanning = null` on `init` error, check `r.ok` on course fetch, wrap `decodeURIComponent` in `try/catch`.
4. **Fix dark-mode CSS syntax error (`[L1]`):** Remove the stray comma before `.muted-notice` and add `.` to `ic-tokeninput-input` in `js/content.js:589`.
5. **Fix popup/content accessibility quick wins (`[L3]`):** Add `aria-label` to `#numAssignmentsSlider`, `#numTodoItemsSlider`, and `.bettercanvas-todo-actions-btn`; add `::-moz-range-thumb` in `css/popup.css`; add `aria-live="polite"` to `#host_status`; remove nested `<a>` inside `<a>` in `loadBetterTodo`.

### Deeper Refactors (If Continuing Active Development of This Codebase)
1. **Fix `canvas_host` permission flow & `syncCanvasScripts` locking (`[M2]`):** Only save `canvas_host` after `permissions.request` succeeds, remove unused optional permissions when cleared, serialize `syncCanvasScripts()`, and avoid re-registering on every wake (`storage.session` / match equality check).
2. **Centralize reminders scheduling & fix `updateReminders` gating (`[M3]`):** Move periodic reminder pruning to `background.js` (or single-source pruning) instead of 60s `setInterval` in every open HTTPS tab, gate `updateReminders()` on `options.remind === true`, and fetch planner items even when cards/todo are off.
3. **Live `enabled` toggle & `DESIGN.md` alignment (`[L5]`, `[M4]`):** Handle `changes.enabled` in `content.js` for live-toggleable features (dark mode, aesthetic CSS, reminders), harden `checkDashboardReady` against subtree insertions and premature disconnect, and clean out dead Better Canvas CSS (`css/content.css`, `js/content.js:589`).
4. **Add automated tests (`[I1]`):** Add unit tests for `content.js` / `downloader.js` / `background.js` pure logic and a headless Firefox Selenium smoke test per `DESIGN.md:50-57`.
