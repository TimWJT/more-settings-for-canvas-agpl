# Audit report: more-settings-for-canvas

- Auditor: Grok 4.7
- Date: Thursday 12 November 2026
- Time: 2:37 AM Australia/Sydney (UTC+11)
- Kind: read-only code audit. No application code was changed.
- Scope: Manifest V3 Firefox extension at `Browser Extensions/more-settings-for-canvas`. Reviewed `manifest.json`, `js/background.js`, `js/content.js`, `js/reminders.js`, `js/downloader.js`, `js/popup.js`, `html/popup.html`, `html/downloader.html`, `css/content.css`, `css/reminders.css`, `css/popup.css`, `css/downloader.css`, `icon.svg`, `README.md`, `STORE-LISTING.md`, `LICENSE`, `.gitignore`. Noted that `.git/` and `web-ext-artifacts/` exist; did not read git history or the zip.
- Method: Read the source and searched it for `eval`, `new Function`, `innerHTML`, `insertAdjacentHTML`, `document.write`, `postMessage`, `onMessage`, `executeScript`, `fetch`, `MutationObserver`, and `setInterval`. Did not install the extension, start a browser, run `npm`, or run `web-ext`. Line numbers refer to the files as read on 2026-11-12.

## Summary

The extension does not phone home, has no remote script loading, and the `innerHTML` sinks that were checked are static markup. The serious privacy issue is elsewhere: with reminders left at their default of on, assignment titles and Canvas links are copied into the DOM of every HTTPS page, where that page's script can read them and rewrite the links. Host permissions are narrower than the content-script matches and match the Canvas API use. The downloader injects its scan into the page's own JavaScript world and the background download handler will fetch whatever URL that scan returns. Dashboard features depend on Canvas class names and on a one-shot URL check at `document_start`.

## Finding counts

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 1 |
| Medium | 4 |
| Low | 6 |
| Note | 3 |

Critical = script injection or credential/data theft in normal use. High = serious security or privacy with a plausible path. Medium = real bug or hardening gap. Low = limited impact. Note = observation.

## Findings

### [H1] Due-soon reminders are written into every HTTPS page's DOM

- Severity: High
- Category: Privacy
- Confidence: High
- Location: `manifest.json:37-50`, `js/reminders.js:40-53`, `js/reminders.js:56-75`, `js/reminders.js:110-119`, `js/content.js:90-102`, `js/background.js:34`
- Evidence: The second content script matches `https://*/*` (excluding the two built-in Canvas hosts) and injects only `js/reminders.js`. `reminderWatch` creates `#bettercanvas-reminders` with `makeElement`, which does `document.createElement` and `location.appendChild` onto `document.body` (`js/reminders.js:63`, `js/reminders.js:77-83`). There is no shadow root. Each reminder's title is set with `textContent: reminder.t` and the link with `href: reminder.h` (`js/reminders.js:45-47`). Those values are stored from the Canvas planner: `content.js:100` pushes `{ t: item.plannable.title, h: domain + item.html_url, ... }` and `insertReminders` writes the array to `storage.sync` (`js/reminders.js:16-29`). Default `remind` is `true` (`js/background.js:34`). On non-Canvas pages the script calls `reminderWatch` after 2 seconds and then every 60 seconds (`js/reminders.js:114-115`). A matching item is shown when it has never been hidden and is due inside `1000 * 60 * 60 * 6 * 50` ms (12.5 days) (`js/reminders.js:66-72`). `updateReminders` keeps items due within 10 days (`js/content.js:91-98`).
- Impact: Any script on a site the user visits can read `#bettercanvas-reminders` and see assignment titles, relative due text, and the Canvas URL (origin plus path, which includes course and assignment ids). The same script can replace the anchor's `href` before a click. Cookies and tokens are not put in that DOM. The broad match is also the kind of content-script scope AMO reviews closely; `STORE-LISTING.md:48` describes this script accurately as not making requests, and it does not, but the listing does not mention that the reminder text is readable by the page.
- Suggested direction: Show reminders from the background (notifications or an extension page) so the title and URL never enter the page DOM. That would also remove the need for an all-sites content script. A closed shadow root on the page is weaker, because it is not a security boundary.
- Verify: Confirm `manifest.json` lines 37-50 and that `makeElement` appends to `document.body`. Search `js/reminders.js` for `attachShadow` (absent). With reminders populated, open any HTTPS page and in the page console (not the content-script console) read `document.querySelector("#bettercanvas-reminders").innerText` and the anchor `href`.

