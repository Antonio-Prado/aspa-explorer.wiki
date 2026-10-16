# Deployment

ASPA Explorer is a static page plus an nginx configuration that proxies two endpoints of a Routinator validator. Nothing else is needed on the server.

## Requirements

- nginx (any recent version; HTTP/2 and TLS 1.2+ as configured).
- A Routinator instance whose HTTP(S) port is reachable from the web server, exposing `/jsonext` and `/api/v1/status`.
- A TLS certificate for the host name (for example from Let's Encrypt).

## Steps

1. **Copy the site** to the web root, for example `/usr/local/www/aspa`: everything in `site/`, including `img/`.
2. **Install the nginx files:**
   - `deploy/nginx/aspa.conf` into nginx's `conf.d/`;
   - `deploy/nginx/rpki-proxy.conf` and `deploy/nginx/security-headers.conf` next to `nginx.conf`.

   Adjust the listen IP (the example uses `192.0.2.10`), the server name, the certificate paths and the Routinator host in `rpki-proxy.conf`. The Content-Security-Policy in `security-headers.conf` allows `connect-src` to the GitLab host for the footer, the history and the changes, and to `stat.ripe.net` for the routes seen in BGP; change or remove them if your project lives elsewhere (and update `HOST` in `site/footer.js` and the `DATA_HISTORY` and `DATA_EVENTS` addresses in `site/app.js`, which point to the `history` branch of the public project).
3. **Write the build information** shown in the footer next to `index.html`:

   ```
   sh scripts/build-info.sh > build.json
   ```
4. **Test and reload:** `nginx -t && nginx -s reload`.

## What the nginx configuration does

| Location | Behaviour |
|---|---|
| `/` | serves the static files |
| `/data/aspas.json` | proxies Routinator's `/jsonext?exclude=routeOrigins,routerKeys` |
| `/data/status.json` | proxies Routinator's `/api/v1/status` |
| `/changes.atom` | proxies the Atom feed of the changes from the `history` branch of the public project (GitLab sends it as text with headers of its own: nginx replaces them with `application/atom+xml`) and caches it for 10 minutes |
| `/client-ip` | returns the visitor's address as JSON, for the footer (behind a proxy, see [below](#behind-a-reverse-proxy-or-a-cdn)) |

The two data endpoints are cached for 2 minutes. The cache key is built on the rewritten URI, so parameters added by a client cannot bypass the cache. TLS to Routinator is verified. Security headers (Content-Security-Policy, `X-Content-Type-Options`, `Referrer-Policy`) come from `security-headers.conf`.

## Behind a reverse proxy or a CDN

If the site, or the validator, sits behind a reverse proxy or a CDN, three things need attention:

- **Reaching the validator.** If the validator's public name goes through a proxy that does not forward the validator's API port, point `proxy_pass` in `rpki-proxy.conf` at a name that resolves straight to the validator, and keep `proxy_ssl_name` set to the name on its TLS certificate, so that verification still succeeds.
- **Visitor addresses.** Behind a proxy, nginx sees the proxy's address, so `/client-ip` and the access log would show it instead of the visitor's. Enable the `realip` module: list the proxy's address ranges with `set_real_ip_from`, and set `real_ip_header` to the header the proxy uses to pass the visitor's address. Trust the header only from those ranges.
- **Direct access.** Accept web traffic on the origin only from the proxy's ranges (in the firewall, or with mutual TLS), otherwise the proxy can be bypassed by connecting to the origin directly. Proxy ranges change from time to time, so refresh them automatically.

## Releasing

1. Update `CHANGELOG.md` and `site/version.json` (they must match; CI checks it) and the `?v=` parameter on the asset links in the HTML pages.
2. Commit and push to `main`; wait for the pipeline.
3. Deploy the changed files and refresh `build.json`.
4. Tag `vX.Y.Z`, push the tag and create the release with the changelog entry as notes.

## Checks

`make check` runs the same checks as the CI pipeline: JavaScript syntax (`node --check`), HTML validation (`html-validate`), the nginx configuration test (with a throwaway certificate, on unprivileged ports), the version consistency check, a security lint of the browser code (ESLint rules that forbid `innerHTML`, `eval` and similar) and the unit tests of the ASPA path verification (`make test`). The pipeline also scans the whole git history for secrets with gitleaks (`make secrets`).

## Scheduled jobs

Two jobs run only from pipeline schedules, on the runner of the host that serves the page. Pipeline schedules set the variable `SCHEDULE`; the same jobs can be started by hand from *Build > Pipelines > Run pipeline* with that variable.

| Job | When | What it does |
|---|---|---|
| `host-package-audit` (`SCHEDULE=audit`) | weekly, Monday 06:00 | Runs `pkg audit` on the host, base system included. It fails, and GitLab sends the pipeline-failure email, when an installed package has a known vulnerability for which the repository already offers a fix; vulnerabilities without a fix yet only produce a warning. |
| `aspa-snapshot` (`SCHEDULE=snapshot`) | daily, 06:30 | Logs the number of ASPAs, provider ASes, the split per RIR and the coverage (the ASes seen by the RIPE RIS collectors that have an ASPA) as a run of the project's model experiment (*Analyze > Model experiments*), and in one commit on the protected `history` branch adds the day's row to `history.json`, the day's changes to `events.json` rebuilds `changes.atom` (the Atom feed) and writes `visibility.json` (the ASes of the ASPAs that the RIPE RIS collectors do not see, for the quality checks); the page reads them through the public mirror. The job needs a token that can write to the repository, which `MLFLOW_TOKEN` does. |

**Host setup for the audit.** `pkg audit` reads a vulnerability database that must be refreshed by root. `deploy/freebsd/pkg-audit-refresh` does it daily (cron file `deploy/freebsd/pkg-audit-refresh.cron`) and records the time of the last successful check; the job complains when that check is older than four days. Job logs are visible to project members only, because they list the packages installed on the host.

**Credentials.** The model experiments API does not accept the CI job token, so the snapshot job uses a project access token (scope `api`, role Developer, limited to this project) stored as the masked and protected CI variable `MLFLOW_TOKEN`. It expires after one year: create a new one and update the variable before then.

## Rebuilding the history

`history.json` and `events.json` were first filled from the RIPE NCC RPKI repository archive (`https://ftp.ripe.net/rpki/<ta>.tal/YYYY/MM/DD/output.json.xz`, validated ASPAs from 12 October 2023). `tools/backfill-history.py OUT_DIR` rebuilds the changes between consecutive days and the weekly coverage samples (Python 3.9+, standard library only, about 25 minutes); days with a missing or partial archive are listed in `--skip`. The `events.json` format and its helpers are described at the top of `site/history.js`.

## Repositories and publication

- The **internal project** (`internet_routing_sec/aspa-explorer`, members only) holds the development, the CI, the pipeline schedules, the wiki and the releases.
- The **public project** (`Antonio-Prado/aspa-explorer`) is a read-only mirror: a push mirror copies `main` and the tags on every push (work-in-progress branches stay private); issues, merge requests and CI are switched off there.
- The mirror copies the repository only. The job `publish-release` creates the release in both projects when a `v*` tag is pushed (those tags are protected), and `mirror-wiki` copies this wiki to the public one every day at 06:50 (`SCHEDULE=wiki`).
- Both jobs use `MIRROR_TOKEN`, a project access token of the public project (scopes `api` and `write_repository`, role Maintainer; masked and protected CI variable). The same token is stored in the push mirror's address. It expires after one year: create a new token and update both.
