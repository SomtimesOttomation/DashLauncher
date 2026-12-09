# Changelog

Changes are grouped by label: Feature, Bug/Fix, Redesign, Housekeeping. Every merged change lands under Unreleased first and moves to a version heading when that release is published.

## Unreleased

## Released

### v0.16.1

**Bug/Fix**
- Fixed a crash when DashLauncher closed or restarted after updating several modules ("Save-Settings is not recognized"). A dash's backend functions no longer mix with the launcher's own: before, the launcher could even run a dash's settings code instead of its own while that dash was loaded.

### v0.16.0

**Feature**
- System (SystemDash) added to the catalog: it shows as a tab you can install.
- Dashes get the Glass setting at start-up: the context now carries Glass and Frost (kept current), so a dash's init reply can apply them before the first host.theme. The Sample dash does this and sets data-glass and --frost (the glass look itself will come from NBADash).

**Bug/Fix**
- Sample dash: Start-SampleDash.ps1 takes its id and title from dash.json, so a renamed dash no longer opens a blank window (the navigation filter still said sample.ui) and its messages use the dash's own name.
- Sample dash: calc() keeps an element's own classes (third argument) instead of replacing them.
- A dataSources entry no longer needs a terms link (local-only sources have none); a link that is given must still be https://.

**Housekeeping**
- Contract covers non-sports dashes: optional dash.json "category" and "kind" (now in the schema), optional status Badge, kill switch and fetching rules reworded for local data (runs, live counters, re-checks), read-only and no admin as a rule.
- Sample README: a "Not a sports dash?" section on what to strip and keep for library and tool dashes.

### v0.15.0

**Feature**
- Glass: a Frost slider. With glass on, click (or right-click) the Glass button for a small panel with the slider (more see-through to almost solid) and Off. It applies live, is remembered, and is passed to dashes in host.theme (frost, 0-1). Cards keep a minimum frost so text stays readable.

### v0.14.0

**Feature**
- Glass (Windows 11): a new button under the theme button makes DashLauncher's window see-through, with the blurred desktop behind the tab rail and notice pages, in light and dark. Off by default; hidden on older Windows. Dashes are told through host.theme ({glass: true}) and can adopt it; until they do they stay solid.

### v0.13.0

**Feature**
- FA 2026-27 (FADash) added to the catalog: it shows as a tab you can install. Marked published while its repo is private.
- Update page: when DashLauncher's own update is ready and module updates are ticked, one button updates the modules first, then DashLauncher, with a single restart. Module results show after the restart.

### v0.12.0

**Feature**
- Sample dash: data-source check before building feeds: a report outline (`tools/DATA-SOURCE-CHECK.md`) and a probe script template (`tools/Probe-Source.ps1`: paced requests, keys never printed or saved, whitelisted fields so odds never appear, account names redacted, output git-ignored).

### v0.11.0

**Feature**
- Sample dash: several leagues in one dash, using FADash's rules: keys carry the league, a cache folder per league, favourites by club id, banner with favourites first then the open league's clubs, league bar, sync per league. A one-league dash keeps one entry and the bar hides.
- Sample dash: NBADash's search box (ghost completion, "/" to focus, Esc to clear, arrows, recent picks).

**Bug/Fix**
- Sample dash: neutral period labels on game cards (no hockey terms), real draws in the pretend data, and a draw never dims either side.

### v0.10.2

**Bug/Fix**
- Media Library's catalog tab uses its real icon instead of the placeholder.

### v0.10.1

**Bug/Fix**
- Sample dash: navigation bar docks flush (no margin above it, hidden bars take no space), search ghost text lines up with the input and stays visible while typing (focus background moved to the search wrapper), pause bar text as in the spec.

**Housekeeping**
- Navigation bar spec updated to NBADash v0.21.0's (page order and docking rules, pause and sync bar styles); contract checklist gains "navigation bar docked flush".

### v0.10.0

**Feature**
- Media Library (Modern Media Library Manager) added to the catalog: it shows as a tab you can install once it is published.

### v0.9.2

**Bug/Fix**
- Module update check (and the catalog check) found nothing when two or more modules were listed: the repo names were sent to GitHub joined together. Check again now shows each module's latest version.

### v0.9.1

**Redesign**
- Sample dash page rebuilt from NBADash's own code instead of NHLDash's: NBADash's file layout (`ui/js`, views), CSS, banner, week bar, game cards, sync strip, hover cards (`calc`), settings tabs, update window and traffic panel (opened by clicking the brand five times). Adds a browser preview (`ui/dev/mock.js`) and a note on wide logos. The release workflow is now NBADash's file word for word, with `SampleDash` to rename.

**Bug/Fix**
- Sample dash: the traffic panel no longer opens empty (the same bug is in NBADash: its first draw ran before the panel was shown, which stopped the timer).

### v0.9.0

**Feature**
- Drag the sport tabs on the rail to reorder them (or Alt+Up / Alt+Down on a focused tab). The order is remembered, applies to greyed tabs too, and Ctrl+1 to Ctrl+9 follow it.
- Sample dash: everything a new dash needs from day one, copied from NHLDash and kept offline with a made-up league: release workflow, updater (version button, update window, check, download, verify, swap, roll back), team banner with several favourites, week bar, NBADash's sizes and game cards, a season sync with real progress, a traffic page per server, hover cards for stat terms, and the rule that a failed download waits for Refresh. Its backend is now `SampleDash.Host.psm1`, so a new dash renames one word.