### [M1] Course-file scan runs in the page world, and the download handler accepts any URL

- Severity: Medium
- Category: Security
- Confidence: High
- Location: `js/downloader.js:42-47`, `js/downloader.js:58-70`, `js/downloader.js:226-235`, `js/background.js:52-64`
- Evidence: `init` calls `scripting.executeScript` with `world: "MAIN"` and `func: scanCourse`. `scanCourse` uses the page's `fetch`, follows whatever URL is in the `Link` header (`js/downloader.js:66-67`), and returns `url: f.url` from the file JSON (`js/downloader.js:118`). `download` sends those URLs in `{ type: "download", files }` (`js/downloader.js:230-235`). `background.js` registers `onMessage` as `(msg) => { if (msg.type !== "download") return; return queueDownloads(msg); }`. `queueDownloads` calls `chrome.downloads.download({ url: f.url, filename: f.filename, saveAs: false })` with no `sender` argument, no check that `sender.url` is the extension page, and no check that `f.url` is `https` or on the Canvas host. `js/reminders.js` never calls `sendMessage`. No `externally_connectable` entry exists, so a web page cannot call `runtime.sendMessage` directly. The reachable path is the page hooking `fetch` before `scanCourse` runs, then the user clicking Download.
- Impact: Institution JavaScript, or any XSS on a page whose URL matches `/courses/<id>` on an allowed Canvas host, can change the file list the sidebar displays and the URLs that are saved. The `downloads` permission is not limited to `host_permissions`. A spoofed URL on `*.instructure.com` or `canvas.sydney.edu.au` is a host this extension is allowed to request; cookie attachment was not runtime-tested. A random HTTPS page cannot send this message today, because the only sender in the source is `html/downloader.html`'s script. `saveAs: false` means a successful call saves without a Save dialog (`js/background.js:64`).
- Suggested direction: Run the Canvas API fetches from the extension (the host permission already covers them) or in the isolated world, and pass back only ids and names. In `queueDownloads`, require an extension-page `sender.url` and allow only `https` URLs on the active tab's host (plus the file hosts you explicitly decide to trust).
- Verify: Read `world: "MAIN"` at `js/downloader.js:44` and the listener at `js/background.js:52-55`. Confirm there is no `sender` use in `js/background.js`. Confirm `js/reminders.js` has no `sendMessage`.

### [M2] Dashboard features are tied to the URL at injection and to Canvas nodes that may already exist

