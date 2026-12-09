# Sample Dash

A dashboard module that contacts nothing: its teams, games and "servers" are made up. It has two jobs:

1. **Try DashLauncher without a real dashboard.** Its Settings page has Sample tools: pretend live games, an update
   or a problem (for the launcher's tab badges), and pretend that downloads fail. A season sync with a real progress
   bar runs against the fake servers, so the stop button, the rail's sync ring and tab switching can all be tested offline.
2. **Start a new dashboard.** It is built the way NBADash and NHLDash are, with every piece a dash needs from day one
   (see SAMPLE-DASH-GAPS.md in the project knowledge), so a new dash only swaps in its own data source.

## Try it in DashLauncher

1. Copy the `SampleDash` folder into DashLauncher's `modules` folder.
2. Press **Scan for modules** at the bottom of the tab rail (or restart DashLauncher).
3. It isn't in the launcher's list of known modules, so DashLauncher asks before adding it. Say yes.

## Run it on its own

Double-click `Start-SampleDash.bat`. The first run downloads the WebView2 files into `lib\`, as NBADash does.

## What is in it

| Piece | Where | What it does |
| --- | --- | --- |
| Manifest | `dash.json` | What DashLauncher reads: id `sample`, name, title, paths, data sources. |
| Backend | `modules\SampleDash.Host.psm1` | The eight contract functions plus `Invoke-DashSync`. A worker runspace fetches one key at a time, caches it, counts traffic per server (last 40 requests) and reports sync progress. |
| Standalone host | `Start-SampleDash.ps1` / `.bat` | Window, WebView2, context, timer. |
| Page | `ui\` | NBADash's page structure, copied from its code: `index.html`, `css\app.css` (NBADash's CSS unchanged), `js\util.js`, `js\bridge.js`, `js\store.js` (state, loaders, favourites, weeks), `js\components.js`, `js\formulas.js`, `js\app.js` (shell) and `js\views\` (home, week, team, standings, settings, traffic, update). |
| Browser preview | `ui\dev\mock.js` | Serve `ui\` with any local web server and open `index.html`: the page runs without PowerShell, against two made-up leagues. The real host never loads it. |
| Team banner | `components.js`: `renderBanner` | Logo tiles, several starred favourites first with a divider, scroll buttons, mouse wheel, active team in its colour. |
| Week bar | `components.js`: `renderWeekBar` | Under the banner: Season, then a link per week with saved games. Hidden until something is synced. |
| Season sync | `store.js`: `runSync` + `app.js`: `syncBar` | Downloads the season a week at a time; progress shows in the strip under the top bar, in Settings > Sync and on the launcher's rail. Saved weeks are not downloaded again. |
| Game cards | `components.js`: `gameCard` | NBADash's card: status pill, 68 px logos, code and record, score, dimmed loser (never on a draw), favourite edge, venue footer. Neutral period labels (1st/2nd/3rd, ET, FINAL / ET): change `periodLabel` and `statusInfo` for your sport. |
| Several leagues | `store.js` (`LEAGUES`, buckets, `setLeague`), backend `$script:Leagues`, `components.js`: `renderLeagueBar` | FADash's pattern. League keys carry the league (`score:<lg>:<date>`, `week:<lg>:<monday>`, `standings:<lg>`), club keys don't (`team:<club id>`); one cache folder per league; favourites are club ids across leagues; the banner shows favourites from every league first (tagged with their league), then the open league's clubs; sync and Clear saved data take a league; the open league is remembered per viewer. With one entry in `LEAGUES` the league bar hides. |
| Search | `views\psearch.js` | NBADash's search box: ghost completion (Tab or Right arrow accepts), `/` to focus, Esc to clear, arrows and Enter, recent picks. Searches every club and the players of club pages already loaded. |
| Wide logos | `components.js`: note above `teamLogo` | How to scale 3:2 logos (NHL) up in their box and keep the favourite star clickable. |
| Navigation bar | `index.html` | The shared bar ([docs/NAVBAR-SPEC.md](../../docs/NAVBAR-SPEC.md)) with its live-status pause switch. |
| Traffic panel | `views\traffic.js`; click the brand 5 times, or Settings > Data | NBADash's counters (open for, requests, data, by kind) plus requests per server and the last 40 requests. |
| Hover cards | `formulas.js`: `DEFS` | NBADash's `calc()` mechanism: a table heading made with `calc('pts')` explains itself on hover. Add your terms to `DEFS`. |
| Failed-request rule | `store.js`: `want()` | A failed item waits for Refresh (F5); it is never re-requested on a redraw. |
| Updater | `Update-SampleDash.ps1`, `Apply-Update.ps1`, `update.*` commands, version button | Same as NHLDash: check, download, verify against `.sha256`, swap after closing, relaunch, roll back if the new version does not start. |
| Release workflow | `.github\workflows\release.yml` | On a published GitHub release: checks the tag matches `VERSION`, checks scripts are ASCII-only, builds and attaches `<RepoName>-vX.Y.Z.zip` + `.sha256`. |
| Version and changelog | `VERSION` / `CHANGELOG.md` | `X.Y.Z` and the labelled changelog (Unreleased first). |

Settings live in `%APPDATA%\SampleDash`, cache and the WebView2 profile in `%LOCALAPPDATA%\SampleDash`, never in the
dash's own folder, so updates (the dash's own or DashLauncher's) never wipe them.

## Starting a new dashboard from it

1. Create the GitHub repo, named after the dash (for example `F1Dash`).
2. Copy this folder into the new repo, `.github` included.
3. Rename everywhere, matching case:
   - `SampleDash` to your name (`F1Dash`): `.github\workflows\release.yml` (NBADash's file, with the zip name written out), file names (`Start-`, `Update-`, `.Host.psm1`), data folders, the updater's
     repo (`SomtimesOttomation/F1Dash` in `Update-F1Dash.ps1`) and its required-files list.
   - `sample` to your id (`f1dash`): `dash.json`, the lock name `Local\DashHost-sample`, and the `https://sample.cache`
     entry in `ui\index.html`'s Content-Security-Policy. `Start-SampleDash.ps1` reads its id and title from `dash.json`
     (host names `<id>.ui` / `<id>.cache`, the navigation filter and its messages), so it needs only the file rename.
     Afterwards search the folder for `sample` and `Sample` (case-insensitive) to catch anything left.
   - `Sample Dash` to your title in `dash.json` and `index.html`; `SAMPLEDASH_` test hooks to your name.
4. Before building any feed, check your candidate sources: follow `tools\DATA-SOURCE-CHECK.md` (report outline) and run
   a copy of `tools\Probe-Source.ps1` per source (paced, keys never printed or saved, whitelisted fields only, account
   names redacted, output in the git-ignored `tools\probe-output`). Then, in `dash.json`, list every data source and
   its terms in `dataSources` (keep the GitHub one for the updater).
5. In the backend, replace the worker's `Invoke-FakeServer` with real downloads (NHLDash's `Get-Bytes`) and the keys in
   `Resolve-DataKey` with your source's. Keep the rules: nothing fetched until the person asks, automatic refresh opt-in
   with a warning, a hidden tab fetches nothing on a timer, the pause switch stops everything but update checks.