**Bug/Fix**
- A module that had no published release at the last check (for example while its repo was private) is checked again at every start and Scan for modules, so its greyed tab appears as soon as its release is out instead of up to an hour later.

**Housekeeping**
- Contract checklist: "release workflow present" and "updater present"; `tools\Test-DashContract.ps1` reports both.

### v0.8.0

**Feature**
- NHLDash is in DashLauncher's list of modules: once its first release (v0.2.0 or later) is published on GitHub it shows as a greyed NHL tab with Install, and the update page can check it for updates.

### v0.7.0

**Feature**
- Sample dash: the shared navigation bar with the live-status pause switch, plus a changelog and release-zip steps in its README, so a new dash starts with NBADash's look and the current release flow.

### v0.6.0

**Feature**
- Drop-in updates: a DashLauncher or dashboard module zip dropped into the new `updates` folder is noticed within about 5 seconds, and a message asks whether to apply it. Apply runs the usual update and restart (or installs a new module); Not now asks again next start. A `.sha256` beside the zip is checked, and applied zips move to `updates\applied`.

### v0.5.0

**Feature**
- Update dashboard modules from the launcher's update page: an "Also check my dashboard modules for updates" box (off by default) lists each installed module's version and any update, and you tick which ones to update. DashLauncher updates them with a checked download, backup and rollback, then restarts on the same tab.

**Housekeeping**
- Contract: how a launcher-run module update works, and a checklist line that a dash keeps its settings and data outside its folder.
- The update and notice pages scroll when the window is too short for them.

### v0.4.1

**Housekeeping**
- Shared navigation bar spec for every dash (`docs/NAVBAR-SPEC.md`, copied from NBADash), linked from the contract's checklist.
- Contract: every dash handles the page commands `traffic.stop` and `traffic.resume` and sends the `traffic` event; the Sample dash and `tools\Test-DashContract.ps1` follow.
- Navigation bar spec: live status is a button that pauses and resumes all data traffic, with a stronger live blink.

### v0.4.0

**Feature**
- The window's title bar follows the theme (dark or light, in the launcher's colours) instead of always white, and the corners are rounded on Windows 11.
- Restart & Reload button on the tab rail: closes DashLauncher and starts it again on the same tab, so an updated module dropped into `modules` runs its new files. It asks first if a dashboard is syncing or a module is installing.

### v0.3.0

**Feature**
- One-click Install on a greyed module's page: downloads the release, checks its checksum and dash.json, and turns the tab on. Manual steps stay as a fallback.

**Bug/Fix**
- A moved or second copy of DashLauncher now always looks in its own modules folder, not the first copy's.

**Housekeeping**
- README: moving an installed dashboard into `modules` means turning its nightly sync off and on again.
- Contract: `Context.Relaunch` is spelled out as a full command line.

### v0.2.0

**Feature**
- Launcher window with sport tabs down the left side; each dashboard opens in its own view and only the visible one runs.
- Dashboard modules live in DashLauncher's `modules` folder. They are found at start and with the Scan for modules button.
- Published dashboards that are not installed show as greyed tabs, with a link to the latest GitHub release and steps to install; Refresh turns the tab on.
- Asks before adding a newly found dashboard that is not in the launcher's list, and shows dashboards with a broken dash.json without loading them.
- Detects a dashboard already open in its own window and offers to switch to it.
- If a running dashboard's folder is removed, it is paused and covered with a notice to close it or reload it once the folder is back.
- Messages appear at the bottom right of the window, like NBADash's.
- One theme for the launcher and every dashboard: follows Windows, light or dark.
- Stop button that stops all traffic to every dashboard's data sources after you confirm; update checks keep working. Each dashboard resumes only from inside itself.
- Reopens on the right tab after a dashboard update (`-Open`).
- Ctrl+1 to Ctrl+9 jump to a tab; Ctrl+Tab and Ctrl+Shift+Tab move to the next or previous tab, even inside a dashboard.
- Updates: the version at the bottom of the rail opens an update page; a daily check at start (can be turned off), checksum-verified download, install with automatic rollback. Never touches `modules`, `lib` or settings.
- Sample module (`samples\SampleDash`): contacts nothing, pretends live games, updates, problems and a sync to test the launcher offline, and is the template for new dashboards.

**Housekeeping**
- Dash contract version 1 (DASH-CONTRACT.md) and the dash.json schema.
- Contract notes: backends are called through their own module, helper module names must be unique, unknown dash.json fields are ignored.
- Contract: `launcher.*` commands and the tab-switching shortcuts are reserved for the launcher.
- Release workflow: publishing a GitHub release builds the zip and checksum, and refuses a package that contains a `modules` folder.
- `tools\Test-DashContract.ps1` checks a dashboard against the contract; `tests\Test-Manifest.ps1` checks the dash.json rules.
- README, license and changelog.