- Severity: Medium
- Category: Correctness
- Confidence: Medium
- Location: `js/content.js:4-6`, `js/content.js:117-133`, `js/content.js:315-329`, `js/content.js:907-914`
- Evidence: `current_page` and `onDashboard` are set once from `window.location.pathname` at load (`js/content.js:5-6`). Nothing listens for `popstate`, `hashchange`, or a Canvas navigation event. `checkDashboardReady` only creates a `MutationObserver`; it never looks for `#DashboardCard_Container` or `#right-side` that are already in the tree. The storage callback is asynchronous (`js/content.js:15-25`), so those nodes can exist before the observer is attached. `setupBetterTodo` does `list.textContent = ""` on `#right-side` and puts back only `.events_list.recent_feedback` (`js/content.js:323-329`). Card matching uses `link.href.split("courses/")[1]` as the whole remainder of the URL (`js/content.js:911`), while planner items are keyed by `item.course_id` (`js/content.js:883-886`). A link such as `.../courses/123/` or `.../courses/123/home` would not equal the key `"123"`.
- Impact: If this Canvas build navigates from the dashboard to a course without a new document, `onDashboard` stays as it was on the first URL, so dashboard setup either keeps running or never starts. If the observer attaches after the dashboard markup is already present and those nodes are not mutated again, card assignments, the to-do replacement, and notes never initialize. Replacing `#right-side` drops every sidebar block other than the feedback node, and it drops that too if Canvas renames the class. This was not checked against a live Canvas DOM, so whether today's markup still uses these ids is unverified; the code's dependence on them is verified.
- Suggested direction: Re-read `location.pathname` on Canvas's navigation events, and on startup query the nodes once before observing. Parse the course id with a pattern that accepts only the digits after `/courses/`. Avoid clearing `#right-side` until the expected children are found.
- Verify: Confirm there is no `popstate` listener in `js/content.js`. Confirm `checkDashboardReady` has no `getElementById` before `observe`. Load the dashboard with a slow `storage.sync.get` and see whether `.bettercanvas-card-container` is created if the cards were already in the DOM. Compare `ic-DashboardCard__link` `href` values with the split at line 911.

### [M3] Planner and course fetches ignore HTTP status and do not follow pages

- Severity: Medium
- Category: Reliability
- Confidence: High
- Location: `js/content.js:137-141`, `js/content.js:1039-1050`, `js/content.js:361`, `js/content.js:871`
- Evidence: `getData` always `return response.json()` and never checks `response.ok` or the `Link` header. `getAssignments` requests one URL with `per_page=75` (`js/content.js:1043`). `getCards` requests `per_page=100` (`js/content.js:140`) and then keeps 25 courses. `loadBetterTodo` wraps the setup in `try/catch` (`js/content.js:342` and `js/content.js:555-557`) but the `assignments.then(...)` callback at line 361 is outside that catch. `preloadAssignmentEls` (`js/content.js:871`) and `updateReminders` (`js/content.js:94`) also use `.then` with no `.catch`. `getCards` does `try/catch` the awaits (`js/content.js:138-154`). The downloader's `getAll` does check `r.ok` and follow `rel="next"` (`js/downloader.js:60-69`); `content.js` does not.
- Impact: A 401 or 403 JSON body becomes the "assignment list". Calling `.forEach` on that object rejects the promise with no handler, and the to-do skeleton rows from `js/content.js:295-297` stay in place. A non-JSON error page rejects `response.json()` the same way. More than 75 planner items in the requested window, or courses that are not on the first page of 100, are never shown. `getCards` failing is logged and skipped.
- Suggested direction: Share the downloader's `getAll` pattern (status check plus `Link`) and add `.catch` on `assignments` so the UI can show a failure instead of skeletons.
- Verify: Read `getData` at lines 1048-1050. Confirm the `.then` at line 361 is not inside the `catch` that starts at 342. Temporarily point the planner URL at a 401 and confirm an unhandled rejection and leftover `.bettercanvas-todo-item-loader` nodes.

### [M4] Popup feature switches are mouse-only and share ids

- Severity: Medium
- Category: Accessibility
- Confidence: High
- Location: `html/popup.html:30-31`, `css/popup.css:7`, `js/popup.js:8-22`, `css/popup.css:23`
- Evidence: Every feature row repeats `id="off"` and `id="on"` (lines 30-31, 38-39, 64-65, 75-76, 109-110, 115-116, 121-122). `css/popup.css:7` is `.option input{display:none;}`. The only listener is `el.querySelector(".slider").addEventListener("mouseup", ...)` (`js/popup.js:18-21`). The slider is a `div` with no `role`, `tabindex`, or keyboard listener. The visible name is a `span`, not a `label`. `display: none` removes the radios from the accessibility tree. Range inputs clear the focus ring (`css/popup.css:23`, `outline: none`) and still have no `:focus-visible` replacement. The power control is a real `button` with `role="switch"`, `aria-checked`, and `:focus-visible` (`html/popup.html:15-16`, `css/popup.css:203`).
- Impact: Keyboard and screen-reader users cannot operate Dark mode, card assignments, reminders, the to-do list, notes, condensed cards, or hide feedback. Pointer users can. Duplicate ids make the document invalid; `popup.js` happens to work because it uses `querySelector` on each row rather than `getElementById("on")`.
- Suggested direction: Use one `button` or checkbox per setting, with a unique id, a `label`, and `aria-checked`, and restore `:focus-visible` on the range inputs.
- Verify: Open the popup and press Tab. The power button and the checkboxes/ranges receive focus; the green/grey sliders do not, and Enter/Space does not toggle them. Search `html/popup.html` for `id="on"` and count the matches.

