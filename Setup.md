![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Setup

## Status

This deployment guide is a draft. Queued SMTP configuration is supported; OAuth and initial-organization provisioning variables remain planned.

## Requirements

- Docker Engine with Docker Compose v2
- A host name or IP address that users can reach
- An SMTP account, GitHub OAuth application, or GitLab OAuth application when the corresponding login method is implemented and enabled

## Local object storage

Development uses RustFS 1.0.5 with a persistent `s3-data` volume. The S3 API is
`http://127.0.0.1:9000`; the console is
`http://127.0.0.1:9002/rustfs/console/`. Development credentials are `admin` /
`shhshhshh`. RustFS requires a secret of at least eight characters.

From the application repository root, run:

```sh
scripts/setup-storage.sh
```

The script uses Mocker, stops only the project S3 service, fixes the data-volume
ownership for RustFS UID 10001, starts the service, waits for health, and runs:

```sh
cargo run -p compallm-api -- storage setup
```

The provisioning command loads the selected Loco YAML environment without
booting the application, opening PostgreSQL, starting workers, or running
migrations. Repeat it to apply the configured bucket policy and CORS. It manages
the entire policy and CORS configuration of this dedicated bucket. It preserves
existing objects. The API's normal startup only constructs storage clients.

Development `settings.s3` configures region, internal endpoint, browser upload
endpoint, credentials, addressing style, bucket, public base URL, operation
timeout, and allowed origins. Environment overrides are `S3_ENABLED`, `S3_REGION`,
`S3_ENDPOINT`, `S3_UPLOAD_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`,
`S3_FORCE_PATH_STYLE`, `S3_BUCKET`, `S3_PUBLIC_BASE_URL`, and
`S3_TIMEOUT_SECONDS`. Defaults are enabled, `us-east-1`, both endpoints at
`http://127.0.0.1:9000`, path-style addressing, bucket `compallm`, public base URL
`http://127.0.0.1:9000/compallm`, and a 30-second operation deadline.

The bucket permits anonymous GET only under `avatars/*`. Each user uploads
directly to `avatars/<user-id>`; successful uploads are publicly readable
immediately. Anonymous listing and writes are denied. Development CORS allows any
origin with POST, GET, and HEAD, exposes ETag, and requires no cookie credentials.
For production, explicitly configure `settings.s3` with deployment credentials,
reachable endpoints, and a restricted origin list; missing configuration leaves
storage unavailable. Enabled invalid settings fail initialization.

Verify direct uploads and the storage lifecycle without database access:

```sh
cargo test -p compallm-test --test storage -- --ignored
```

The verification covers signed size bounds, altered keys/content types/policies,
expiration, fixed-key replacement, public readback with Content-Type, user
isolation, caller cancellation, and CORS preflight and responses. Fixture bytes
exercise storage behavior. Image-byte validation is not part of this direct
upload flow.

## Create the deployment files

Create an empty directory for the deployment and add the following `compose.yaml`:

```yaml
services:
  compallm:
    image: docker.io/library/midwesshub/compallm
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      LOG_LEVEL: info
      DATABASE_URL: postgres://compallm:replace-with-a-random-password@postgres:5432/compallm
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: docker.io/library/postgres:18-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: compallm
      POSTGRES_PASSWORD: replace-with-a-random-password
      POSTGRES_DB: compallm
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U compallm -d compallm"]
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - postgres-data:/var/lib/postgresql

volumes:
  postgres-data:
```

Replace both occurrences of `replace-with-a-random-password` with the same long, randomly generated value containing only letters and numbers. Restrict access to `compose.yaml` because it contains the database password, and do not commit it to version control.

## Compallm environment variables

### Runtime

These variables are supported by the current production configuration:

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `DATABASE_URL` | Yes | None | PostgreSQL connection URL |
| `PORT` | No | `3000` | Preferred HTTP starting port; Hero selects the first available port at or above it, up to `50100` |
| `LOG_LEVEL` | No | `info` | Application log level |

The password in `DATABASE_URL` must match `POSTGRES_PASSWORD`. Use only letters and numbers so it is safe in the connection URL without encoding.

### Queued SMTP

Production mailing is disabled by default. Set `SMTP_ENABLED=true`, the host, sender, and transport settings to enable it. SMTP admission runs through the bounded [mailing service](https://github.com/Midwess/compallm/wiki/Mailing); accepted jobs can still fail during delivery.

| Variable | Required for | Purpose |
| --- | --- | --- |
| `SMTP_ENABLED` | Email code | Enable mailing; production default is `false` |
| `SMTP_HOST` | Email code | SMTP server hostname; required when enabled |
| `SMTP_PORT` | Email code | SMTP server port, commonly `587` for message submission |
| `SMTP_USERNAME` | Optional | SMTP authentication username; provide together with password |
| `SMTP_PASSWORD` | Optional | SMTP authentication password; provide together with username |
| `SMTP_FROM_ADDRESS` | Email code | Sender address for login-code messages |
| `SMTP_TLS` | Email code | `none`, `starttls`, or `tls`; production defaults to `starttls` |

The initial organization will also be provisioned from environment variables on the first deployment. The variable names and required fields remain to be defined.

## Start Compallm

Pull the configured images:

```bash
docker compose pull
```

The production configuration does not automatically apply database migrations. The release image must document its migration command before this guide can provide the exact one-off command.

After applying migrations, start the services:

```bash
docker compose up -d
```

Check container state and follow application logs:

```bash
docker compose ps
docker compose logs -f compallm
```

The API logs its selected listening port and listens on all IPv4/IPv6 interfaces. With the Compose mapping above, keep container port `3000` available and open `http://server.example.com:3000`. If the server selects another port, update the container mapping or reverse-proxy target to match it.

## HTTP response compression

The API server compresses eligible API responses and Portal downloads with Brotli
or gzip at level 4, according to the client's `Accept-Encoding` header. This is
enabled in development and production without an environment setting. Clients
without a supported encoding receive uncompressed content. Browsers decompress
automatically; JSON clients keep using their ordinary JSON decoder.

Compression runs after frontend routing is assembled, covering the development
Vite proxy and production HTML, JavaScript, and CSS. Existing content encodings
are preserved. Known bodies smaller than 32 bytes, images, gRPC, and server-sent
events are excluded by the middleware's standard predicate. Eligible responses
vary by `Accept-Encoding`; preserve that header when configuring a reverse proxy
or cache.

## GraphQL request compression

Portal uses a root-scoped Service Worker to gzip same-origin GraphQL JSON bodies
of at least 16 KiB when compression saves bytes. Deploy
`request-compression-sw.js` from the Portal build at the origin root with a
JavaScript content type. Service Workers require HTTPS or a trusted localhost
origin; HTTP deployments on other hosts continue sending ordinary JSON.

Registration is asynchronous. Early requests and browsers without the required
APIs remain uncompressed. The worker does not cache application data and activates
updates without a page reload. Preserve `Content-Encoding: gzip` and encoded
request bytes through reverse proxies; if a proxy decompresses requests, it must
remove the encoding header. The server applies `settings.graphql.max_body_bytes`
to both transferred and decoded bodies. No separate size limit is added for
compressed requests. See [request compression](https://github.com/Midwess/compallm/wiki/GraphQL-transport#request-compression).

## Update

Pull the latest configured image and recreate the containers:

```bash
docker compose pull
docker compose up -d
```

Read the release notes and apply required database migrations before starting a newer application version.

## Stop or remove the deployment

Stop the containers while preserving PostgreSQL data:

```bash
docker compose down
```

The `postgres-data` volume contains the database. Deleting that volume permanently deletes the deployment data.

## Related pages

- [Login](https://github.com/Midwess/compallm/wiki/Login)
- [Email login](https://github.com/Midwess/compallm/wiki/Login-email)
- [GitHub login](https://github.com/Midwess/compallm/wiki/Login-github)
- [GitLab login](https://github.com/Midwess/compallm/wiki/Login-gitlab)

## Passkey integration

[Passkeys](https://github.com/Midwess/compallm/wiki/Login-passkeys) defines the optional security step after signup and invitation OTP verification, discoverable passkey signin, credential management, dedicated reauthentication, GraphQL contracts and RP configuration. The implementation requires its migrations before deployment; existing email login remains available.

Configure `PASSKEY_RP_ID` (hostname only) and `PASSKEY_ORIGIN` (exact scheme, hostname and port). Production requires HTTPS and trusted cookie origin configuration through `AUTH_PUBLIC_ORIGIN`. Development defaults to `localhost` and `http://localhost:3000`; override PASSKEY_ORIGIN if the API selects another port. Credentials are bound to the RP ID, so choose the production hostname before enrollment. Empty values disable WebAuthn while retaining email login. Apply pending passkey migrations, including the session-passkey-evidence forward upgrade, before starting the updated application.
