# Environment Variables

All TDB configuration is done through environment variables. Set them in a `.env`
file in the project directory, or pass them directly to the process.

---

## Core

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_API_KEYS` | All releases | *(required)* | Comma-separated list of static API keys, each with admin rights (with `TDB_TENANTS_DIR` set, the operator's: they manage tenants and read none). Evaluated by constant-time comparison on every request. **From 0.25.0 there is no default:** TDB will not start with an example value, or when unset unless an active DB-managed key, the admin login or single sign-on exists. |
| `TDB_LOG_LEVEL` | All releases | `INFO` | Log verbosity. One of: `DEBUG`, `INFO`, `WARNING`, `ERROR`. |
| `TDB_LOG_FILE` | All releases | `tdb_audit.jsonl` | Path to the NDJSON audit log. Relative paths are resolved from the working directory. |
| `TDB_REGISTRY_DB` | All releases | `data/tdb_registry.db` | Path to the SQLite registry database. Created automatically on first startup. |

---

## Credential Encryption at Rest

*Enterprise only.*

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_ENCRYPTION_KEY` | 0.2.0 | *(unset — a key file is generated)* | Urlsafe-base64 32-byte key used to encrypt source `connection` blobs (including database passwords) in the registry database. Generate with `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`. When unset, TDB generates a key on first start and stores it beside the registry database as `.tdb_secret_key` (mode `0600`). |

!!! warning "The generated key defends against a stolen database, not a stolen host"
    Credentials are always encrypted at rest — there is no plaintext mode. But if
    you let TDB generate the key, that key sits in the same directory as the
    database it protects, so anything that copies the whole data directory
    (a volume snapshot, a backup tarball, `docker cp`) takes both.

    That default is still worth having: it covers the common case of a database
    file leaking on its own. For production, set `TDB_ENCRYPTION_KEY` from your
    secrets manager so the key never touches the data volume.

!!! danger "Losing the key means re-registering every source"
    There is no recovery path. If the registry database and its key are
    separated, TDB fails loudly on the affected sources rather than returning
    garbage — you must restore the matching key or re-register the sources.
    Back the key up **separately from the database**; a backup containing both
    provides no protection.

---

## CSV Source Security

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_ALLOWED_DATA_DIR` | Enterprise: all · Community 0.4.2 | *(unset — no restriction)* | Confines registered CSV `file_path` values to this directory. When set, a `file_path` that resolves (symlinks and `..` are expanded first) to a location **outside** this directory is rejected with `403` at register, schema, and query time. When unset, paths are accepted as-is. Applies to the **CSV connector in both editions** and the enterprise **Parquet** and **DuckDB** (from 0.23.0) connectors; database connectors take a table name (not a path) and are unaffected. **The Docker images set this to `/data` by default**, so the bundled deployment is confined out of the box. For a bare `tdb serve`, set it to the directory holding your CSVs. **It also bounds SQL**, from community 0.7.0 / enterprise 0.11.0: a query can read only files in this directory (or, when unset, in the registered CSV's own directory) — `read_csv('/etc/passwd')` inside a query returns 403. |

!!! warning "Set this for any non-Docker CSV deployment exposed beyond localhost"
    Without `TDB_ALLOWED_DATA_DIR`, the CSV connector reads any path the server
    process can access — a client with the API key could register
    `file_path: /etc/passwd` and read it back. The Docker images are confined to
    `/data`; a source-installed `tdb serve` is **not** until you set this.

---

## License

TDB Enterprise requires a valid, signed license to serve data. Trial images have the
license baked in, so you normally set nothing here. See [Licensing & expiry](../getting-started/installation.md#licensing-expiry).

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_LICENSE` | All releases | *(empty)* | A signed license token. Takes precedence over the baked file — use it to drop in a renewed license without rebuilding the image. |
| `TDB_LICENSE_FILE` | All releases | `/app/license.jwt` | Path to the license token baked into the image. Read only when `TDB_LICENSE` is unset. |