### [L1] Reminders poll every open HTTPS tab, and dark mode walks the whole Canvas document

- Severity: Low
- Category: Performance
- Confidence: High
- Location: `js/reminders.js:114-115`, `js/content.js:133`, `js/content.js:565-578`, `js/content.js:770-779`
- Evidence: Each top-level HTTPS tab that is not classified as Canvas starts `setInterval(reminderWatch, 60000)` (`js/reminders.js:110-115`). `reminderWatch` reads `storage.sync` and rebuilds the reminder node. On the dashboard, `checkDashboardReady` observes `document.documentElement` with `subtree: true` and never keeps the observer to disconnect it (`js/content.js:133`). `generateDarkModeCSS` builds a 30234-character stylesheet (measured from line 565) and `toggleDarkMode` assigns it to a style element (`js/content.js:578`). Dark mode defaults to on (`js/background.js:8`). `startContrastFix` then observes `document.body` for the whole subtree and reads computed style in slices (`js/content.js:770-779`). That observer is disconnected in `stopContrastFix` (`js/content.js:785-787`). The dashboard observer is not.
- Impact: Cost scales with open HTTPS tabs (one storage read and DOM rebuild per minute per tab) and, on Canvas, with a large CSS parse plus a full-tree style pass. The author already sliced the contrast work (`js/content.js:737-753`). This is extra work, not a leak across navigations, except on a single-page session where the dashboard observer lives until the document is destroyed.
- Suggested direction: Drive reminders from one background timer. Disconnect the dashboard observer after the sidebar and cards have been set up. Keep the dark stylesheet in a file instead of rebuilding a 30KB string.
- Verify: In `js/reminders.js`, confirm `setInterval` is inside the `!isCanvasHost` branch. Confirm the observer at `content.js:133` is not assigned to a variable. Measure line 565 (30234 characters in this tree).

### [L2] Dark-mode CSS uses `--bcbuttons`, which is never defined

- Severity: Low
- Category: Correctness
- Confidence: High
- Location: `js/content.js:565`, `js/background.js:8-17`
- Evidence: The stylesheet on line 565 contains the variable `--bcbuttons` three times (`background:var(--bcbuttons)!important` and `background-color:var(--bcbuttons)!important`). `defaults.dark_preset` defines `background-0`, `background-1`, `background-2`, `borders`, `text-0`, `text-1`, `text-2`, `links`, `sidebar`, and `sidebar-text` only. `generateDarkModeCSS` copies those keys to `--bc<key>` (`js/content.js:567-570`). Nothing writes `--bcbuttons`.
- Impact: Declarations whose only value is `var(--bcbuttons)` are invalid at computed-value time and do not paint. Other dark-mode rules still apply. This is a leftover from the Better Canvas theme, visible as unchanged surfaces rather than a security issue.
- Suggested direction: Define `buttons` in `dark_preset`, or delete the three `--bcbuttons` declarations.
- Verify: Search `js/content.js` line 565 for `--bcbuttons` and confirm `js/background.js` `dark_preset` has no `buttons` key.

### [L3] The sidebar marks every chosen file as already downloaded

