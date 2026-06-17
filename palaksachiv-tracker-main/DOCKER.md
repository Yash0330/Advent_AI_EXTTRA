# Docker / Nginx hosting guide

This repo ships a multi-stage Dockerfile that builds the Vite SPA and serves it
with Nginx (HTTP/2, HTTPS, gzip + brotli, SPA history fallback, health check).
The Supabase backend stays where it is — the container only serves the static
frontend bundle and talks to Supabase from the browser.

## What gets built

```
Dockerfile                # 2-stage: node:20-alpine -> fholzer/nginx-brotli
docker-compose.yml        # one-command run, mounts certs, maps :8080/:8443
docker/nginx/nginx.conf   # top-level nginx config (loads brotli modules)
docker/nginx/default.conf # site config: TLS, SPA fallback, /healthz, compression
docker/nginx/certs/       # TLS material lives here (git-ignored)
.dockerignore             # keeps node_modules, .git, certs etc. out of the build
```

Image size after build: ~50–80 MB. Node is not shipped to production.

## How Vite env vars work here

`VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are **inlined into the
JS bundle at build time** by Vite. They are passed into the Docker builder as
`--build-arg` (or via Compose's `args:` block) and read from your `.env` file.

If you rotate the Supabase anon key, **rebuild the image** (`docker compose
build --no-cache app`).

---

## Quick start — Windows (PowerShell, Docker Desktop)

> Prereqs: Docker Desktop 4.x with the WSL2 backend, OpenSSL (Git for Windows
> ships it; or `winget install ShiningLight.OpenSSL`).

### 1. Drop a self-signed cert into `docker/nginx/certs/`

From the repo root in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path docker\nginx\certs | Out-Null

openssl req -x509 -nodes -newkey rsa:2048 -days 365 `
  -keyout docker\nginx\certs\server.key `
  -out    docker\nginx\certs\server.crt `
  -subj "/CN=localhost"
```

For a browser-trusted local cert use [`mkcert`](https://github.com/FiloSottile/mkcert) instead:

```powershell
mkcert -install
mkcert -key-file docker\nginx\certs\server.key -cert-file docker\nginx\certs\server.crt localhost 127.0.0.1
```

### 2. Confirm `.env` has the Supabase values

The repo already includes a root-level `.env`. It needs at least:

```
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your supabase anon key>
```

Docker Compose picks these up automatically and passes them to `docker build`
as build args.

### 3. Build and start

```powershell
docker compose up --build -d
```

This:

1. Runs `npm ci && npm run build` inside the builder stage with your env baked in.
2. Builds the runtime image with Nginx + your config + the static `dist/`.
3. Starts the container in the background.

### 4. Verify

```powershell
# Health (HTTP, bypasses the https redirect — used by Docker HEALTHCHECK)
curl http://localhost:8080/healthz
# -> ok

# HTTP -> HTTPS redirect
curl -I http://localhost:8080/
# -> HTTP/1.1 301 Moved Permanently
# -> Location: https://localhost/

# App (browser will warn about the self-signed cert — Advanced -> Proceed)
start https://localhost:8443
```

Check status:

```powershell
docker ps
# STATUS column should show "(healthy)" after ~30s.
```

### 5. Day-to-day

```powershell
docker compose logs -f app          # tail nginx logs
docker compose restart app          # restart without rebuild
docker compose up --build -d        # rebuild after code changes
docker compose down                 # stop and remove the container
```

### 6. Ship the image

```powershell
docker tag palaksachiv-tracker:latest <registry>/palaksachiv-tracker:latest
docker push <registry>/palaksachiv-tracker:latest
```

On the target host, copy `docker-compose.yml` and `docker/nginx/certs/` (with
**real** certs — Let's Encrypt or your CA), then `docker compose up -d`.

---

## Quick start — macOS / Linux (bash)

```bash
mkdir -p docker/nginx/certs
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout docker/nginx/certs/server.key \
  -out    docker/nginx/certs/server.crt \
  -subj "/CN=localhost"

docker compose up --build -d
curl http://localhost:8080/healthz   # -> ok
open https://localhost:8443          # or: xdg-open on Linux
```

---

## Troubleshooting

**Build fails with `npm ci` error about lockfile mismatch.** Make sure
`package-lock.json` matches `package.json`. Run `npm install` locally first if
you've edited dependencies.

**Browser console shows `supabaseUrl: undefined`.** The build args didn't reach
the builder stage. Double-check:
1. `.env` exists at the repo root.
2. `.env` actually contains `VITE_SUPABASE_URL=...` (no quotes, no trailing
   spaces).
3. You ran `docker compose up --build` (not just `up`) so the rebuild picks up
   the new args.

**Container shows `unhealthy` in `docker ps`.** Run
`docker compose exec app wget -qO- http://127.0.0.1/healthz` to test from
inside. If that works but the outside healthcheck fails, the port mapping is
wrong; check `docker compose ps`.

**`SSL_ERROR_RX_RECORD_TOO_LONG` in the browser.** You hit `http://localhost:8443`
instead of `https://`. Use `https://localhost:8443`.

**Deep route 404s on reload (e.g. `/dashboard/foo` returns 404).** The SPA
fallback isn't kicking in. Verify `docker/nginx/default.conf` has the
`try_files $uri $uri/ /index.html;` line in `location /`. Recreate the
container: `docker compose up --build -d`.

**Port 8080 or 8443 already in use on Windows.** Edit the `ports:` block in
`docker-compose.yml` — left side is the host port, change to anything free
(e.g. `"18080:80"` and `"18443:443"`).

**Brotli not negotiated.** Verify with
`curl -H "Accept-Encoding: br" -I https://localhost:8443/ -k`. You should see
`content-encoding: br` on the response.

---

## Production notes

- Replace the self-signed cert with a real one. Let's Encrypt via
  [certbot](https://certbot.eff.org/) is the easy path; the runtime image
  expects the files at `/etc/nginx/certs/server.crt` and
  `/etc/nginx/certs/server.key`.
- Supabase edge functions (`supabase/functions/*`) deploy separately with
  `supabase functions deploy`. They are not inside this image.
- If you want one image to serve multiple environments without rebuilding,
  switch to runtime env injection: replace `VITE_SUPABASE_URL` with a
  placeholder at build time, then `envsubst` it in an entrypoint script before
  Nginx starts. Ask for that variant if you need it.