When the license is missing, invalid, or expired, the server keeps running and
`/health` stays `200`, but all data/API requests return `403 license_expired`.

---

## JWT Authentication

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_JWT_SECRET` | All releases | *(required)* | HMAC secret for signing JWT tokens. Generate with: `python -c "import secrets; print(secrets.token_hex(32))"`. TDB returns HTTP 503 if this is not set and JWT/OAuth is used. |
| `TDB_JWT_EXPIRE_MINUTES` | All releases | `60` | JWT token lifetime in minutes. Increase for longer-lived sessions. |
| `TDB_ADMIN_USER` | All releases | *(required)* | Admin login username. Used by `POST /v1/auth/token` and the OAuth authorize form. |
| `TDB_ADMIN_PASSWORD` | All releases | *(required)* | Admin login password. |

---

## Single sign-on and SCIM

**Enterprise, Mid-Market.** See [Single sign-on and SCIM](../auth/sso.md).

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_OIDC_ISSUER` | 0.24.0 | *(empty: off)* | Your identity provider's issuer URL. Setting it turns single sign-on on; https, or loopback for testing. An SMB licence refuses to start with it set |
| `TDB_OIDC_CLIENT_ID` | 0.24.0 | *(required with SSO)* | TDB's client ID at the IdP |
| `TDB_OIDC_CLIENT_SECRET` | 0.24.0 | *(required with SSO)* | TDB's client secret at the IdP |
| `TDB_OIDC_SCOPES` | 0.24.0 | `openid email profile` | Scopes to request. Add `offline_access` if your IdP needs it to issue refresh tokens, or `groups` to send groups |
| `TDB_SSO_FILE` | 0.24.0 | *(required with SSO)* | YAML file mapping IdP groups to role, attributes and tools. Read once at startup; an invalid file stops startup |
| `TDB_SSO_JIT` | 0.24.0 | `true` | `false` refuses anyone SCIM has not provisioned, rather than creating them at first sign-in |
| `TDB_SSO_TRUST_EMAIL` | 0.24.0 | `false` | `true` accepts the `email` claim as verified when the IdP sends no `email_verified`. Only if users cannot change it themselves |
| `TDB_SSO_RATE_LIMIT` | 0.24.0 | `TDB_DEFAULT_RATE_LIMIT` | Requests per minute per person |
| `TDB_SSO_DISABLE_PASSWORD` | 0.24.0 | `false` | `true` turns off `POST /v1/auth/token` |
| `TDB_SCIM_TOKEN` | 0.24.0 | *(empty: off)* | Bearer token for `/scim/v2`, 32 characters or more. Needs SSO. It can grant admin through group membership |

## Rate Limiting

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_DEFAULT_RATE_LIMIT` | All releases | `60` | Default requests per minute for DB-managed API keys. Per-key overrides take precedence. Static env keys and JWTs are not rate-limited. |

---

## CORS

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_CORS_ORIGINS` | All releases | *(empty — disabled)* | Comma-separated list of allowed origins. Empty means CORS middleware is not added (safe default for self-hosted deployments). Use `*` to allow all origins (dev only). |
| `TDB_CORS_ALLOW_CREDENTIALS` | All releases | `false` | Set to `true` to include `Access-Control-Allow-Credentials: true`. Do not combine with `TDB_CORS_ORIGINS=*` — browsers reject this combination. |

---

