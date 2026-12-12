# Changelog

Release notes for each Inkway version, newest first. Added by the release script.

## 0.10.20 - 2026-12-12

- Taskbar fullscreen avoidance & layer control: anchored the taskbar pill directly on the Windows taskbar Z-order band and added a 3-mode "Window layer" setting ("Follow taskbar", "Lower in fullscreen", "Always on top") in Settings › General and the right-click menu so the pill automatically hides and yields clicks during fullscreen games/videos or auto-hidden taskbars

## 0.10.19 - 2026-12-11

- Glass mode: aligned accent, team, and Light/Dark theme colour switching with Solid mode across all controls, icons, splats, switches, cached pages, and popups

## 0.10.18 - 2026-12-11

- Mini window: fixed holding and dragging the empty top bar to move the window reliably across window mode switches, DPI changes, and Solid/Glass material changes

## 0.10.17 - 2026-12-10

- Theme & Glass: switching the accent colour now updates the entire main window immediately across Solid and Glass materials in both Dark and Light themes, including stickers, buttons, switches, chrome edges, links, the GO menu, and the primary route colour
- Taskbar control: the status pill and its right-click menu now follow the chosen accent colour immediately, including while TUN mode is enabled (with the separate TUN badge still highlighted in mint)

## 0.10.16 - 2026-12-10

- Live ink across the app: the logo's route line in the title bar and the mini window now traces with live traffic, and each page's header icon keeps doing its own move, like the GO menu; it all holds still while the window is hidden or when Windows animation effects are off

## 0.10.15 - 2026-12-10

- Settings: the Theme choices now read Auto, Light, Dark; Auto (formerly System) comes first and still follows Windows, and existing settings carry over unchanged

## 0.10.14 - 2026-12-10

- GO menu: the page icons are now alive while the fan is open, each with its own move: the house hops, the route draws itself and its arrow nudges, the traffic bars bounce, the globe turns, config lines write themselves, the connection pulse beats, rule checks tick in turn, the log cursor blinks and the settings gear ticks round; Routes, Traffic and Connections speed up with live traffic, and everything holds still when Windows animation effects are off

## 0.10.13 - 2026-12-10

- Taskbar control: the splat's route line now traces itself like a pulse with live traffic, a slow beat for a trickle and quicker as downloads speed up, and holds still when idle, off, in Direct mode, or when Windows animation effects are off; it runs on the compositor, so it costs nothing while still
- GO menu: each page icon inks itself in as the fan opens, and the icon you hover or tab to keeps tracing until you move on

## 0.10.12 - 2026-12-10

- Taskbar control: added cross-app slot coordination and drag-to-swap so multiple compatible taskbar pills automatically line up without overlapping, glide aside smoothly when dragged across each other, and remember their order across restarts
- Settings & updates: eliminated vertical page jitter while downloading app or mihomo core updates by updating progress in place and preserving scroll position
- Routes & Traffic: eliminated periodic UI flickering and Glass-mode opaque flashes during live connection and usage refreshes by updating metrics, rows, and charts incrementally in place and applying Glass before paint

## 0.10.11 - 2026-12-10

- Tray icon: reliably appears when Inkway starts at Windows sign-in (including elevated TUN logon tasks) and automatically recovers after Explorer or taskbar re-initialization

## 0.10.10 - 2026-12-10

- In-app updates: Inkway now hands over the running mihomo core across client-only updates without interrupting active connections, while still stopping the core immediately whenever Inkway is closed
- Performance: eliminated UI freezes on button and tab clicks by sharing compiled Glass blur effects, avoiding nested button backdrop blurs, debouncing visual-tree scans, and scoping taskbar WinEvent hooks
- Taskbar control: the hover card now stays cleanly above the taskbar with its left edge aligned to the cursor tip

## 0.10.9 - 2026-12-10

- Taskbar control: the right-click menu now aligns flush with the pill's right edge, and the hover card opens with its bottom-left corner anchored at the cursor tip

## 0.10.8 - 2026-12-10

- Taskbar control: the hover card now follows the Glass material without a hard offset shadow, and the "Hide the taskbar control" switch in the right-click menu is no longer clipped at its rounded ends

## 0.10.7 - 2026-12-06

- Taskbar control: moves aside immediately when notification-area icons are added or removed instead of overlapping new tray icons

## 0.10.6 - 2026-12-06

