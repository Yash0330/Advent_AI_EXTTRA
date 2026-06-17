Place TLS material here as:

  server.crt
  server.key

These files are bind-mounted into the container at /etc/nginx/certs (read-only).
They are git-ignored and never copied into the image (.dockerignore excludes
them from the build context).

Generate a self-signed cert for local testing — see DOCKER.md at the repo root
for the PowerShell / bash one-liners.
