# syntax=docker/dockerfile:1.6

# ---------- Stage 1: build the Vite SPA ----------
FROM node:20-alpine AS builder
WORKDIR /app

# Vite env vars are inlined at BUILD time. Pass them as --build-arg or via
# docker-compose's `args:` block.
ARG VITE_SUPABASE_URL
ARG VITE_SUPABASE_PUBLISHABLE_KEY
ENV VITE_SUPABASE_URL=$VITE_SUPABASE_URL
ENV VITE_SUPABASE_PUBLISHABLE_KEY=$VITE_SUPABASE_PUBLISHABLE_KEY

# Install with a deterministic lockfile install.
COPY package.json package-lock.json ./
RUN npm ci

# Copy the rest of the source and build.
COPY . .
RUN npm run build


# ---------- Stage 2: serve with Nginx (gzip + brotli) ----------
# fholzer/nginx-brotli ships nginx + ngx_brotli prebuilt. If you don't want
# brotli, swap to `nginx:alpine` and remove the brotli directives from
# docker/nginx/default.conf.
FROM fholzer/nginx-brotli:latest AS runtime

# Drop the stock site config, install ours.
RUN rm -f /etc/nginx/conf.d/default.conf
COPY docker/nginx/nginx.conf   /etc/nginx/nginx.conf
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf

# Built static assets.
COPY --from=builder /app/dist /usr/share/nginx/html

# TLS certs mount point. Compose mounts ./docker/nginx/certs here read-only.
RUN mkdir -p /etc/nginx/certs

EXPOSE 80 443

# /healthz is exposed on :80 by default.conf, even though :80 otherwise
# redirects to https.
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1/healthz || exit 1

CMD ["nginx", "-g", "daemon off;"]
