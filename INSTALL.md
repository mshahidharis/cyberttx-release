# Installing CyberTTX

CyberTTX ships as container images. This guide installs it on one Linux
server with Docker Compose, using the kit in [`deploy/`](deploy).

| Image | Contents |
|---|---|
| `ghcr.io/mshahidharis/cyberttx-release/api:1.0.0` | API, background worker and `ctl` admin tool |
| `ghcr.io/mshahidharis/cyberttx-release/web:1.0.0` | Web application |

Both images are built for `linux/amd64` and `linux/arm64`. They run as a
non-root user and contain no secrets.

## 1. What you need

- **A Linux server** with Docker Engine 24 or later and the Compose plugin.
  Allow 4 vCPU, 8 GB RAM and 40 GB of disk.
- **A firewall** that lets in only 80/tcp, 443/tcp and 443/udp, plus SSH from
  your own network.
- **Two DNS names** that point at the server:
  - `APP_DOMAIN`, for the web app and API, for example `ttx.example.com`;
  - `AUTH_DOMAIN`, for sign-in, for example `id.example.com`.
- **PostgreSQL 16** with the `pgvector` extension, TLS enforced, automatic
  backups and encryption at rest. A managed service (Amazon RDS, Azure
  Database for PostgreSQL, Google Cloud SQL) is recommended. Create two
  databases on it: `cyberttx` and `keycloak`.
- **An SMTP service** that supports TLS, for invitations, reminders and
  password resets.

## 2. Get the kit

```bash
git clone https://github.com/mshahidharis/cyberttx-release.git
cd cyberttx-release/deploy
```