6. In the page, replace `TEAMS` in `store.js` and the shield in `teamLogo` with your source's teams (cache real logos
   on disk, as NBADash does), adapt the views, and add your terms to `DEFS` in `formulas.js`. Keep the navigation bar, banner, week bar and card styles as they are.
7. Turn `updateCheck` on by default in `New-DefaultSettings` (the Sample keeps it off so it contacts nothing).
8. Remove the Sample tools tab (`views\settings.js`), `sample.set`, and `ui\dev\` if you will not use the preview, reset `VERSION` to `0.1.0` and clear `CHANGELOG.md` to an empty
   Unreleased section.
9. Check it with `tools\Test-DashContract.ps1 -Path <your folder>` from the DashLauncher repo: 0 problems, and the
   release workflow and updater reported as present.


### Not a sports dash? (library and tool dashes)

The Sample is shaped like a sports dash, but its plumbing fits any dash. For a dash about your own files or servers
(`"kind": "library"`, like MMLM) or the local machine (`"kind": "tool"`, like SystemDash):

- **Strip** the sports pieces: `LEAGUES`/`TEAMS` and the league buckets in `store.js` (keep `want()`, `refresh()`,
  `notify`/`subscribe`, the update, pause, sync and settings functions), the league bar, team banner, week bar, game
  cards, standings and team pages (`components.js`, `views/home.js`, `views/week.js`, `views/standings.js`,
  `views/team.js`), and `$script:Leagues`, `Get-DayGames` and `Get-Standings` in the backend.
- **Keep** the navigation bar, halt bar, version button and update window, settings overlay, traffic panel, hover cards
  (`formulas.js`), search (`views/psearch.js`), the failed-request rule and the browser preview.
- **Keep the sync as your "run"**: `sync.run` / `onSync` and the `#syncbar` strip become the progress of a scan or a
  diagnostics run. Report it through `Syncing` / `SyncPct` and the rail shows its ring. `Live` stays 0; use the
  optional `Badge` (`@{ Count = 3; Label = 'issues' }`) for things to notice.
- **Keys** stay checked in `Resolve-DataKey`; the worker reads local data (CIM/WMI, files, your own server) instead of
  `Invoke-FakeServer`. Pause and the kill switch stop runs, live counters and timed re-checks too.
- **No admin, read-only**: a check that needs admin shows as unavailable; nothing changes the machine unless asked.
- In `dash.json`, set `"category"` and `"kind"`, and list `Local system (...)` in `dataSources`. Skip
  `tools\DATA-SOURCE-CHECK.md` unless you add an online source.

## Release zip (drop-in update)

While the dash repos are private, every release also ships as a drop-in update: `<Name>-vX.Y.Z.zip` plus
`<Name>-vX.Y.Z.zip.sha256`. Saved into DashLauncher's `updates` folder, the launcher checks the checksum and the
`dash.json` id, backs up, installs and restarts on that tab.

- The zip is a complete copy of the dash at the release commit, with `dash.json` and `VERSION` at its root.
- Leave out `lib\`, `update\`, `.git\`, test screenshots and scratch files.
- The folder name comes from the zip name with `-vX.Y.Z` removed, so name it after the dash folder (`F1Dash-v0.3.0.zip`).
- The `.sha256` file holds the zip's SHA-256 hash in lowercase hex.

In PowerShell, from the dash folder (replace the name and version):

```powershell
$name = 'SampleDash'; $ver = (Get-Content VERSION).Trim()
$zip  = "..\$name-v$ver.zip"
$keep = Get-ChildItem -Force | Where-Object { $_.Name -notin 'lib', 'update', '.git' }
Compress-Archive -Path $keep.FullName -DestinationPath $zip -Force
(Get-FileHash $zip -Algorithm SHA256).Hash.ToLower() | Set-Content -Encoding ascii -NoNewline "$zip.sha256"
```

Run `tools\Test-DashContract.ps1 -Path <your folder>` from the DashLauncher repo before handing the zip over.