- Severity: Low
- Category: Reliability
- Confidence: High
- Location: `js/downloader.js:226-241`, `js/background.js:62-70`
- Evidence: After `sendMessage`, `download` runs `sel.forEach(({ f }) => done.add(f.id))` for every selected file, then paints a checkmark whenever `done.has(f.id)`. `queueDownloads` only `done.add(f.id)` inside the `try` after `downloads.download` resolves, and returns the failures separately. `refresh` returns immediately when the course id has not changed (`js/downloader.js:27`), so it does not reload `done_<courseId>` from `storage.local`. `download` has no `try/catch` around `sendMessage`. The button is set disabled before the await (`js/downloader.js:228`).
- Impact: A file that failed still shows "Downloaded before" and is skipped by "Only new" until the sidebar loads a different course and comes back. If the message fails, the exception skips the status text and the Download button stays disabled.
- Suggested direction: Add to the in-memory `done` set only ids that are not in `res.failed`, and wrap `sendMessage` so the button is re-enabled and `res` is checked before use.
- Verify: Read lines 236-241 and compare with `background.js:65-69`. Fail one `downloads.download` call and see the checkmark on that row without a course change.

### [L4] Coursework and notes are stored in `storage.sync` while the listing says nothing is collected

- Severity: Low
- Category: Privacy
- Confidence: Medium
- Location: `js/content.js:100`, `js/content.js:151`, `js/content.js:963`, `js/reminders.js:29`, `manifest.json:63-66`, `STORE-LISTING.md:27`, `STORE-LISTING.md:42-43`
- Evidence: `storage.sync` receives planner reminder objects (title, due time, absolute URL) via `insertReminders`, up to 25 `{ course_code, color }` entries from `getCards` (`js/content.js:144-151`), and the dashboard notes string (`js/content.js:960-964`). File ids already downloaded use `storage.local` (`js/background.js:58-72`), not sync. The manifest declares `data_collection_permissions.required: ["none"]`. The listing says "No data collected. Only talks to your own Canvas site." and says to leave the privacy-policy box unticked (`STORE-LISTING.md:42-43`). No code posts data to a developer server. Searched `js/` for `http://` and `https://` endpoints; the only network targets built in code are the page's Canvas origin and URLs later passed to `downloads.download`.
- Impact: With Firefox Sync signed in, course codes, assignment titles, Canvas links, and notes are part of the browser's sync payload. That is not the extension operating its own backend. The store text is stronger than the code: it denies collection, and sync storage of site content is easy for a reviewer to miss. Confidence is Medium because whether AMO treats `storage.sync` as the add-on's collection was not confirmed against Mozilla's current questionnaire.
- Suggested direction: Keep reminder text and notes in `storage.local` if they do not need to follow the user, and align the listing with what sync stores. The "no analytics endpoint" claim matches the code.
- Verify: Search `chrome.storage.sync.set` in `js/`. Confirm `dashboard_notes_text`, `reminders`, and `custom_cards` are in those calls. Confirm `STORE-LISTING.md` lines 27 and 43.

### [L5] Injected reminder and to-do controls are easy to miss with a keyboard or screen reader

- Severity: Low
- Category: Accessibility
- Confidence: High
- Location: `js/reminders.js:48`, `css/reminders.css:1-6`, `js/content.js:481-492`, `js/content.js:973-975`
- Evidence: The dismiss control is a `button` whose only name is the character `x` (`js/reminders.js:48`). No `aria-label`. `css/reminders.css:1` fixes the stack at `bottom: 0; right: 0` with `z-index: 10000000000` and a slide animation (`css/reminders.css:8-15`). No `prefers-reduced-motion` rule in `css/reminders.css`. To-do "Remove" and "Cross off" are `div`s with click listeners; "Label:" is a `span` (`js/content.js:481-492`). The notes field is a `textarea` with `placeholder = "Enter notes here"` and no `label` or `aria-label` (`js/content.js:973-975`).
- Impact: The overlay sits on other sites' content. The dismiss control is a 22px target whose accessible name is "x" (`css/reminders.css:6`). To-do actions are not in tab order. Notes are announced as an unlabeled text box. These do not block the mouse path.
- Suggested direction: Name the dismiss button "Dismiss reminder", respect `prefers-reduced-motion`, use `button` for to-do actions, and label the notes field "Dashboard notes".
- Verify: Inspect a reminder in the accessibility tree and confirm the button name is "x". Confirm `createTodo` action nodes are `div`/`span`. Confirm the textarea creation at lines 973-975 sets no `aria-label`.