- Settings › Core: the page no longer scrolls; the section list and the panel scroll separately, and a section keeps its title in view while its options scroll
- An ⓘ after each section title explains how changes reach the running core

## 0.10.5 - 2026-12-06

- Fixed a blank page (e.g. Settings) and paused live updates after minimizing Inkway and restoring it from the taskbar

## 0.10.4 - 2026-12-06

- Settings › Core: saved overrides show as one line beside the tabs ("1 override saved · Show changes · Undo all"), and Show changes opens right under it
- The Core sidebar is just the sections now (the config card is gone)

## 0.10.3 - 2026-12-06

- Glass has no shadows: the GO menu icons, the GO button, cards and buttons are flat in Glass, while Solid keeps its ink shadows
- Settings › Core: the config card only shows which profile the settings are laid over (Reload and Open folder stay on the Config page), and the note explains that changes apply to the running core on their own

## 0.10.2 - 2026-12-05

- Menus and drop-downs read clearly in light Glass again (the profile menu, Add profile and the subscription interval picker showed white text on white)
- Settings › Core: the profile it works on is a small card in the sidebar with Reload and Open folder, and Version & updates comes last in the list

## 0.10.1 - 2026-12-05

- Glass now covers every page: Proxies, Connections, Rules, Routes, Traffic, Logs, Config and Settings get frosted cards, tables and fields with thin rims and soft shadows
- The light theme reads clearly in Glass: outlines, switches and chips stay visible, and the Transparency and Blur sliders have a clear track
- The tray menu stays solid enough to read in Glass
- Switching back to Solid restores every page exactly
- Updating asks inline: "Update to …" turns into Later / Update and restart right in place, with a one-line note on what happens, instead of a large confirm banner
- The Core settings tab is tidier: the profile it works on sits beside the tabs, the version lives only in Version & updates, and update dots are no longer cut off

## 0.10.0 - 2026-12-05

- New Glass material (Settings › General › Appearance): the window sits on Mica, and cards and buttons turn into frosted glass with a thin rim, a soft shadow and a light line along the top
- Two sliders tune it: Transparency (how much shows through) and Blur (how soft things behind the cards get); both stay in place, dimmed, while Solid is picked
- In the light theme, glass cards stay milky with a soft ink edge so they read clearly against a light background
- Solid stays the default and looks exactly as before

## 0.9.9 - 2026-12-01

- Adopted official mihomo `GLOBAL` group semantics in Global mode: switching to Global mode preserves `GLOBAL`'s own selection (any proxy group, individual node, or `DIRECT` / `REJECT`) instead of forcing `Select`, with full support across Home, Proxies, Status Bar, Mini Window, Tray Menu, Connections, and Routes
- Upgraded the Status Bar and Mini Window node pickers with multi-group tabs and instant optimistic switching: pick nodes for any proxy group in Rule mode, switch `GLOBAL` between groups or pick nodes inside the followed group in Global mode, and reach every city of the active group via candidate city pins on the Home map
- Cleaned up Direct mode and off-map cards: turned Home's `DIRECT` and `REJECT` cards into static status cards with dynamic direct-rule counts, removed duplicate "No proxy" labels, and disabled inactive node pickers and map routes in Direct / stopped states
- Improved core throughput and background efficiency: decoupled mihomo stdout/stderr log draining onto an async batched channel so log bursts never stall proxy traffic, throttled background API polling when minimized or hidden, cached `UsageLog` totals, pooled proxied `GeoService` connections, and restricted Windows Firewall rules strictly to `system` / `mixed` TUN stacks
- Fixed occasional tray icon left-click restore failures and gave the tray menu's Exit IP a dedicated monospace line with a full hover tooltip

## 0.9.8 - 2026-11-30

- Fixed "Reload config" and Settings hot-reloads failing on bundled local and linked profiles by authorizing Inkway's runtime work folder in mihomo's `SAFE_PATHS`, with automatic restart fallback and accurate reload status feedback
- Improved the Home map's node breakdown popup: kept the header and close button fixed at the top while scrolling, docked the card beside the map on wide windows so the map stays unobstructed (and avoided pins on compact windows), and dropped redundant server-count labels
- Dynamically hid Tailnet / Tailscale headers and summaries on Home, Config, and Routes when the active profile defines no Tailscale outbounds
- Moved the Settings › Core saved-overrides banner into a compact sticky left sidebar card with a "View changes" YAML flyout
- Restored symmetric reverse retract animation, scrim fade-out, and counter-clockwise GO button spin when closing the GO navigation menu

