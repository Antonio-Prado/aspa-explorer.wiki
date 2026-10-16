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

   Adjust the listen IP (the example uses `192.0.2.10`), the server name, the certificate paths and the Routinator host in `rpki-proxy.conf`. The Content-Security-Policy in `security-headers.conf` allows `connect-src` to the GitLab host for the footer; change or remove it if your project lives elsewhere (and update `HOST` in `site/footer.js`).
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
| `/client-ip` | returns the visitor's address as JSON, for the footer |

The two data endpoints are cached for 2 minutes. The cache key is built on the rewritten URI, so parameters added by a client cannot bypass the cache. TLS to Routinator is verified. Security headers (Content-Security-Policy, `X-Content-Type-Options`, `Referrer-Policy`) come from `security-headers.conf`.

## Releasing

1. Update `CHANGELOG.md` and `site/version.json` (they must match; CI checks it) and the `?v=` parameter on the asset links in the HTML pages.
2. Commit and push to `main`; wait for the pipeline.
3. Deploy the changed files and refresh `build.json`.
4. Tag `vX.Y.Z`, push the tag and create the release with the changelog entry as notes.

## Checks

`make check` runs the same four checks as the CI pipeline: JavaScript syntax (`node --check`), HTML validation (`html-validate`), the nginx configuration test (with a throwaway certificate, on unprivileged ports) and the version consistency check.