### [L6] A Canvas host with a port is compared three different ways

- Severity: Low
- Category: Correctness
- Confidence: Medium
- Location: `js/popup.js:54`, `js/popup.js:93-99`, `js/reminders.js:2-5`, `js/downloader.js:24-25`, `js/background.js:84-85`
- Evidence: `cleanHost` allows a port (`(:\d+)?` at `js/popup.js:99`). The power button treats the tab as Canvas when `hostname === canvas_host.split(":")[0]` (`js/popup.js:54`). `isCanvasHost` compares `location.hostname` to the full `canvas_host` string (`js/reminders.js:4`). `location.hostname` never includes a port. The downloader compares the URL authority (`[^/]+`, which includes a port when the URL has one) to the full `canvas_host` (`js/downloader.js:24-25`). `background.js:84` skips dynamic registration when `canvas_host` ends with `.instructure.com` or equals `canvas.sydney.edu.au`, with no port strip, then builds `https://${canvas_host}/*`.
- Impact: For a host saved without a port, the three checks agree. For `canvas.example.edu:8443`, the power button can treat `canvas.example.edu` as Canvas while `isCanvasHost` does not, so the all-sites reminder script does not return early on that site. The downloader only matches when the tab URL's authority string equals the saved string, including port. This is a real inconsistency; it only matters when the saved address includes a port.
- Suggested direction: Store hostname and port separately, and compare hostname to hostname everywhere.
- Verify: Save `canvas.example.edu:8443` (or trace the three expressions with that string) and compare `js/popup.js:54`, `js/reminders.js:4`, and `js/downloader.js:25`.

## Permission inventory

| Declaration | Where | Used by the code that was read? |
| --- | --- | --- |
| `storage` | `manifest.json:54` | Yes. `storage.sync` for settings, notes, reminders, course codes; `storage.local` for `done_<courseId>`. |
| `activeTab` | `manifest.json:55` | Yes for the popup. `js/popup.js:49` reads the active tab URL and `js/popup.js:77` reloads that tab. The sidebar's ongoing URL checks rely on host permissions, not on a fresh click. |
| `scripting` | `manifest.json:56` | Yes. `registerContentScripts` / `unregisterContentScripts` in `js/background.js:82-94`, and `executeScript` in `js/downloader.js:42`. |
| `downloads` | `manifest.json:57` | Yes. `chrome.downloads.download` in `js/background.js:64` only. |
| Host `https://*.instructure.com/*` | `manifest.json:71` | Yes. Content script match, Canvas `fetch` from `content.js`, and downloader `executeScript` on those tabs. |
| Host `https://canvas.sydney.edu.au/*` | `manifest.json:72` | Yes. Same as above for that one origin. |
| Optional host `https://*/*` | `manifest.json:80-82` | Declared so one custom origin can be requested. `js/popup.js:111` requests `https://${host}/*` only after the regex at line 99, and only from the Save click. The wildcard itself is not passed to `permissions.request`. Still the broadest optional host pattern a reviewer will see. |
| Content script `https://*.instructure.com/*` and `https://canvas.sydney.edu.au/*` | `manifest.json:22-34` | Yes. `reminders.js` plus `content.js` and their CSS, `run_at: document_start`, top frame only (`all_frames` is unset). |
| Content script `https://*/*` excluding those two hosts | `manifest.json:37-50` | Yes, and it is broader than `host_permissions`. It injects `reminders.js` at `document_idle`. That file does not `fetch`. See [H1] and [L1]. |
| `sidebar_action` | `manifest.json:74-79` | Firefox sidebar pointing at `html/downloader.html?sidebar=1`. `js/popup.js:84` calls `browser.sidebarAction.open()`. |
| `browser_specific_settings.gecko` | `manifest.json:59-68` | Firefox id `more-settings-for-canvas@timwjt`, minimum 128, data collection `none`. See [L4]. |