## 0.9.7 - 2026-11-30

- Fixed missing nodes and empty providers right after switching to or importing a profile: Inkway now waits briefly for mihomo to finish initializing proxy providers and groups on startup, and automatically rebuilds the live topology whenever provider or group membership changes later
- Fixed "Show the file" opening the wrong Explorer folder for bundled local profiles by normalizing directory separators in profile file paths

## 0.9.6 - 2026-11-30

- Home, Proxies, Connections, Rules, Routes, Traffic, Logs, the mini window, the tray menu and the taskbar control show what the mihomo core is doing: real nodes, groups, connections, rules, latencies, traffic and logs instead of sample data
- The exit IP card asks through the core whenever it runs outside direct mode, so its rules decide the way out; it says when a rule sends the check site out through DIRECT, and it asks again when the mode or the picked node changes
- Home's map puts YOU where this PC really connects from (looked up from its own connection, remembered), and exits in the same city share one pin
- Latencies are there right after the core starts; a node that was never measured shows "—" instead of "timeout"
- TUN: turning it on asks Windows for administrator permission (one prompt) and restarts Inkway with it; when TUN was on, Inkway asks again at its next start, and "Launch at startup" becomes a task that runs Inkway with the highest privileges so signing in starts it without a prompt
- Traffic totals now count every byte (from the core's own counters), where sampling open connections missed short ones, and the Traffic page breaks down usage directly by node instead of server
- Global mode sends everything through the main group's node: mihomo's GLOBAL group starts on DIRECT, so "global" used to go out directly while the status bar showed a node; the exit IP card and the status bar now show what GLOBAL really uses
- Home's map lists every node of a place, one row each with its name, protocol and latency; tapping a row picks exactly that node, and map scaling floors cleanly so resizing never triggers a horizontal scrollbar
- Turning TUN on keeps the system proxy on: the copy that takes over after the UAC prompt starts with both on, and says why if the core can't bring TUN up
- Proxies lists one card per node across full-width provider sections with uniform card columns, and Home's route cards name the node they go through instead of its server
- Routes maps apps → routes → nodes directly (no server grouping), with clickable node cards on the right to trace every route and app using that node
- Quitting from the tray menu now asks for confirmation inline inside the tray popup instead of popping up the main window
- The taskbar status pill restores its Z-order immediately on tray clicks and Explorer taskbar events instead of briefly disappearing behind the taskbar
- Quick tips are now only shown on first install or after an update, staying hidden once acknowledged
- Importing a local config file now automatically bundles relative local dependencies (proxy/rule providers, TLS files, Tailscale state folders and companion geodata) into a self-contained folder, and warns with a "Link instead" option when required files are missing or outside the folder
- The system proxy is remembered like TUN: left on when you quit, it comes back on at the next start once the core runs, and with TUN remembered the UAC prompt comes before the window opens
- Fixed UI freezes, background redraw churn, GeoService lookup storms, controller-reload targeting, crash-restart proxy restoration and saved pick re-application after reload

## 0.9.5 - 2026-11-30

- The profile forms (add subscription, edit, rename, delete) are readable again in both light and dark themes

## 0.9.4 - 2026-11-30

- The status bar no longer shows version numbers
- A red dot on GO, on Settings and on the matching Settings tab tells you when Inkway or mihomo can be updated; it goes away once you update
- Settings › Core shows the profile in use; Reload and Open folder act on it

## 0.9.3 - 2026-11-30

- Profiles: keep several subscriptions and config files (imported or linked) and switch between them on the Config page
- Subscriptions update in the background; a failed update keeps the last good copy
- Check config now runs a real mihomo check
- Inkway's own settings (ports, mode, TUN) are laid over the profile, so subscription updates never undo them
- Tray icon: left click opens Inkway, right click opens the tray menu
- Home fits any window size without scrolling
- Fixed the light-theme tray menu showing a white box, and cut-off confirm cards
- The status bar, search box and mini window keep everything visible in narrow windows

## 0.9.2 - 2026-11-30

- First public build: hub, mini window, tray menu and taskbar status control
- Windows installer (per-user, no admin rights needed)
- In-app updates from GitHub Releases
- Drag the taskbar control along the taskbar to move it