You can also download `cyberttx-deploy-1.0.0.tar.gz` from the
[releases page](https://github.com/mshahidharis/cyberttx-release/releases).

## 3. Configure

```bash
cp .env.example .env
chmod 600 .env
./gen-secrets.sh >> .env
```

`gen-secrets.sh` adds random values for the encryption key, the link-signing
key, the session secret, the Redis password and the first Keycloak admin
password.

Now open `.env` and fill in every empty value. The comments in the file say
what each one is. Then check the file:

```bash
docker compose --env-file .env config >/dev/null
```

If a required value is missing, Compose names it and stops.

Keep a copy of `.env` in a password manager or secrets vault. **If you lose
`BLOB_ENCRYPTION_KEY`, no stored document can ever be read again.**

## 4. Start

```bash
docker compose --env-file .env up -d
docker compose --env-file .env logs -f api worker
```

On first start:

- the API sets up the database;
- Keycloak loads the CyberTTX sign-in settings. These have no users, require
  TLS, lock accounts after repeated failed sign-ins, require 14-character
  passwords and verified e-mail addresses, and do not allow self-registration;
- Caddy gets TLS certificates for both domains from Let's Encrypt.

The API and worker run in production mode. If a setting is unsafe, they
refuse to start and list every problem in the log. Examples are a database
connection without TLS, an `http://` address, or upload scanning that is
switched off. Fix the settings and run `up -d` again.

## 5. Create the first organisation and administrator

1. Open `https://AUTH_DOMAIN/admin`. This works only from an address inside
   `ADMIN_ALLOW_CIDR`. Sign in as `KC_ADMIN_USERNAME` with the generated
   `KC_ADMIN_PASSWORD`.
2. In the **master** realm, create a named administrator account for yourself
   and turn on OTP for it. Then disable the first admin account.
3. In the **cyberttx** realm, create a user for the organisation's
   administrator. Use their real work e-mail address. Under *Required user
   actions*, choose **Configure OTP**.
4. Create the organisation and make that user its administrator:

   ```bash
   docker compose --env-file .env run --rm --entrypoint /usr/local/bin/ctl api \
     bootstrap -slug acme -name "Acme Ltd" -admin-email admin@acme.example -admin-name "Alex Admin"
   ```

5. The administrator signs in at `https://APP_DOMAIN`, turns on **Require
   multi-factor authentication** under Administration → Security, and invites
   the rest of the team.

## 6. Single sign-on (optional)

To let people sign in with Microsoft Entra ID, Okta, Google Workspace or
another SAML or OIDC provider:

1. In the **cyberttx** realm, add the provider under *Identity providers*.
2. Map its `email` and `email_verified` claims.

People are matched to their invitation by verified e-mail. Anyone without an
invitation sees *No access*.

## 7. Settings reference

All settings live in `.env`. Besides the required ones:

| Setting | Default | Purpose |
|---|---|---|
| `BLOB_BACKEND` | `fs` | `fs` keeps encrypted documents in a Docker volume; `s3` uses any S3-compatible store (`S3_*` settings) |
| `MAX_UPLOAD_MB` | 25 | Largest document upload (1 to 200) |
| `AI_PROVIDER` | empty (off) | `openai` turns on AI drafting for any OpenAI-compatible API (`OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_BASE_URL`). Every AI suggestion needs a facilitator's approval. |
| `OIDC_MFA_ACR_VALUES` | empty | Extra `acr` values that count as MFA, for identity providers that report MFA that way |
| `RATE_LIMIT_IP_PER_MIN` | 1200 | Requests per minute from one IP address |
| `RATE_LIMIT_USER_PER_MIN` | 600 | Requests per minute from one signed-in user |
| `RATE_LIMIT_SENSITIVE_PER_MIN` | 30 | Per-user limit on costly actions: AI, uploads, invitations, reminders, packs, report exports |

A client over a limit receives HTTP 429 with a `Retry-After` header.

## 8. Upgrading

1. Back up the database.
2. Set `IMAGE_TAG` in `.env` to the new version (see the
   [releases page](https://github.com/mshahidharis/cyberttx-release/releases)).
3. Pull the new images and restart:

   ```bash
   docker compose --env-file .env pull
   docker compose --env-file .env up -d
   ```

Database changes are applied automatically when the API starts.

## 9. Backups

| What | How |
|---|---|
| Database | Your managed PostgreSQL service's automatic backups and point-in-time recovery. Test a restore every quarter. |
| Documents | The `cyberttx-prod_blobs` Docker volume. Or use `BLOB_BACKEND=s3` with versioning turned on. |
| Settings | `.env`, kept somewhere secure. It holds the keys that decrypt your documents. |

Redis and NATS hold nothing that needs backing up.

## 10. Rotating secrets

| Secret | Effect of replacing it and restarting |
|---|---|
| `SESSION_SECRET` | Everyone has to sign in again. |
| `DOWNLOAD_SIGNING_KEY` | Download links already issued stop working. They expire after 5 minutes anyway. |
| `BLOB_ENCRYPTION_KEY` | **Do not replace it.** Documents stored under the old key become unreadable. |
| Database, SMTP, Redis and AI passwords or keys | Change them with the provider, update `.env`, then restart. |

## 11. Monitoring

- **Logs:** every service writes JSON lines to stdout, which you can read with
  `docker compose logs`. Request headers and bodies are never logged.
- **Metrics:** the API (`api:9090`) and worker (`worker:9091`) publish
  Prometheus metrics on the internal Docker network only. To collect them,
  attach your Prometheus to that network.
- **What to alert on:**
  - HTTP 5xx responses;
  - `cyberttx_auth_failures_total`, which counts rejected sign-ins;
  - `cyberttx_rate_limited_total`, which counts requests over a rate limit;
  - `cyberttx_job_last_success_timestamp_seconds`, which shows when the
    background jobs last ran.

## Troubleshooting

| Symptom | Check |
|---|---|
| API exits at start with *not safe for production* | The log lists each unsafe setting. Fix them in `.env`. |
| Sign-in page does not load | DNS for `AUTH_DOMAIN`, and `docker compose logs keycloak caddy` |
| Users see *No access* | They have not been invited, or their identity provider's e-mail does not match the invitation. |
| Uploads are rejected | `docker compose logs clamav`. The scanner downloads its virus definitions on first start and needs a few minutes before it can scan. |
| E-mails are not delivered | The SMTP settings, and SPF, DKIM and DMARC records for the sending domain |