Not declared, and not found in the source: `web_accessible_resources`, `externally_connectable`, `content_security_policy`, `tabs`, `cookies`, `notifications`, `alarms`, `<all_urls>` as a granted host permission.

`background.scripts` (`manifest.json:15-18`) is the Firefox MV3 event-page form. There is no `service_worker` key. See [N2].

## What looks solid

- No `eval`, `new Function`, `document.write`, `insertAdjacentHTML`, or `postMessage` in the JS. No extension page loads a remote script. `icon.svg` is 654 bytes and has no `script` element.
- The `innerHTML` assignments in `js/content.js` (lines 248, 296-297, 392, 395, 482, 486, 491) are fixed templates or one of a fixed set of SVG strings chosen by `plannable_type`. Planner titles, course names, and the hover preview go through `textContent` (including line 434, which strips tags and then assigns `textContent`). `STORE-LISTING.md:46` matches that. `html/downloader.html`'s script builds rows with `createElement` and `createTextNode` (`js/downloader.js:255-257`).
- Reminder titles use `textContent`. One related sink is not `innerHTML`: `js/content.js:405` sets `title.style` to `"color:" + <course color from the Canvas colors API> + "!important"`, and `js/content.js:567-568` copies `dark_preset` values into CSS text. Both are style text, not script. The popup no longer edits `dark_preset` (the editor was removed; defaults are in `js/background.js:8-17`).
- Custom Canvas origins are checked against `^[a-z0-9.-]+\.[a-z]{2,}(:\d+)?$` and the permission prompt is for that one origin (`js/popup.js:93-113`). `*` is not allowed in the host.
- `js/reminders.js:110-111` sets `window.moreSettingsCanvasReminders` so a custom host that receives the script twice does not start two timers. The comment at line 8 matches the manifest (dynamic registration plus the all-sites script).
- The power button uses `aria-checked`, a text alternative, and `inert` on the rest of the popup when off (`html/popup.html:15-16`, `js/popup.js:59-62`).
- Downloader filenames are passed through `clean()` before the message (`js/downloader.js:245-247`), which replaces `<>:"/\|?*` and ASCII controls. The background does not repeat that check; see [M1].
- Contrast-fix observers are removed when dark mode turns off (`js/content.js:785-787`). Iframe dark-mode injection disconnects the previous observer before creating another (`js/content.js:809`).

## Not verified

- Did not load the extension in Firefox or Chrome, did not click through Canvas, and did not confirm which of `#right-side`, `#DashboardCard_Container`, and `.ic-DashboardCard__link` still exist on the current Canvas UI.
- Did not confirm whether the Canvas sites this targets do full page loads or client-side navigations. [M2] is the code's behavior either way.
- Did not unpack `web-ext-artifacts/more_settings_for_canvas-1.0.0.zip` or read `.git` history. Did not check that `https://github.com/TimWJT/more-settings-for-canvas` is public.
- Did not runtime-test whether `downloads.download` attaches Canvas cookies, or how Firefox treats `..` in a download filename.
- Did not confirm AMO's current data-collection rules for `storage.sync`. [L4] is what the code stores.

## Files reviewed

