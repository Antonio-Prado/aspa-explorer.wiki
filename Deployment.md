# Deployment

ASPA Explorer is a static page plus an nginx configuration that proxies three endpoints of a Routinator validator. Nothing else is needed on the server for the page itself; the per-AS API, badges and feeds need a small job, the statistics a few daily jobs, and the optional notifications, shared results and tests on RIPE Atlas two small services (see below).

## Requirements
- nginx (any recent version; HTTP/2 and TLS 1.2+ as configured).
- A Routinator instance whose HTTP(S) port is reachable from the web server, exposing `/jsonext`, `/api/v1/status` and `/api/v1/validity`.
- A TLS certificate for the host name (for example from Let's Encrypt).
- Optional pieces: Node.js 18 or later for the builders of the API and of the adoption numbers (and `bunzip2` for the latter), Node.js 22.13 or later for the notifier, which uses the built-in `node:sqlite`, and for `watch-invalid.mjs`, which uses the built-in WebSocket, and an outgoing port 25 or an SMTP relay for its mail.

## Steps

1. **Copy the site** to the web root, for example `/usr/local/www/aspa`: everything in `site/`, including `img/`.
2. **Install the nginx files:**
   - `deploy/nginx/aspa.conf` into nginx's `conf.d/`;
   - `deploy/nginx/rpki-proxy.conf` and `deploy/nginx/security-headers.conf` next to `nginx.conf`.

   Adjust the listen IP (the example uses `192.0.2.10`), the server name, the certificate paths and the Routinator host in `rpki-proxy.conf`. The Content-Security-Policy in `security-headers.conf` allows `connect-src` to this host and to the hosts the pages ask from the browser (RIPEstat, the RIPE database, RIS Live, Globalping, RIPE Atlas and PeeringDB); nothing asks GitLab, which is not reachable from the Internet: the history and the changes are read from `/api/v1/archive/` on this host (see *The history of the ASPAs* below).
3. **Write the build information** shown in the footer next to `index.html`:

   ```
   sh scripts/build-info.sh > build.json
   ```
4. **Add the optional pieces** you want, described below: [the per-AS API, badges and feeds](#the-per-as-api-badges-and-feeds), [the adoption numbers](#the-adoption-numbers), [the notifications](#notifications-optional) and [the RIPE Atlas service](#the-ripe-atlas-service-optional). Without them the page works, and the endpoints that depend on them answer with an empty or generic reply.
5. **Test and reload:** `nginx -t && nginx -s reload`.

## What the nginx configuration does

| Location | Behaviour |
|---|---|
| `/` | serves the static files |
| `/data/aspas.json` | proxies Routinator's `/jsonext?exclude=routeOrigins,routerKeys` |
| `/data/status.json` | proxies Routinator's `/api/v1/status` |
| `/changes.atom` | proxies the Atom feed of the changes from the `history` branch of the public project (GitLab sends it as text with headers of its own: nginx replaces them with `application/atom+xml`) and caches it for 10 minutes |
| `/as/AS3333` | the same `index.html`: the page reads the AS number from the address |
| `/api/v1/as/<n>`, `/badge/AS<n>.svg`, `/feed/AS<n>.atom` | files built by `scripts/build-api.mjs` in a directory that nginx serves (`/var/db/aspa-gen/current` in the example); an AS without files gets a generic answer (JSON with no ASPA, a *none* badge, an empty feed) |
| `/data/validity/AS<n>/<prefix>` | proxies Routinator's `/api/v1/validity/...` for the origin validation of the routes box |
| `/api/v1/aspas.json`, `/api/v1/aspas.csv`, `/api/v1/quality.json`, `/api/v1/meta.json` | the whole list of ASPAs, every finding of the quality checks and when the files were built, from the same directory as the per-AS files |
| `/api/v1/adoption.json`, `/api/v1/asn-registry.json` | the adoption numbers and the country and registry of every AS number that the registries list as allocated or assigned, files built once a day (`alias` to `/var/db/aspa-gen/` in the example) |
| `/api/v1/counterpart.json` | the other side of the ASPAs: what each provider declares about the customers that name it, a file built once a day (`alias` to `/var/db/aspa-gen/`) |
| `/api/v1/leaks.json`, `/api/v1/validators.json` | the table of valleys and the comparison of validators, files built by the two builders below (`alias` to `/var/db/aspa-gen/`) |
| `/adoption.html` | a permanent redirect to `/statistics.html`, the name of the page before it also held the charts |
| `/api/v1/subscriptions…` | proxies the notifier on its Unix socket (4 KB bodies, 20 requests a minute per visitor) |
| `/api/v1/reports`, `/r/<id>` | the shared results, served by the notifier (the page of a result is `site/report.html`, found through `NOTIFY_SITE_DIR`) |
| `/api/v1/verify` | the check of an AS path against the ASPAs (`?path=3356+1299+680`, `direction=upstream` or `downstream`), answered by the notifier from the ASPAs it reads at every poll; open to other sites, 300 requests a minute per visitor in nginx and 1,200 an hour in the service |
| `/api/v1/atlas/…` | proxies the RIPE Atlas service on its Unix socket |
| `/api/v1/archive/…` | the copy of the history files (see [The copy of the history](#the-copy-of-the-history)) |
| `/api/v1/trends.json`, `/api/v1/resources.json`, `/api/v1/invalid.json`, `/api/v1/incidents.json`, `/api/v1/incidents-history.json`, `/api/v1/incidents/rrc00/<day>.jsonl.gz`, `/api/v1/status-history.json`, `/api/v1/status-months.json`, `/datasets/` | the other files of the statistics, incidents and status pages, built by the jobs below |
| `/client-ip` | returns the visitor's address as JSON, for the footer (behind a proxy, see [below](#behind-a-reverse-proxy-or-a-cdn)) |

The data endpoints (`/data/aspas.json`, `/data/status.json` and the validity check) are cached for 2 minutes. The cache key is built on the rewritten URI, so parameters added by a client cannot bypass the cache. TLS to Routinator is verified. Security headers (Content-Security-Policy, `X-Content-Type-Options`, `Referrer-Policy`) come from `security-headers.conf`.

## The jobs at a glance

The files that nginx serves for the API and the statistics are built by small Node.js jobs, each from its own sources; the sections below describe them. In a browser that allows it (GitLab does) each job in the diagram is a link to its section.

```mermaid
flowchart LR
    R["Routinator"] --> BA["build-api<br>every 15 min"]
    X1["RIS and RouteViews<br>table dumps"] -.-> BL["build-leaks<br>daily"]
    X2["RIR files, CAIDA"] -.-> BAD["build-adoption<br>daily"]
    X3["rpki-client<br>console, Cloudflare"] -.-> BV["build-validators<br>hourly"]
    N["the public site"] -.-> BS["build-status<br>every 15 min"]
    X4["RIS Live"] -.-> BW["watch-invalid<br>every 10 min"]
    X5["RAVEN rtr monitor<br>(an RTR client)"] -.-> BR["build-rtr<br>every 5 min"]
    BA & BL & BAD & BV & BS & BW & BR --> F[("JSON files<br>served by nginx")]
    click BA "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-per-as-api-badges-and-feeds"
    click BAD "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-adoption-numbers"
    click BL "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-valley-and-validator-builders"
    click BV "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-valley-and-validator-builders"
    click BS "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-status-history"
    click BR "https://github.com/Antonio-Prado/aspa-explorer/wiki/Deployment#the-rtr-monitor-optional"
```

## The per-AS API, badges and feeds

`scripts/build-api.mjs` reads the validator's ASPAs (`ASPA_DATA`, by default `http://127.0.0.1:8080/data/aspas.json`, the local listener of the nginx configuration) and the `history` branch files (`events.json`, `visibility.json`), and writes one JSON file, one badge and one Atom feed for every AS that has, or ever had, an ASPA or is named as a provider. It builds into a new directory and switches a `current` symlink, so nginx never sees a half-written build; the last three builds are kept.

```
node scripts/build-api.mjs /var/db/aspa-gen
```

Run it from cron every 15 minutes as an unprivileged user that owns that directory. The script needs `site/history.js` and `site/quality.js` next to it (`../site/` relative to the script). If you do not run it, the AS endpoints still answer with the generic "no ASPA" replies.

## The adoption numbers

`scripts/build-adoption.mjs` builds `adoption.json`: the networks that the RIPE RIS collectors see (RIPEstat `ris-asns`) and how many have an ASPA, by RIR, country and size, and the 100 largest networks. It needs the five delegation files of the RIRs (country and registry of each AS number) and the CAIDA AS Relationships file (customer cones, read with `bunzip2`); both are kept in a cache directory and fetched again when they are older than a day and a month respectively, about 18 MB in all. Run it once a day as the same unprivileged user as the API builder:

```
node scripts/build-adoption.mjs /var/db/aspa-gen/adoption.json /var/db/aspa-gen/cache
```

The same run writes `asn-registry.json` next to it: the country and registry of every AS number that the five registries list as allocated or assigned, seen in BGP or not (about 123,000 numbers), as the country code and one letter for the registry, as in `NLr`. The page uses it for the flag of an AS and to choose the country of the probes of the tromboning measurement (`/api/v1/asn-registry.json`). If the file is missing, the Adoption page shows an error and everything else works. The run also reads the validated ROAs of the validator once a day (`ROA_DATA`, by default the `/json` of Routinator, some 90 MB, searched for the origin ASes and not parsed; AS0 is not a network) to count, for each RIR, country and size, the networks seen in BGP that at least one ROA names as an origin (`roa` and `roa_pct` in `adoption.json`); on a day the ROAs cannot be read the rest is published without them and the page shows a dash. `adoption.json` and `resources.json` have `measured`, the moment of each source, which the page shows in each of its parts (`scripts/build-adoption.mjs`, `scripts/build-resources.mjs`). The sizes come from CAIDA data: keep its acknowledgement (the page and the guide carry it).

## The valley and validator builders

`scripts/build-leaks.mjs` reads the MRT table dumps of the RIPE RIS collectors (`LEAKS_COLLECTORS`, default twenty-one RIPE RIS collectors and twenty-nine of RouteViews, the list `COLLECTORS` at the top of the script: about 45 minutes and 5 GB of downloads in all; a collector whose newest dump is more than a day old is left out and named in `stale`; the RouteViews files are bzip2, read with the system's `bzip2`, and the newest RIB is found in the listing of the month on `archive.routeviews.org`) with the stream reader `scripts/mrt.mjs`, and the CAIDA relationships from the adoption cache. Run it once a day after the adoption builder, with `site/verify.js` next to `scripts/` and `aspa-timeline.mjs` and `build-timeline.mjs` next to the script (see *The timeline of the ASPAs* below), through `scripts/run-leaks.sh`: the page of today first, then the row of the day in the history (the same script with `--day`, from the table dumps of 00:00 UTC of the collectors that the first step read, judged with the ASPAs known at 00:00):

```
sh scripts/run-leaks.sh /var/db/aspa-gen
```

Every route gets the verdict of the downstream procedure (`classify`, the same as `verify()` without the lists of hops): valid only when every hop is attested, unknown when some hop has no ASPA, invalid when the ramps do not meet. `leaks.json` has the `families` of IPv4 and IPv6 as well: routes and address span by verdict (IPv4 in addresses, IPv6 in /48s), origin ASes, average length of the path, and the same by number of ASes in the path. (Until 1.32.0 the routes without ASPA along the path were counted as valid.) `leaks.json` also has, for each collector, the routes it reads, the invalid ones, its feeder networks, the places of valley it sees and the places that only it sees (`collectors`), and the same places told apart by who sees them, RIS only, both or RouteViews only (`comparison`). The Right now page draws them.

Besides `leaks.json`, the same run writes `leaks-by-as.json` (the places of valley that involve each AS, seen by at least three feeders), `leaks-history.json` (one row of totals a day) and `leaks-days/YYYYMMDD.json` (the by-AS file of each of the last 60 days); nginx serves them as `/api/v1/leaks-by-as.json`, `/api/v1/leaks-history.json` and `/api/v1/leaks-by-as/YYYYMMDD.json` (see `deploy/nginx/aspa.conf`).

The history of the valleys can be filled in backwards: `node scripts/build-leaks.mjs OUT_FILE CACHE --day=YYYYMMDD` rebuilds one past day (the table dumps of 00:00 UTC of that day, the ASPAs known at that time, from the timeline of the ASPAs that `scripts/build-timeline.mjs` writes in `timeline.json` next to OUT_FILE, and the newest relationships file in the cache) and writes the document of that day (`leaks-full/YYYYMMDD.json`), its by-AS file and its history line, which has `rule` 2; a day for which a collector has no table dump within an hour of 00:00 UTC is not built; `scripts/backfill-leaks.sh DAYS OUT_FILE [CACHE]` does it for each of the last days that has no file yet (`FORCE=1` builds again the days that already have one, after a change of the collectors). It takes about 45 minutes a day and removes each dump after reading it. A download that the archive cuts, or a dump that does not decompress to its end, is tried again (four attempts, with growing pauses) before the run fails.

`scripts/build-validators.mjs` fetches the ASPAs from the validator, from the second validator of the site (Fort, `FORT_ASPA`: the URL or file of its `output.aspa`), from a second Routinator when there is one (`SECOND_ROUTINATOR`, its address, and `SECOND_ROUTINATOR_NAME`, how the page calls it: its `/jsonext` and `/api/v1/status` are read once each for a run, and a failure leaves it out) and from the JSON exports of rpki-client and compares them; run it every hour:

```
node scripts/build-validators.mjs /var/db/aspa-gen/validators.json
```

If a file is missing, its Statistics section and its line on the Status page show an error and everything else works. The browser also connects to `stat.ripe.net`, `rest.db.ripe.net`, `api.globalping.io`, `atlas.ripe.net`, `www.peeringdb.com` and `wss://ris-live.ripe.net` (the `connect-src` of the content security policy in `deploy/nginx/security-headers.conf`).

## The incidents pipeline

The **Incidents** page has its own small pipeline on the host. The service `aspa_stream` (`deploy/freebsd/aspa_stream`, installed as `/usr/local/etc/rc.d/aspa_stream`, with `aspa_stream_enable="YES"`) runs `tools/data_scripts/stream.py` as an unprivileged user and writes one file for each UTC hour, `records_<epoch>.jsonl.gz`, in `/var/db/aspa-data/incoming` (about 1 GB a day). The hourly job `scripts/run-incidents.sh` (cron, as the same user, five minutes past each hour, under `lockf`) moves the closed files, refreshes the ROAs from Routinator when they are older than six hours and points the detector at the newest CAIDA relationships of the adoption job, runs `incident-rs` (or `tools/data_scripts/incident.py` without it; both keep their state between runs), and then runs `scripts/build-incidents.mjs`, which writes `/var/db/aspa-gen/incidents.json` (aggregates, served as `/api/v1/incidents.json`) and a file with the verdict of each incident that is not published. Its last step runs `scripts/build-incidents-history.mjs` (copy it next to `build-incidents.mjs`): it reads every incident file that is kept (`/var/db/aspa-data/archive`, and the working directories of the backfill linked in `/var/db/aspa-data/blocks/`, see `MAINTAINING.md`), puts each incident on the day it ended, and writes `/var/db/aspa-gen/incidents-history.json` (served as `/api/v1/incidents-history.json`) and a gzipped file of the incidents of each day in `/var/db/aspa-data/days/rrc00/` (served as `/api/v1/incidents/rrc00/<day>.jsonl.gz`). A file is read once; the first run reads them all. It needs `python3.12` and `py312-websocket-client` (`pkg install py312-websocket-client`). An hour of updates takes `incident-rs` well under a minute; the job takes a lock so that two runs never share the state. The chart of every day leaves out the day that is going on. The record files are kept 3 days and the incident files 30. The collectors that have no recorder are shown from their backfill alone: make a directory `/var/db/aspa-data/collectors/<collector>/` with links to the working directories of that collector (each with `archive/`, `days.jsonl` and `cache/` with the CAIDA files of its months; copy them to the host when the worker runs elsewhere), install `scripts/run-incidents-collectors.sh` and `scripts/build-incidents-collectors.mjs`, and run the first every hour under its own lock (the cron line is in its first lines). It writes `/api/v1/incidents-history-<collector>.json`, the files of the days and `/api/v1/incidents-collectors.json`, the list that the page offers; `deploy/nginx/aspa.conf` has the three locations.

Copy `stream.py`, `incident.py`, `extra_detectors.py` (imported by `incident.py`) and `run-incidents.sh` to `/usr/local/libexec/aspa-data/` when they change, and `build-incidents.mjs` (with `build-leaks.mjs`, which it imports) and `rib-links.mjs` (with `mrt.mjs`) to the scripts directory of `aspa-gen`; restart `aspa_stream` after a change to `stream.py`. The data scripts are a corrected copy of the research scripts of the project (`data_scripts`), with the extensions of `extra_detectors.py`: keep the common part in step.

**The timeline of the ASPAs.** The incidents and the valleys of the past are judged with the ASPAs known at the time, from a timeline kept in `/var/db/aspa-gen/timeline.json`: the changes of the `history` branch with the time each one was first seen and the time of the look before it (`scripts/aspa-timeline.mjs`). `scripts/build-timeline.mjs` (copy both to the `aspa-gen` scripts directory, with `scripts/data/archive-times.json`, the time each daily file of the RIPE NCC archive says it was generated at, in a `data/` directory next to them) writes it: the first time from the events of the archive and all the commits of the hourly job, then only the new commits, read from the GitLab API of the public project; `run-incidents.sh`, `run-incidents-collectors.sh` and `run-leaks.sh` run it before the builders. The hourly job of the `history` branch (`log-snapshot.mjs --history-only`) commits at every run, with the file `look.json` alone when nothing changed: each commit is a look for the timeline, `look.json` says the time of the data that the look read (`looked`, `data`, `aspas`), and the ASPAs are known until that time less ten minutes (forty minutes before the commit for the commits of before 26 November 2026, which do not say it). At each run the whole document is checked against the events (the state of every day, the commits in an unbroken chain, the archive period unchanged) and nothing is written when a check fails; `build-timeline.mjs` also refuses a commit that is not later than the one before it. A timeline of another version is refused: remove the file and run `build-timeline.mjs`, which builds it from the first commit; `build-incidents-history.mjs` then reads again, once, the files of the days of the job. The builders refuse a timeline that was last checked more than three hours ago and one of another version, and then keep what they published before: they never judge with something else. A rule of the builders that changes (`RULE` in `build-incidents.mjs`) makes `build-incidents-history.mjs` read every file again, the files never read first and the newest first, some hundreds of files a run: until it is done the document says how many files are still of the rule before (`files_of_the_rule_before`), and the page says so.

**The false positives.** `tools/false-positives` builds the figures of the page *False positives* (`site/data/false-positives.json`, with no AS number): `dump-places.mjs` checks every route of the table dumps of 00:00 UTC against the two states of the ASPAs around that time (from the timeline), `merge-places.mjs` puts together two runs over different collectors, `robust.mjs` keeps the places that are Invalid with both, `classify.mjs` follows each place for 30 days and sorts it, and `summary.mjs` writes the aggregate. It reads the timeline, `events.json` and `history.json`, `adoption.json`, the CAIDA relationships and organisations files and the IRR databases, from `FP_DATA`. The dates of the sources are written in `site/false-positives.html` and must be changed there when it is run again with other files; the README of the directory has the steps.

**The archive of the IRR databases.** The table of the route objects of the Incidents page reads a daily archive of the IRR databases of the five RIRs, the authoritative ones only: `tools/irr-archive/fetch-irr.sh` (with `irr-index.awk` and `irr-canon.py` in the same directory and `python3.12`), run by cron twice in the evening (the second run only fills in what failed), keeps their route, route6, aut-num, as-set and route-set objects in one folder a day, `YYYY/MM/DD/`, with checksums, and an index of the route objects in canonical form (`index.tsv.gz`), about 60 MB a day. `build-incidents.mjs` reads it from `IRR_ARCHIVE` (copy `irr-registered.mjs` next to it) and keeps the verdicts of each snapshot in `IRR_CACHE` (the `cache/irr` folder of the generated files by default), so that a run reads again only the snapshot that has new incidents; without the archive every hijack and more specific is counted as not covered. The table of the AS-SET (*And with the AS-SET of the network that sent them?*) is `irr-asset.mjs` (copy it too, with `build-counterpart.mjs`, which it imports, and `site/irr.js` in the sibling `site/` directory): for the first incidents of a snapshot it reduces the as-set and aut-num objects of that folder, and the PeeringDB copy of that day at CAIDA, to a table in `IRR_SET_CACHE` (default `cache/irr-set`, about 12 MB a day, read again by every run), and keeps there the verdict of each incident; the first run of a snapshot takes a few minutes more.

**incident-rs.** `tools/incident-rs` is the same detector in Rust (see its README), some ten times faster in half the memory, and it is the one that finds the incidents: step 3 of the job runs `incident-rs run` in `/var/db/aspa-data/work` when the binary is there and `work/` has its state (`active_state.rs.bin`), `incident.py` otherwise. To set it up: build it on the host (`pkg install rust`, then `cargo build --release --locked` in `tools/incident-rs`), copy the binary as `incident-rs` and `ref/compare_incidents.py` and `ref/export_state.py` next to `incident.py`, and bring the state of `incident.py` over once, while the job is not running:

```
cd /var/db/aspa-data/work
python3.12 /usr/local/libexec/aspa-data/export_state.py --code /usr/local/libexec/aspa-data active_state.pkl state.jsonl
/usr/local/libexec/aspa-data/incident-rs import-state state.jsonl && rm state.jsonl
```

The backfill (`tools/backfill/backfill.py`) uses `code/incident-rs` in the same way when it is there, and brings over the state of a block that `incident.py` began. Its workers run on several hosts, one working directory for each collector of RIPE RIS (`--collector`); a host without Node.js reads the table with `rib_links.py`, and a day is not begun with less than `BACKFILL_MIN_FREE_MB` (1200) of free space. On a machine with several workers they start again after a reboot (`tools/backfill/start-workers.sh` and `backfill-workers.service`, from the list in `~/workers.conf`, a collector and its limit of memory on each line), and a machine that can reach the host sends its archives by itself: `tools/backfill/ship-to-aspa.sh`, from a systemd timer every half hour, with a key that on the host can do that alone (the forced command `tools/backfill/receive.py` lets through only an rsync that receives into the two directories of the archives). `MAINTAINING.md` has the details.

## The copy of the history

The pages read the history of the ASPAs (`history.json`, `events.json`, `visibility.json`) from `/api/v1/archive/`, not from GitLab, which is not reachable from the Internet. `scripts/fetch-archive.mjs` copies the three files from the `history` branch every ten minutes (cron, as an unprivileged user, into `/var/db/aspa-gen/archive` in the example) and nginx serves them (`location ~ ^/api/v1/archive/...`).

On an instance of your own the history branch of this project is not reachable: build the files with `tools/backfill-history.py` (see [Rebuilding the history](#rebuilding-the-history)) and `scripts/log-snapshot.mjs`, serve them, and point `ASPA_BRANCH` (build-api), `ARCHIVE_PROJECT` (fetch-archive), `TRENDS_EVENTS` (build-trends) and the `/changes.atom` location at them.

## The status history

`scripts/build-status.mjs` runs the checks of the status page (the same code, `site/status-checks.js`, which must be at `../site/status-checks.js` from the script) against the public site and adds one sample to a JSON file; run it every 15 minutes as an unprivileged user:

```
node scripts/build-status.mjs /var/db/aspa-gen/status-history.json [BASE_URL]
```

A sample is the time (seconds since the epoch) and one letter for each part, in the order of the `checks` list of the file: `o` (OK), `l` (late), `d` (down) or `-` (not checked). Samples older than 90 days are dropped; when the list of checks changes, the old letters are kept by the `id` of each check. A moment with no sample (the job did not run) is a gap in the chart, not a green cell. A period that was not measured can be declared in the file as `"assumed": {"from": ..., "to": ...}` (seconds); the page then says that the parts are taken as OK in it.

nginx serves the file as `/api/v1/status-history.json` (see `deploy/nginx/aspa.conf`); the *Over time* chart of the status page reads it. If the file is missing, the chart says so and the rest of the page works.

## The resources and the invalid announcements

`scripts/build-resources.mjs` follows the AS numbers from the delegation files to the ASPAs: allocated, advertised in BGP (the ASes of RIPEstat, `ris-asns`) and with an ASPA, by RIR, region and economy, by year of allocation and width of the number, and the customers and providers of ASPAs that are not allocated. It reads the delegation files from the cache of the adoption builder and the World Bank open data (population, Internet users, regions; cached for 30 days; without them the figures per user are left out). Run it once a day after the adoption builder:

```
node scripts/build-resources.mjs /var/db/aspa-gen/resources.json /var/db/aspa-gen/cache
```

`scripts/build-counterpart.mjs` asks the other side of the ASPAs. For every pair of customer and provider that an ASPA declares it reads the `aut-num` object of the provider in the daily copies of the routing registries (RIPE, ARIN, APNIC, AFRINIC, LACNIC, JPIRR, NTTCOM and TC, in this order of preference: the first registry with a policy is the one that counts), the relationships of CAIDA as the adoption job wrote them (`relations.json` next to the output, or the second argument) and, for the pairs that neither confirms, the exchange points where both networks are, from the API of PeeringDB (two requests; when it refuses them, from its daily copy at CAIDA). The dumps are read as they are downloaded, nothing is kept on disk; a run takes about two minutes. It needs `site/irr.js` next to it (`../site/` relative to the script). A source that does not answer after three requests is left out and named in `missing`; the file is not written only when no registry at all could be read. The script asks for IPv4 addresses first: on a host without IPv6 a registry with an AAAA record was at times tried there first and given up. Run it once a day after the adoption job:

```
2 6 * * * node scripts/build-counterpart.mjs /var/db/aspa-gen/counterpart.json >/var/db/aspa-gen/counterpart.log 2>&1
```

`scripts/watch-invalid.mjs` listens to the RIPE RIS Live stream for about nine minutes (`SECONDS`, the second argument), checks every announcement with the downstream verification and counts it by hour, origin AS and prefix; the days go in `invalid-days/YYYYMMDD.json` (kept 14 days) and the report of the last 14 days in `invalid.json`. Run it every ten minutes as an unprivileged user; it needs about a twentieth of a core for the whole stream (`WATCH_HOSTS` limits it to some collectors):

```
node scripts/watch-invalid.mjs /var/db/aspa-gen 540
```

nginx serves `resources.json` and `invalid.json` under `/api/v1/` (see `deploy/nginx/aspa.conf`). If a file is missing, its section of the Adoption or of the Right now page says so and everything else works.

Three more builders: `scripts/build-trends.mjs` (once a day: the networks with an ASPA month by month, `trends.json`, read by the Adoption page and by `/embed.html`), `scripts/build-dataset.mjs` (once a month: the dated snapshot under `/datasets/`) and `scripts/build-root-sites.mjs` (run by hand: `site/data/root-sites.json`, the instances of the DNS root servers whose place is confirmed, for the check of the probes of the tromboning test).

## Notifications (optional)

The notifier (`notifier/main.mjs`) polls the ASPA data every ten minutes (and the by-AS valleys file, read from `LEAKS_BY_AS`, default `http://127.0.0.1:8080/api/v1/leaks-by-as.json`, for the subscriptions that ask for places of valley; an older database gets the `leaks` column by itself), announces a change when two polls in a row show it, and sends it to the subscribers; it also serves the subscription API and the shared results on the Unix socket `/var/run/aspa-notify/notify.sock` (`NOTIFY_SOCKET`, set by the rc script; without it, on `127.0.0.1:8090`). It needs Node.js 22.13 or later (it uses the built-in `node:sqlite`), runs as an unprivileged user and keeps its data (subscriptions, a secret for the links, the DKIM key) in one directory.

1. Create a service user and a data directory it alone can read (`/var/db/aspa-notify`, mode 700).
2. Install `notifier/*.mjs`, `site/history.js` and `site/verify.js` so that `notifier/` and `site/` are siblings, for example in `/usr/local/libexec/aspa-notify/`.
3. **Mail.** Generate a DKIM key (`openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out dkim.key` in the data directory, mode 600) and publish three DNS records for the sending domain: an SPF TXT record that authorizes the server (`v=spf1 ip4:<server address> -all`), a TXT record `<selector>._domainkey.<domain>` with `v=DKIM1; k=rsa; p=<public key>` (the public key is `openssl pkey -in dkim.key -pubout -outform DER | base64`), and a DMARC TXT record at `_dmarc.<domain>` (for example `v=DMARC1; p=none`). The messages are handed to the local `sendmail` (dma on FreeBSD), which delivers them directly, so the server must be allowed to connect to port 25; a reverse DNS name that matches the sending domain helps delivery.
4. **Service.** On FreeBSD copy `deploy/freebsd/aspa_notify` to `/usr/local/etc/rc.d/`, add `aspa_notify_enable="YES"` to `/etc/rc.conf` and `service aspa_notify start`. The variable that names the service user is `aspa_notify_runas`: it must not be called `aspa_notify_user`, because `rc.subr` would then run `daemon` itself as that user and the pid file could not be written.
5. **nginx.** The `/api/v1/subscriptions` location of `deploy/nginx/aspa.conf` forwards the visitor's address in `X-Real-IP`; the notifier trusts it only because it listens on a Unix socket in a directory of the group of nginx (setgid, made by the rc script), which no other local process can reach: an empty `aspa_notify_socket` (or `aspa_atlas_socket`) in `rc.conf` goes back to the port on 127.0.0.1, which every local process can reach, and then the upstreams at the top of `deploy/nginx/aspa.conf` must name the ports.

The people who run a cache that the site follows can be told of the anomalies of their own cache. After they agreed, as the user of the notifier: `node notifier/contact.mjs add noc@example.net CACHE_ID...` with the ids of the list of the caches (`list` and `remove ADDRESS` are the other commands; `NOTIFY_DB` when the database is elsewhere; `--note TEXT` adds a paragraph of its own to the first message, for what is to be said of those caches in particular, and `--quiet` sends no first message). The running service sends a first message that says what will come, then the anomalies that it tells the operator, for those caches only, at most three messages in 24 hours and a fourth that says so; every message has the link to stop them. The public form cannot make such a subscription.

The settings are environment variables listed at the top of `notifier/main.mjs`: the database and key paths, the DKIM selector and domain, the sender and reply-to addresses, the site address, the data address and the polling interval. Webhooks are called only on `https` addresses whose host name resolves to public addresses (no address literals, no private or reserved ranges, no redirects; it gives up after five seconds of silence or 15 seconds in all); the connection goes to the address that was checked. Limits: 10 subscription requests an hour per visitor (an IPv6 /64 is one visitor), 20 working subscriptions per address, three confirmation messages a day to one address from one network, 500 per AS, at most 24 messages about changes a day for one subscription, and a few hundred messages an hour overall; unconfirmed requests are deleted after two days, and an address whose domain has no mail server on the public Internet is refused (`400`: no such domain, a domain that takes no mail, a mail server on a private network). When the name servers give no answer, a failure of theirs or nothing in five seconds, the lookup is made a second time, and if that fails too the answer is a `503` that says to try again in a moment: it says nothing about the domain. A message that cannot be delivered is tried again after 10 minutes, 30 minutes, 1 hour and 2 hours and dropped after two days; a subscription, e-mail or webhook, that fails five deliveries in a row is switched off, and deleted after thirty days. The logs are in `/var/log/aspa-notify.log` and carry no addresses. `GET /api/v1/subscriptions/health` tells whether the last reads of the data worked; the status page uses it. Through the web server it says only that; asked on the host itself, it also gives the queue and the counts of subscriptions and reports.

A subscription and the announcement of a change, as a UML sequence diagram: the address is confirmed first, and a change is announced only when it is seen twice, so that a flap does not send mail.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant B as :Browser
    participant N as aspa.ping6.it :nginx
    participant S as :notifier
    participant R as rpki.ping6.it :Routinator

    V->>B: choose an AS, an e-mail address or a webhook
    B->>+N: POST /api/v1/subscriptions
    N->>+S: the same request
    alt e-mail
        S-->>V: mail with a confirmation link (DKIM-signed)
        V->>S: opens the link (the subscription becomes active)
    else webhook
        S->>V: POST verification, a random challenge in a header
        V-->>S: 2xx and the challenge as JSON (the secret is shown once)
    end
    S-->>-N: answer
    N-->>-B: answer

    loop about every 10 minutes
        S->>+R: read the ASPAs
        R-->>-S: valid ASPA objects
        S->>S: compare with the previous reading, a change seen twice is real
        opt a change that concerns a subscribed AS
            S-->>V: mail, or a webhook signed with HMAC-SHA256
        end
    end
```

## The RIPE Atlas service (optional)

The tromboning test can create its traceroutes on RIPE Atlas, with the credits of an account of yours. `atlas/main.mjs` listens on the Unix socket `/var/run/aspa-atlas/atlas.sock` (`ATLAS_SOCKET`, set by the rc script; without it, on `127.0.0.1:8095`, `ATLAS_PORT`) and reads the key of the account (permission to schedule measurements) from a file that only its user can read (`ATLAS_KEY_FILE`). It checks that the target is inside a prefix that the AS announces, chooses the probes and creates the measurements, within six tests an hour for each visitor (an IPv6 /64 is one visitor), 150 measurements a day in all (a refused request does not count) and three at a time; the browser reads the results from RIPE Atlas itself. Install `atlas/` and `site/traceroute.js` so that `atlas/` and `site/` are siblings, run it as an unprivileged user (on FreeBSD with `deploy/freebsd/aspa_atlas`) and route `/api/v1/atlas/` to it as in `deploy/nginx/aspa.conf`. Without it the test uses Globalping only.

## The RTR monitor (optional)

A router does not read the JSON export of the validator: it keeps an RTR session with it. The section *The validator as a router sees it* of the Right now page, the check *RTR session with the validator* of the status page and the alerts on its anomalies come from the telemetry of an independent RTR client, `raven rtr monitor` of [RAVEN](https://github.com/nokia/bgp-routing-security-monitor) (Nokia, BSD-3-Clause, a Go program: build it from its source at a tagged version with `go build ./cmd/raven`). It connects to the RTR port of the validator (RTR version 2 carries the ASPAs; for Routinator, `rtr-listen`, which should be reachable from this host and from nothing else), writes one NDJSON record for each session event, sync and anomaly of its detector, keeps the baseline of the detector in a JSON snapshot and can expose Prometheus metrics on a local port. Run it as an unprivileged user that owns its directory (on FreeBSD with `deploy/freebsd/raven_rtr`, which sets the cache, the files in `/var/db/raven` and the metrics on `127.0.0.1:9595`); the directory must be readable by the user of the builders.

`scripts/build-rtr.mjs` sums the telemetry up as one JSON; run it every five minutes as the user of the other builders:

```
node scripts/build-rtr.mjs /var/db/aspa-gen/rtr.json
```

Environment: `RTR_TELEMETRY` (the NDJSON file, default `/var/db/raven/rtr-telemetry.ndjson`), `RTR_METRICS` (the Prometheus endpoint, default `http://127.0.0.1:9595/metrics`; empty to do without it, and then the session is judged from the last event of the file), `ASPA_DATA` (the JSON export, whose count of ASPAs is put next to the one over RTR) and `RTR_CACHE` (the name of the cache shown on the page). nginx serves the file as `/api/v1/rtr.json` (see `deploy/nginx/aspa.conf`). The detector says nothing before it has seen 100 syncs; after a week or so of telemetry, `raven rtr seed-baseline --input <the NDJSON file> --output <the snapshot>` builds its baseline from what was recorded, so that a restart does not start from zero. Without the monitor the section, the check and the alerts say that the data is not available, and everything else works.

Several caches can be followed, one monitor for each: name the profiles in `rc.conf` (`raven_rtr_profiles="routinator cloudflare"`, with `raven_rtr_<profile>_cache` and `raven_rtr_<profile>_prometheus` for each; every profile gets its own directory under `/var/db/raven`, log and pid file) and give the builder the list of the caches in `RTR_CACHES`, a JSON array or the path of a file with one (`deploy/freebsd/rtr-caches.json.example`: id, name, host, the NDJSON file and the metrics endpoint of each, what the table says of it, `operator`, `asn`, `country` (two letters, for the flag in the table), `place` when an operator has two caches, `software`, and its version either as `version_url`, an address where the software tells it (Routinator answers at `/version`), or as `version`, written by hand, and optionally a `note` shown under its row and `mute`, the measures of its syncs, or the faults of its session such as `protocol_error`, that the alerts leave out, for a cache with a known fault that would be told every day; the file says them in `alerts_muted`). The first of the list is the validator of the site, whose figures are the top-level fields of `rtr.json`; the others can be a second validator of the site with different code (Fort 1.7.0 or later, `deploy/freebsd/fort-config.json.example`: its own user with `fort_user` in `rc.conf`, the TALs fetched once with `fort --init-tals`, which asks to accept ARIN's RPA, `server.max-rtr-version` raised to 2 because it defaults to 0, RTR on a port of its own open to the host of the site only) and references, such as the caches that an operator runs for its own routers (the Routinator of AS59715, profile `as59715`, by its IPv4 address, and its Fort, `as59715_fort`, RTR version 1 and VRPs only; the two caches of Connesi S.p.A. and the two of Karsolink) and the public RTR servers of level66.network (`rpki.level66.services:3323`) and of DaKnObNET in Zurich (`r3k.zrh2.v.rpki.daknob.net:3323`), all RTR version 2 with the ASPAs, and of DaKnObNET in Amsterdam (`rcgr.ams1.v.rpki.daknob.net:3323`, rpki-client with StayRTR) and of Cloudflare (`rtr.rpki.cloudflare.com:8282`, RTR version 1), which speak an older version of RTR and therefore carry no ASPA, and all of them are in `caches`, fourteen today. A cache that an operator runs for its own routers and opens to the address of the site is added in the same way (a profile, an entry in the list, its id in the two expressions and a `.metrics` location of `deploy/nginx/aspa.conf`, a Prometheus port of its own); the monitor of one profile starts with `raven_rtr start <profile>`. The builder also sets each cache next to the others (`apart` in `rtr.json`: the VRPs and ASPAs it holds more or fewer than the median of the other caches that are up, and `beyond` when that is more than a thousand VRPs or twenty ASPAs), which the page shows and the notifier tells after three hours. The monitor asks for RTR version 2 and, when a cache refuses it, goes on with a lower version and asks again every hour: the builder lists these refusals among the session events as probes and leaves them out of the anomalies. `raven_rtr_<profile>_rtr_version` in `rc.conf` (default `auto`, which negotiates from 2 down) pins a monitor to one version: the monitor of Cloudflare's server has `1`, which the server speaks, because the negotiation went from 2 straight down to 0, where End of Data carries no intervals, and asked again for version 2 every hour. The first line of an alert on a cache names its machine: host name, IP address and port of the session. A cache that the monitor reaches by name has the addresses that the name had when the alert was queued, and a name that cannot be looked up within five seconds is written with its port, without the address; `rtr.json` has an `endpoint` for each cache, what the monitor dials, the same text that every line of the cache's telemetry has. A record that the monitor could not read (error 0 of RFC 8210, which RAVEN reports from its main of 19 November 2026) is a `protocol_error` anomaly of `rtr.json` that says how many as `unreadable`.

## Behind a reverse proxy or a CDN

If the site, or the validator, sits behind a reverse proxy or a CDN, three things need attention:

- **A spare validator.** `rpki-proxy.conf` sends a request that the validator fails or does not answer within five seconds to `@rpki_second` in `aspa.conf`: a second Routinator (the upstream `rpki_second`, with `proxy_ssl_name` and `Host` set to its name), through the same two-minute cache and with the header `X-ASPA-Validator` on the response, and only when that fails too to `@rpki_stale`, the last copy of the first. The second validator is asked only then; its own `Cache-Control` is ignored and hidden. The id of a new RTR cache also goes in the two location patterns of `/api/v1/rtr/` and gets a `.metrics` location.
- **Reaching the validator.** If the validator's public name goes through a proxy that does not forward the validator's API port, point `proxy_pass` in `rpki-proxy.conf` at a name that resolves straight to the validator, and keep `proxy_ssl_name` set to the name on its TLS certificate, so that verification still succeeds.
- **Visitor addresses.** Behind a proxy, nginx sees the proxy's address, so `/client-ip` and the access log would show it instead of the visitor's. Enable the `realip` module (`deploy/nginx/realip.conf.example` has the lines): list the proxy's address ranges with `set_real_ip_from`, and set `real_ip_header` to the header the proxy uses to pass the visitor's address. Trust the header only from those ranges.
- **Direct access.** Accept web traffic on the origin only from the proxy's ranges (in the firewall, or with mutual TLS), otherwise the proxy can be bypassed by connecting to the origin directly. Proxy ranges change from time to time, so refresh them automatically.

## Releasing

1. Update `CHANGELOG.md`, `site/version.json`, `CITATION.cff` (version and date) and the version of `site/api/openapi.json` (they must match; CI checks it) and the `?v=` parameter on the asset links in the HTML pages.
2. Commit and push to `main`; wait for the pipeline.
3. Deploy the changed files and refresh `build.json`. If a script or a style changed, change its `?v=` too: a CDN in front of the site keeps assets by address and would keep serving the old file. Copy to the host the files that the builders and the notifier use.
4. Tag `vX.Y.Z` and push the tag after the pipeline of `main` is green: the pipeline creates the releases in both GitLab projects and on GitHub, with the changelog entry as notes.

## Checks
`make check` runs the same checks as the CI pipeline: JavaScript syntax (`node --check`), HTML validation (`html-validate`, every page), the validation of the OpenAPI schema of the API (`make openapi`: Redocly on `site/api/openapi.json`, with the rules of `redocly.yaml`), the nginx configuration test (with a throwaway certificate, on unprivileged ports), the version consistency check, a security lint of the browser code (ESLint rules that forbid `innerHTML`, `eval` and similar) and the unit tests (`make test`): the ASPA path verification, the API and adoption builders, the evidence and traceroute readings, the checks of the status page and the notifier. The pipeline also scans the whole git history for secrets with gitleaks (`make secrets`) and runs the accessibility test (`make a11y`: axe-core and a check at 320 px on every page, in the light and the dark theme), which also runs on GitHub. The *Checks* workflow on GitHub runs the same checks, without the nginx test, on each push and pull request.

## Scheduled jobs

Four jobs run only from pipeline schedules (times in Rome time), on the runner of the host that serves the page. Pipeline schedules set the variable `SCHEDULE`; the same jobs can be started by hand from *Build > Pipelines > Run pipeline* with that variable.

| Job | When | What it does |
|---|---|---|
| `host-package-audit` (`SCHEDULE=audit`) | weekly, Monday 06:00 | Runs `pkg audit` on the host, base system included. It fails, and GitLab sends the pipeline-failure email, when an installed package has a known vulnerability for which the repository already offers a fix; vulnerabilities without a fix yet only produce a warning. |
| `aspa-snapshot` (`SCHEDULE=snapshot`) | daily, 06:30 | Logs the number of ASPAs, provider ASes, the split per RIR and the coverage (the ASes seen by the RIPE RIS collectors that have an ASPA) as a run of the project's model experiment (*Analyze > Model experiments*), and in one commit on the protected `history` branch adds the day's row to `history.json` and the day's changes to `events.json`, rebuilds `changes.atom` (the Atom feed) and writes `visibility.json` (the ASes of the ASPAs that the RIPE RIS collectors do not see, for the quality checks); the pages read them from `/api/v1/archive/`, a copy that `fetch-archive.mjs` makes on the host every ten minutes. The job needs a token that can write to the repository, which `MLFLOW_TOKEN` does. |
| `history-refresh` (`SCHEDULE=history`) | hourly, at minute 20 | Runs `scripts/log-snapshot.mjs --history-only`: only the `history` branch, so that a new ASPA shows in the history of its AS and in the Atom feed within the hour and not the next morning. It replays the state of the day before, adds the day's changes to `events.json`, rebuilds `changes.atom` and updates the day's row in `history.json`, keeping the coverage figures that the daily run wrote in it. It makes no model experiment run and no RIPEstat call. It commits at every run, with `look.json` alone when nothing changed (the time of the data that the look read, which the timeline of the ASPAs needs). An ASPA that appears and disappears between two runs leaves no event. It needs the same token as the snapshot. |
| `mirror-wiki` (`SCHEDULE=wiki`) | daily, 06:50 | Copies the wiki of the internal project to the public mirror and to the wiki of the GitHub copy (with the deploy key of `github-mirror`; the GitLab image sizes `{height=N}` become HTML sizes and the GitLab table of contents is dropped on the way). It can be run at once by starting a pipeline with that variable. |

**On the host, outside the CI.** Several things run on the server itself, as unprivileged users: from `cron`, the builders of the per-AS files and of the status history (every 15 minutes), the live watcher of the invalid announcements and the copy of the history (every ten minutes), the comparison of the validators (every hour), the adoption numbers and the AS registry, the valleys, the numbers over time, the resources and the incidents (once a day) and the dated snapshot (once a month); from `rc`, the notifier, the RIPE Atlas service and the recorder of the Incidents page. After a change to a file that they use, copy it to the host with the site modules it requires, and restart the service that uses it.

**Host setup for the audit.** `pkg audit` reads a vulnerability database that must be refreshed by root. `deploy/freebsd/pkg-audit-refresh` does it daily (cron file `deploy/freebsd/pkg-audit-refresh.cron`) and records the time of the last successful check; the job complains when that check is older than four days. Job logs are visible to project members only, because they list the packages installed on the host.

**Credentials.** The model experiments API does not accept the CI job token, so the snapshot job (and the hourly history job, which writes to the branch) uses a project access token stored as the masked and protected CI variable `MLFLOW_TOKEN`. It expires after one year: create a new one and update the variable before then.

## Rebuilding the history

`history.json` and `events.json` were first filled from the RIPE NCC RPKI repository archive (`https://ftp.ripe.net/rpki/<ta>.tal/YYYY/MM/DD/output.json.xz`, validated ASPAs from 12 October 2023). `tools/backfill-history.py OUT_DIR` rebuilds the changes between consecutive days and the weekly coverage samples (Python 3.9+, standard library only, about 25 minutes); days with a missing or partial archive are listed in `--skip`. The `events.json` format and its helpers are described at the top of `site/history.js`.

## Repositories and publication

- The **internal project** (members only) holds the development, the CI, the pipeline schedules, the wiki and the releases.
- The **public project** (`Antonio-Prado/aspa-explorer`) is a read-only mirror: a push mirror copies the protected branches, `main` and `history`, and the tags on every push (work-in-progress branches stay private); issues, merge requests and CI are switched off there.
- The mirror copies the repository only. The job `publish-release` creates the release in both projects when a `v*` tag is pushed (those tags are protected), and `mirror-wiki` copies this wiki to the public one and to GitHub every day at 06:50 Rome time (`SCHEDULE=wiki`).
- **GitHub** (`Antonio-Prado/aspa-explorer`) is the copy where outsiders open issues and send pull requests. The job `github-mirror` (`scripts/mirror-github.sh`) force-pushes `main` and each tag to it with a deploy key that can write to that repository only; the GitHub workflow `release.yml` makes a release for each tag, which Zenodo archives. The links of the README point at the GitHub wiki, which is reachable from outside the department.
- Both jobs use `MIRROR_TOKEN`, a project access token of the public project kept as a masked and protected CI variable. It expires after one year, together with the token of the push mirror: renew both.

## Logs of the web server

The access and error logs of nginx hold the address of every visitor. They are rotated every day at midnight, compressed and kept 365 days, then deleted: copy `deploy/freebsd/newsyslog-nginx.conf` to `/usr/local/etc/newsyslog.conf.d/aspa-nginx.conf` (check it with `newsyslog -nv`; the hourly `newsyslog` of `/etc/crontab` does the rest). The guide says so in *What is kept*; if the period changes, change both. The notifier log has no addresses (only the numbers of the subscriptions).