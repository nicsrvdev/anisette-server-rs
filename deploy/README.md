# Self-hosted deployment notes (nicsrvdev fork)

Our deployment runs an image built from this fork behind nginx with a secret
path prefix, on a small VPS. The repository defaults match this instance:
`macos` backend by default, standard V3 clients, no client-side extensions
required.

## Backend choice: macos

- `windows` backend: V3 provisioning, SRP and trusted-device 2FA pass, but
  Apple rejects the developer-token step with `-80046`. Windows identity is
  refused there, same as Android; only a Mac identity passes.
- `macos` backend is the default. Standard V3 finish messages (ptm/tk only)
  work: when the client does not forward `X-Apple-I-MD-RINFO` and the native
  routing lookup fails, the server falls back to the configured static
  routing value (`67437824` by default, `ANISETTE_MACOS_V3_ROUTING` to
  override) instead of failing provisioning.
- Identifiers are accepted as Base64, hex, or hyphenated UUID, so clients
  that send hex identifiers work without changes.
- State volumes are backend-specific: switching backend needs a fresh volume
  (`state backend/version mismatch` otherwise). Keep the old volume for
  rollback.

## Container

Build from this repository and run it:

```sh
docker build -t anisette-rs:local https://github.com/nicsrvdev/anisette-server-rs.git#main
docker run -d --name anisette-rs --restart unless-stopped \
  -p 127.0.0.1:6970:6969 \
  -v anisette-rs-macos-data:/data \
  anisette-rs:local --backend macos
```

## nginx path-token reverse proxy

Clients (SideStore/LiveStore remote Anisette) cannot send custom auth headers,
so access control is a secret path prefix stripped by nginx:

```nginx
location = /<32-hex-token> { return 200 "ok\n"; }
location /<32-hex-token>/ {
    proxy_pass http://127.0.0.1:6970/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 300s;
    access_log off;
}
location / { return 200 "<placeholder page>"; }  # domain health checks
```

The token itself is never committed; it lives only on the server.
Client base URL is `https://<domain>/<token>`.