## OAuth / Reverse Proxy

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_SERVER_URL` | All releases | *(derived from request)* | Public base URL of the TDB server. Required when running behind a reverse proxy so OAuth discovery endpoints return correct URLs. Example: `https://tdb.yourcompany.com`. |
| `TDB_OAUTH_CIMD_HOSTS` | 0.18.0 | *(empty: off)* | Comma-separated hosts whose [Client ID Metadata Document](../auth/oauth.md#client-id-metadata-documents) URLs TDB may fetch. Empty disables the feature and clients register as before. Enterprise, from 0.18.0. |

---

## Views (YAML-defined queries)

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_VIEWS_DIR` | All releases | *(empty — disabled)* | Path to a directory containing YAML view definition files. If not set, the views feature is disabled (safe default). See [YAML views guide](../api/views.md). |

---

## Column and Row Policies

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_POLICIES_FILE` | 0.22.0 | *(empty — no policies)* | **Enterprise, Mid-Market.** Path to the YAML policy file. Read once at startup; **an invalid file stops startup**, and so does an SMB licence with this set. Restart to load a change; `GET /v1/policies` shows the loaded file's SHA-256. See [Column and row policies](../security/policies.md). |
| `TDB_APPROVAL_PENDING_TTL` | 0.32.0 | `86400` | **Enterprise, Mid-Market.** Seconds a [query approval](../security/approvals.md) request waits for a decision before it expires. A typo or non-positive value falls back to the default. |
| `TDB_APPROVAL_TTL` | 0.32.0 | `3600` | Seconds an approved request can be run by its requester after the decision. |
| `TDB_APPROVAL_MAX_PENDING` | 0.32.0 | `20` | Requests one requester may have waiting at once; past it, `approval_limit`. |
| `TDB_APPROVAL_WEBHOOK_URL` | 0.32.0 | *(empty — off)* | Where to [announce new requests](../security/approvals.md#announcing-requests). https only (http to `localhost`). |
| `TDB_APPROVAL_WEBHOOK_SECRET` | 0.32.0 | *(empty)* | HMAC key for `X-TDB-Signature`; required with the URL, at least 32 characters, or startup stops. |
| `TDB_APPROVAL_WEBHOOK_SQL` | 0.32.0 | `redacted` | `full` sends the statement with its literals; anything else replaces them with `?`. |

---

## Tenants

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_TENANTS_DIR` | 0.33.0 | *(empty — one deployment)* | **Enterprise.** A directory with one subdirectory per [tenant](../security/tenants.md). Read at startup; **a licence below Enterprise, an ambiguous directory, a copied tenant, or `TDB_ALLOWED_DATA_DIR` inside it stops startup.** With it set, static `TDB_API_KEYS` keys are the operator's and read no tenant, and every group in `TDB_SSO_FILE` must name a `tenant`. |

---

## Schema Cache

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_SCHEMA_CACHE_TTL` | All releases | `300` | Time-to-live for the in-process schema cache, in seconds. Set to `0` to disable caching. The cache is keyed by source ID and invalidated automatically when a source is deleted. |
| `TDB_MAX_ROWS` | 0.2.0 | `1000` | Maximum rows any single query response may contain (**enterprise only** — community is fixed at 1,000). A request whose `limit` exceeds this is rejected with `400` (on MCP, a tool error), on every path that returns rows: `POST /v1/query`, and from 0.16.0 the MCP tools and view runs, which until then held a fixed 1,000 whatever this said; a result larger than `limit` is cut and flagged `truncated: true`, whatever the SQL's own `LIMIT` says. Every returned row is held in memory, so raise this deliberately and size RAM to match. An unparseable or non-positive value falls back to `1000` — a typo never means "unlimited". |
| `TDB_MAX_RESULT_ROWS` | 0.31.0 | `100000` | Rows one result may reach across a chain of pages, or in one stream (**enterprise only**). `TDB_MAX_ROWS` still bounds each page. A typo or a non-positive value falls back to the default, never to unlimited. |
| `TDB_CURSOR_TTL` | 0.31.0 | `3600` | Seconds a page cursor stays valid after it is issued (**enterprise only**). |
| `TDB_STREAM_TIMEOUT` | 0.31.0 | `600` | Seconds one [stream](../api/query.md#streaming-a-whole-result) may run, sending included (**enterprise only**). It cannot be turned off: an open stream holds a read session, which on PostgreSQL stops vacuum. |
| `TDB_MONGO_MAX_DOCUMENTS` | 0.40.0 | `100000` | Documents a MongoDB collection may hold for a query to read it (**enterprise only**). Over it the query is refused with `400 collection_too_large`, never answered from part of the collection. A typo or a non-positive value falls back to the default. |
| `TDB_MONGO_MAX_BYTES` | 0.40.0 | `268435456` | Bytes of BSON one query may copy from MongoDB, across every collection it reads (**enterprise only**); 256 MB. Over it: `400 collection_too_large`. Process memory runs at about four times the BSON size while a query runs. |
| `TDB_MAX_STREAMS` | 0.31.0 | `4` | Streams one process serves at once (**enterprise only**); past it, 429. Each holds its own source connection. Size it against the source's `max_connections`. |
| `TDB_MAX_STREAMS_PER_CALLER` | 0.38.5 | `2` | Streams one caller (a key, a signed-in user or a JWT subject) may hold at once (**enterprise only**), never more than `TDB_MAX_STREAMS`; past it, 429 `too_many_streams_for_caller`. Stops one caller taking every slot. |
| `TDB_STREAM_STALL_TIMEOUT` | 0.38.5 | `60` | Seconds a stream waits for its client to take the next chunk (**enterprise only**). A client that takes nothing for that long is cut, releasing its slot and its source session, audited `stream_outcome: stream_stalled`. |
| `TDB_LEAN_MODE` | Community 0.13.0 · Enterprise 0.21.0 | `off` | **From community 0.13.0 / enterprise 0.21.0.** Server default for [Lean Mode](../api/mcp.md#saving-tokens-lean-mode) on MCP results: `off`, `on` (= `lean: true`: rows as arrays, `{column: type}` schemas), or a JSON object of Lean fields, e.g. `{"lean": true, "max_cell_chars": 500}`. A key's setting (enterprise) and a call's arguments override it. An invalid value is not ignored: every MCP tool call is refused with an error naming this variable until it is fixed. MCP only — REST responses never change. |
| `TDB_QUERY_TIMEOUT` | 0.3.0 | `30` | Seconds a single query may run at the source before it is cancelled (**enterprise only**). Enforced by the database itself — `statement_timeout` (PostgreSQL), `max_execution_time` (MySQL; from 0.40.5 TDB also sends `KILL QUERY` one second past the limit, so a statement that outlasts it is stopped and the caller gets `504`), the ODBC query timeout (SQL Server), `STATEMENT_TIMEOUT_IN_SECONDS` (Snowflake), `max_execution_time` (ClickHouse, from 0.39.0), and for MongoDB (from 0.40.0) TDB's own deadline on the read, closing the cursor — so the engine stops doing the work, rather than TDB merely stopping waiting for it. On MongoDB the read and the SQL run on the copy share the one limit (from 0.40.1). A cancelled query returns `504` and is recorded in the audit log as a `query_timeout` denial. Set `0` to disable, which is the only way to get pre-0.3.0 behaviour. CSV, Parquet and DuckDB files run in TDB's own DuckDB engine, which has no server to ask: **from 0.40.1 TDB interrupts the query itself** (before, they ran until they finished). An unparseable or negative value falls back to `30` — as with `TDB_MAX_ROWS`, a typo never removes a limit. |
| `TDB_AUDIT_SQL` | Community 0.16.0 · Enterprise 0.27.0 | `full` | `full` stores each statement as submitted. `redacted` replaces its literals, numbers and comments with `?`, adds `sql_redacted` and `sql_sha256`, and scrubs engine errors in the application log. Any other value stops startup. See [Keeping values out of the log](../security/audit.md#keeping-values-out-of-the-log). |
| `TDB_AUDIT_ROTATE_MAX_BYTES` | 0.4.0 | `0` | Seal the audit log into a timestamped segment once the live file exceeds this many bytes (**enterprise only**). `0` disables rotation, which is pre-0.4.0 behaviour: the log grows without bound. TDB never *deletes* an entry — rotation decides when the live log is sealed, not when anything is dropped, and each sealed segment stays independently verifiable. Pruning old segments is the operator's decision. An unparseable or negative value falls back to `0`. See [audit retention](../security/audit.md#retention-sealed-segments). |
| `TDB_AUDIT_ROTATE_MAX_DAYS` | 0.4.0 | `0` | Seal the audit log once its oldest entry is older than this many days (**enterprise only**). Useful where retention is a calendar policy rather than a size budget. May be combined with `TDB_AUDIT_ROTATE_MAX_BYTES`; whichever threshold is crossed first seals the log. `0` disables. |
| `TDB_POOL_SIZE` | 0.5.0 | `0` | Maximum database connections TDB keeps open and reuses per registered source (**enterprise only, PostgreSQL only**). `0` disables pooling, which is the default and the pre-0.5.0 behaviour: every query opens a connection and closes it. Set a positive integer to reuse connections instead — on a network where the connection handshake dominates a short query, this is the difference between most of a query's database time being spent connecting and almost none of it. **Off by default deliberately:** pooling holds idle sessions open on *your* database server, so it is something you turn on rather than something an upgrade does to you. Count it against that server's `max_connections` — the ceiling is `TDB_POOL_SIZE` × (number of registered PostgreSQL sources) × (number of TDB processes). Idle connections are closed after 5 minutes, and pooled sessions stay read-only across reuse. MySQL, SQL Server and Snowflake ignore this. An unparseable or negative value falls back to `0` — a typo never silently starts holding connections. |
| `TDB_ALLOW_PRIVILEGED_DB_ROLE` | 0.12.0 | unset | **Enterprise only, from 0.12.0.** Set to exactly `true` to let a PostgreSQL, MySQL or SQL Server source connect as a role that can reach the database server's files or programs — a PostgreSQL superuser or member of `pg_read_server_files` / `pg_write_server_files` / `pg_execute_server_program`, a MySQL user with `FILE`, a SQL Server `sysadmin` / `bulkadmin` login (from 0.41.0 also a SQL Server login that can read other sessions' SQL: `db_owner` or a `VIEW … STATE` permission; from 0.42.0 a PostgreSQL member of `pg_read_all_stats` or `pg_monitor`). Unset, such a source is refused on every query (403, audited `privileged_db_role`), because a read-only session does not stop those roles reading host files and every key allowed to query the source would inherit that reach. Any value other than `true` keeps the check on. See [use a least-privileged role](../connectors/postgresql.md#use-a-least-privileged-role). |
| `TDB_PG_PORT` | 0.14.0 | unset | **Enterprise, from 0.14.0.** Port for the [PostgreSQL wire gateway](../integrations/postgres-wire.md). Unset = gateway off. Run one worker process when set. |
| `TDB_PG_HOST` | 0.14.0 | `0.0.0.0` | Address the gateway listens on. |
| `TDB_PG_TLS_CERT` / `TDB_PG_TLS_KEY` | 0.14.0 | unset | Certificate and key the gateway presents. Unset = a generated self-signed certificate, which clients cannot verify — set these in production. |
| `TDB_PG_ALLOW_INSECURE` | 0.14.0 | unset | Exactly `true` lets clients connect without TLS. Otherwise they are refused before a password is requested. |
| `TDB_PG_MAX_ROWS` | 0.14.0 | `TDB_MAX_ROWS` | Rows one wire statement may return; a larger result ends the connection (`54000`). `0` = no ceiling. |
| `TDB_PG_MAX_CLIENTS` | 0.14.0 | `50` | Wire connections at once, authenticated or not. |

---

## Splunk HEC Export

| Variable | Since | Default | Description |
|---|---|---|---|
| `TDB_SPLUNK_HEC_URL` | All releases | *(empty — disabled)* | Full URL of the Splunk HTTP Event Collector endpoint. Example: `https://splunk.corp.com:8088/services/collector/event`. If not set, `POST /v1/audit/export` returns `{"disabled": true}`. |
| `TDB_SPLUNK_HEC_TOKEN` | All releases | *(required if URL set)* | Splunk HEC authentication token. Generate one in the Splunk UI under Settings → Data Inputs → HTTP Event Collector. |
| `TDB_SPLUNK_INDEX` | All releases | *(HEC default)* | Splunk index to write events to. Omit to use the index configured on the HEC token. |
| `TDB_SPLUNK_SOURCETYPE` | All releases | `tdb:audit` | Splunk sourcetype assigned to exported events. |
| `TDB_SPLUNK_VERIFY_TLS` | All releases | `true` | Set to `false` to disable TLS certificate verification. Only use in development with self-signed certs. |
| `TDB_S3_BUCKET` | 0.4.0 | — | Bucket for the [S3 audit archive](../integrations/s3.md) (**enterprise only**). Unset disables the exporter, which is the default. |
| `TDB_S3_PREFIX` | 0.4.0 | `tdb-audit` | Key prefix within the bucket. |
| `TDB_S3_REGION` | 0.4.0 | SDK default | AWS region. Credentials come from the standard AWS chain — TDB takes no access keys of its own. |
| `TDB_S3_ENDPOINT_URL` | 0.4.0 | — | Override for S3-compatible storage (MinIO, Ceph, R2). |
| `TDB_S3_SSE` | 0.4.0 | — | Server-side encryption: `AES256` or `aws:kms`. |
| `TDB_S3_SSE_KMS_KEY_ID` | 0.4.0 | — | KMS key ID, used when `TDB_S3_SSE` is `aws:kms`. |

---

## Minimal production `.env`

```bash
# Core
TDB_API_KEYS=your-strong-bootstrap-key

# JWT + OAuth (required for OAuth clients: Cursor, custom connectors)
TDB_JWT_SECRET=<output of: python -c "import secrets; print(secrets.token_hex(32))">
TDB_ADMIN_USER=admin
TDB_ADMIN_PASSWORD=your-strong-admin-password

# Optional tuning
TDB_LOG_LEVEL=INFO
TDB_DEFAULT_RATE_LIMIT=60
TDB_SCHEMA_CACHE_TTL=300

# If behind a reverse proxy
TDB_SERVER_URL=https://tdb.yourcompany.com

# If your frontend needs CORS
TDB_CORS_ORIGINS=https://app.yourcompany.com

# Splunk audit export (optional)
# TDB_SPLUNK_HEC_URL=https://splunk.corp.com:8088/services/collector/event
# TDB_SPLUNK_HEC_TOKEN=your-hec-token
# TDB_SPLUNK_INDEX=tdb_audit

# YAML views (optional)
# TDB_VIEWS_DIR=/etc/tdb/views

# Column and row policies (optional, Mid-Market)
# TDB_POLICIES_FILE=/etc/tdb/policies.yml
```

---

## Security checklist

- [ ] `TDB_API_KEYS` is set to a generated secret
- [ ] `TDB_JWT_SECRET` is at least 32 random bytes (64 hex chars)
- [ ] `TDB_ADMIN_PASSWORD` is a strong password (not guessable)
- [ ] `TDB_CORS_ORIGINS` is set to specific origins, not `*`, if credentials are involved
- [ ] `TDB_LOG_FILE` path is writable and backed up (it's your tamper-evident audit trail)
- [ ] `TDB_REGISTRY_DB` path is on persistent storage (source registrations are stored here)
- [ ] For CSV sources on a bare `tdb serve` (non-Docker), `TDB_ALLOWED_DATA_DIR` is set to the directory holding your CSVs, so `file_path` can't escape to arbitrary files
- [ ] DB-managed API keys are created with the minimum required role (`read` for read-only integrations)
- [ ] Database sources use a least-privileged role (`SELECT` only — not a superuser, `root` or `sa`), and `TDB_ALLOW_PRIVILEGED_DB_ROLE` is unset
- [ ] PostgreSQL sources reached over an untrusted network use `"sslmode": "verify-full"` with a mounted `sslrootcert`
- [ ] Keys given to agents that should only run your views are scoped with `allowed_tools: ["list_views", "run_view"]`
