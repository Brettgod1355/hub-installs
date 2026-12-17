# hub-installs

A daily record of how many RuneLite players have each Plugin Hub plugin installed,
an hourly one for the last two days, and a page that charts it.

The page: https://brettgod1355.github.io/hub-installs/ (once GitHub Pages is switched on
for this repository, serving from the root of `main`).

## Credit

Built by [2hBuilds](https://github.com/2hBuilds) in
[2hBuilds/hub-installs](https://github.com/2hBuilds/hub-installs), who kindly said I was
welcome to make my own. This copy keeps his commit history and code. On top of it: the plugins
it charts (`plugins.txt`), the owner it watches (`owners.txt`), the data, which starts from his
daily snapshots of the whole Hub (`data/all/`), Hub names on the page, the release strip
(`record_releases.py`, `data/releases.csv`) and a favicon.

The chart and each card's "Change, 1 / 7 / 30 days" rows are the daily recording described
below, so they run up to the last daily reading (03:15 UTC); hovering a row says which. The
cards' Installs number and Hub rank are read live from RuneLite by the visitor's browser,
after the page has drawn: two requests, to `static.runelite.net` and `api.runelite.net`,
at most every 30 minutes while the page is open and none while its tab is hidden. A live
number carries the time the browser read it; RuneLite's feed is cached for up to 30
minutes, so the count itself can be that much older. If RuneLite cannot be
reached, the cards show the recorded numbers; if it stops answering after a good read,
that read stays, marked "last live" with its time, for up to 2 hours.

"Live change, 24 hours" is the live number (or, without one, the newest hourly reading) minus the
hourly reading nearest to 24 hours before it; hovering the row gives the two times. GitHub runs
scheduled jobs late or skips them when it is busy, so the "hourly" readings often come 3 to 6
hours apart. When the nearest reading is more than 90 minutes off 24 hours back (and on the first
day, when there is none that old yet), the number says where it starts: "since 5:27 PM", or
"since Mon 5:27 PM" when that is over a day ago. The Total card's adds up the plugins' own and
is blank unless every plugin has one.

## Where the numbers come from

The same two URLs runelite.net reads to show install counts:

1. `https://static.runelite.net/bootstrap.json` gives the current client version
   (the artifact named `client-<version>.jar`).
2. `https://api.runelite.net/runelite-<version>/pluginhub` gives every Hub plugin's
   install count, keyed by the plugin's slug.

A GitHub Actions job (`.github/workflows/daily.yml`) runs `fetch_installs.py` every day
at 03:15 UTC and commits the result when it changed. It can also be started by hand
from the Actions tab (workflow_dispatch).

The hourly availability job (below) also runs `fetch_installs.py --hourly` first, which
reads the same two URLs and writes `data/hourly.csv`. A failed hourly reading never
stops the availability check; that hour simply has no row.

GitHub sometimes skips a scheduled run outright, not only starts it late. So from 12:00 UTC
an hourly reading also records the day (`installs.csv`, `latest.json`, `all/`) when the daily
job has not recorded it yet; its commit says "caught up by the hourly run". The daily job
normally lands by 10:00 UTC, so on an ordinary day the catch-up never fires, and a daily run
that comes later the same day replaces the caught-up rows. No day goes missing while the
hourly job runs at least once in the afternoon.

## Adding a plugin

Add its slug - the last part of its `runelite.net/plugin-hub/show/<slug>` address - on a
new line of `plugins.txt`. That is the only step. On the next daily run its chart starts
with every earlier day `data/all/` holds for it, and it joins the page.

The page follows the order of `plugins.txt`, so the plugins already there keep their colours.
A plugin with at least ten times the installs of the next largest gets a chart of its own under
the main one, so the smaller ones are not pressed flat against the bottom of a shared axis.

## Availability alerts

Every 30 minutes (`.github/workflows/health.yml`, at 7 and 37 past) `check_health.py` reads the
Plugin Hub's own list of plugins for the current client version
(`https://repo.runelite.net/plugins/manifest/<version>_full.js`) and checks that each
plugin written by an author named in `owners.txt`, or listed in `plugins.txt`, still has a
jar players can install.

A plugin in `plugins.txt` is watched whatever author name it shows, as long as its entry in
runelite/plugin-hub points at a repository of an owner in `owners.txt`, or lists an owner on
its `authors=` line (a plugin kept in someone else's repository that an owner maintains);
anyone else's plugin there is only charted. `owners.txt` holds GitHub account names, because an
alert mentions them, and it mentions nobody else.

Any other new plugin is picked up by itself, as long as two things name an owner in `owners.txt`:
the `author=` line of its `runelite-plugin.properties` (exactly that name, or that name
among comma-separated co-authors), and the `repository=` line of its entry in
runelite/plugin-hub (`https://github.com/<owner>/...`). The author line is free text
anyone can write, so it is not enough on its own; the check looks the entry up once, when
the plugin first appears. If a plugin you expect is not watched, the run's log in the
Actions tab carries a warning saying why, and so does an owner with no plugin at all.

Each watched plugin has one of four statuses:

- **ok** - on the Hub with a jar; players can install it.
- **pending** - on the Hub with no jar and no reason given. The Hub may be part way through
  a rebuild, so this waits: still without a jar at a check 45 minutes or more later, it
  becomes unavailable - in practice at the next hourly check.
- **unavailable** - on the Hub with no jar because its build failed or RuneLite gave a reason.
  This is what the client shows as "Plugin is incompatible, requires update by its author".
- **missing** - watched before and gone from the Hub's list. Like pending, it waits first.

When a plugin becomes unavailable or missing, the check opens a GitHub issue in this
repository, labelled `hub-health`, that says what happened and what to do and mentions the
owner - so GitHub emails them. When the plugin is available again the issue is commented on
and closed. One issue per plugin, however many runs see the problem. If the issue cannot be
opened, nothing is committed and the next hourly check tries again.

State lives in `data/health.json` (also shown as a line at the top of the page) and every
change of status or client version is appended to `data/health-log.csv`:
`time,plugin,from,to,detail`. The hourly job commits the health files only when a status or a version
changed (it commits `data/hourly.csv` every hour); the daily install run checks as well and commits `data/health.json` every day, so
the "checked" time on the page is up to a day old while all is well. A page whose last
check is more than 36 hours old says the check may have stopped.

To try it by hand: the Actions tab, "hub health", Run workflow. Locally, without touching
GitHub issues (it does update `data/health.json` and `data/health-log.csv` in this folder,
so do not commit those afterwards):

    python check_health.py --actions-out actions.json

`python check_health.py --apply actions.json` performs those actions with the `gh` CLI.

To see the alarm itself work, run a fire drill: the Actions tab, "hub health", Run workflow,
tick "Send a test alert", Run. After the usual check it opens one `hub-health` issue titled
"[drill] Test alert - nothing is wrong" that mentions the owners, comments on it and closes it,
so GitHub sends its e-mail about the mention. It touches no data file. The issue stays readable
by anyone, like every issue of a public repository; it shows the GitHub name, never an e-mail address.
If the run shows as cancelled (a scheduled run queued behind it takes its place), or warns that it
only tidied up an earlier drill left open, no e-mail came from it: run the drill once more.

## Data layout

- `data/installs.csv` - the tracked plugins only, one row per plugin per day:
  `date,plugin,installs`. An empty `installs` means the plugin was not in the feed that day.
- `data/all/YYYY-MM-DD.csv` - every Hub plugin on that day: `plugin,installs`, largest first.
- `data/latest.json` - the most recent day: `{"date", "version", "counts": {slug: installs}}`.
- `data/hourly.csv` - the tracked plugins, one row per plugin per hourly run:
  `time,plugin,installs` with `time` like `2026-10-27T10:37:12Z`. Rows older than 48 hours
  are dropped on each run.
- `data/releases.csv` - one row per version of a watched plugin, for the chart's release markers:
  `date,plugin,version`. `record_releases.py` adds a row, dated that day, whenever both jobs'
  health check sees a version it has not recorded on the Hub; the rows before 2026-11-01 were
  filled in by hand from the merged runelite/plugin-hub pull requests.

Dates are UTC. Running twice on the same day replaces that day's rows; nothing older is
ever removed.

## Running it by hand

Python 3, standard library only:

    python fetch_installs.py
    python fetch_installs.py --hourly
    python -m unittest discover -s tests

To look at the page locally, serve the folder (opening `index.html` as a file will not
load the data):

    python -m http.server 8000

then open http://localhost:8000/.