| Path | Bytes (on disk) | Role |
| --- | --- | --- |
| `manifest.json` | 1866 | MV3 manifest |
| `js/background.js` | 4051 | Defaults, downloads, dynamic content scripts |
| `js/content.js` | 92887 | Canvas UI, of which line 565 is a 30234-character dark stylesheet |
| `js/reminders.js` | 8415 | All-sites reminders and shared DOM helpers |
| `js/downloader.js` | 10198 | Sidebar scan and download message |
| `js/popup.js` | 5173 | Settings popup |
| `html/popup.html` | 7920 | Popup markup |
| `html/downloader.html` | 946 | Downloader markup |
| `css/content.css` | 7911 | Injected on the built-in Canvas matches |
| `css/reminders.css` | 1588 | Injected with reminders, including on `https://*/*` |
| `css/popup.css` | 15298 | Popup, including unused Better Canvas theme rules |
| `css/downloader.css` | 2730 | Downloader |
| `icon.svg` | 654 | Toolbar icon |
| `README.md` | 3632 | Firefox install and behavior |
| `STORE-LISTING.md` | 2652 | AMO copy and reviewer notes |
| `LICENSE` | 34523 | AGPL-3.0 |
| `.gitignore` | 45 | Ignores `node_modules/`, `web-ext-artifacts/`, zips, xpis |

Present and not reviewed: `.git/`, `web-ext-artifacts/more_settings_for_canvas-1.0.0.zip`, `web-ext-artifacts/power-pill-preview.png`. No `package.json`, no test files, no `node_modules`.

### [N1] No automated tests

- Severity: Note
- Category: Testing
- Confidence: High
- Location: repository root (file listing)
- Evidence: The tree has the manifest, five JS files, two HTML files, four CSS files, and docs. No `*test*` file, no test runner config, and no `describe` / `it` / `assert` usage in the JS (the search hits were unrelated words such as `split` and `init`).
- Impact: [M2], [M3], and [L6] are the kind of regressions a small fixture test would catch. This is not itself a vulnerability.
- Suggested direction: Add unit tests for host parsing, course-id parsing, `getData` error handling, and the download result versus the `done` set.
- Verify: List the directory and search for a test file.

### [N2] This manifest loads in Firefox, not as a Chrome MV3 package

- Severity: Note
- Category: Build
- Confidence: High
- Location: `manifest.json:15-18`, `manifest.json:74-79`, `js/popup.js:84`, `js/popup.js:111`
- Evidence: `background` uses `scripts`, which Firefox MV3 accepts as an event page. Chrome MV3 requires `service_worker`. `sidebar_action` and `browser.sidebarAction.open()` are Firefox. `js/popup.js:111` calls `browser.permissions` with no `chrome` fallback, while `js/background.js:52` and `js/downloader.js:1` do use `globalThis.browser || chrome`. `README.md:3` calls it a Firefox extension. `strict_min_version` is 128 (`manifest.json:62`), which matches Firefox's `scripting` `world: "MAIN"` support.
- Impact: A Chrome load of this folder should fail manifest validation before any of the findings above can run. The review target is the Firefox package described in the README.
- Suggested direction: Keep the Firefox manifest if that is the only store target, and do not describe the same file as a Chrome build.
- Verify: Load the folder as an unpacked Chrome extension and confirm Chrome rejects `background.scripts`. Compare with Firefox `about:debugging`.

### [N3] Popup and content CSS still carry Better Canvas features this fork removed

- Severity: Note
- Category: Maintainability
- Confidence: High
- Location: `css/popup.css:95-165`, `css/content.css:1-16`, `README.md:20-29`
- Evidence: `README.md` says GPA, themes, the theme browser, and the dark-mode editor were removed. `html/popup.html` has none of the theme-browser or GPA nodes. `css/popup.css` still contains `.theme-button`, `#premade-themes`, `.gpa-bounds-input`, and related rules (for example lines 95-165). `css/content.css` lines 1-16 define `.hypodivcalc`, `.extension-linkpreview`, and `.extension-update`. Those class names are not created in the current JS; they appear only inside the dark-mode selector string on `js/content.js:565` and in the CSS files. `popup.css` is 15298 bytes.
- Impact: Larger popup CSS and a harder review, not a behavior change by itself. Dead selectors in the dark-mode string are part of why line 565 is 30234 characters ([L1], [L2]).
- Suggested direction: Delete CSS that no remaining HTML or JS creates.
- Verify: Search `html/` and `js/` for `premade-themes` and `hypodivcalc`. The JS hit should be the stylesheet string on `content.js:565` only.
