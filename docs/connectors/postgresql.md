# PostgreSQL Connector

The PostgreSQL connector provides read-only SQL access to a Postgres database.
A source can be registered in two modes: **database-wide** (all tables) or **single-table**
(scoped to one specific table).

---

## Connection configuration

| Key | Type | Required | Default | Description |
|---|---|---|---|---|
| `host` | string | Yes | — | Postgres host or IP |
| `port` | integer | Yes | — | Postgres port (typically 5432) |
| `dbname` | string | Yes | — | Database name |
| `user` | string | Yes | — | Database user |
| `password` | string | Yes | — | Database password |
| `table` | string | No | — | Omit to register the whole database; set to scope to one table |
| `schema` | string | No | `"public"` | Postgres schema name |
| `sslmode` | string | No | `"prefer"` | libpq [`sslmode`](https://www.postgresql.org/docs/current/libpq-ssl.html#LIBPQ-SSL-PROTECTION) — use `verify-full` to authenticate the server (from 0.12.0) |
| `sslrootcert` | string | No | — | CA certificate file for `verify-ca` / `verify-full`, as a path inside the TDB container (from 0.12.0) |
| `require_auth` | string | No | `"!password"` | libpq [`require_auth`](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNECT-REQUIRE-AUTH); the default refuses cleartext passwords unless `sslmode` is `verify-full` (from 0.12.0) |

---

## Registration modes

### Database-wide (recommended)

Omit `table` to register an entire database as a single source. One registration
covers all tables. Users can query any table or write JOINs across tables using
standard SQL.

```bash
curl -X POST http://localhost:8000/v1/sources \
  -H "Authorization: Bearer <YOUR_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "production_db",
    "source_type": "postgres",
    "connection": {
      "host": "db.internal",
      "port": 5432,
      "dbname": "production",
      "user": "tdb_reader",
      "password": "s3cret",
      "schema": "public"
    },
    "description": "Production database — all tables"
  }'
```

The schema endpoint returns all tables and their columns:

```json
{
  "source_name": "production_db",
  "columns": [],
  "tables": [
    { "name": "customers", "columns": [{"name": "id", "type": "integer"}, ...] },
    { "name": "orders",    "columns": [{"name": "id", "type": "integer"}, ...] }
  ]
}
```

### Single-table

Include `table` to scope the source to one specific table. Useful when you want
to expose individual tables as separate named sources (see
[Registering the same database more than once](#registering-the-same-database-more-than-once)).

```bash
curl -X POST http://localhost:8000/v1/sources \
  -H "Authorization: Bearer <YOUR_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "orders",
    "source_type": "postgres",
    "connection": {
      "host": "db.internal",
      "port": 5432,
      "dbname": "production",
      "user": "tdb_reader",
      "password": "s3cret",
      "table": "orders",
      "schema": "public"
    },
    "description": "Order records only"
  }'
```

The schema endpoint returns that table's columns in the `columns` field (`tables` is null).

Either mode pairs well with [**typed YAML views**](../api/views.md): pre-approved,
named queries — including cross-table JOINs — that consumers call by name instead
of writing raw SQL.

---

## Registering the same database more than once

Source **names** must be unique (case-insensitive; a duplicate name returns HTTP 409) —
the connection details do not. Registering the same database several times is
supported: one single-table source per table, or a database-wide source alongside
table-scoped ones. If you prefer the per-table approach:

```bash
# Register two tables from the same database as separate sources
POST /v1/sources  →  { "name": "orders",   "connection": { ..., "table": "orders" } }
POST /v1/sources  →  { "name": "products", "connection": { ..., "table": "products" } }
```

Cautions when doing this:

- **Table scoping is not query enforcement.** The `table` field scopes what the
  schema endpoint reports — it does not restrict SQL. Queries are sent to Postgres
  as-is, so a query against the `orders` source can still read (or JOIN) any table
  the configured database user can see. If per-table sources are meant to be real
  access boundaries, give each source its own database user whose grants cover
  only that table (see [Minimum required permissions](#minimum-required-database-permissions)).
- **Credentials are stored per source.** Each registration keeps its own copy of
  the connection config. When you rotate the database password, delete and
  re-register every source that points at that database — there is no update
  endpoint.
- **Overlapping sources duplicate the catalog.** A database-wide source plus
  single-table sources over the same tables expose the same data under several
  source names — in the sources list, in MCP tool responses, and in audit log
  entries. Pick one style per database unless you have a reason to mix them.

---

## Read-only enforcement

Read-only access is enforced at two independent layers:

1. **SQL validator** — TDB rejects any SQL that does not start with `SELECT`
   or `WITH`, and any SQL containing a write keyword (see
   [what SQL is accepted](../api/query.md#what-sql-is-accepted)),
   before it reaches the database. Returns HTTP 400 with a clear error message.

2. **Transaction-level read-only** — Every Postgres connection is opened with
   `connection.read_only = True`. This means the Postgres engine itself will reject
   any write attempt, even if it somehow bypassed the validator. You cannot accidentally
   grant write access by misconfiguring the validator.

3. **Privileged roles are refused** (from 0.12.0) — a read-only transaction
   stops writes to tables, but not functions such as `pg_read_file()` that
   reach the database server's own files. Whether those work depends on the
   role, so TDB refuses to query as one that could: see
   [use a least-privileged role](#use-a-least-privileged-role).

This means your `tdb_reader` database user does not need `INSERT`, `UPDATE`, `DELETE`,
or `DDL` privileges — `SELECT` only is sufficient and recommended.

---

## Schema introspection

Schema is pulled live from `information_schema.columns`:

```bash
GET /v1/sources/<source_id>/schema
```

The response shape depends on the registration mode:

- **Database-wide:** `tables` array is populated; `columns` is empty.
  Each element names a table and lists its columns in `ordinal_position` order.
- **Single-table:** `columns` array is populated; `tables` is null.
  Lists the registered table's columns in `ordinal_position` order.

The introspection query runs on demand — it always reflects the current live
database structure.

---

## Supported data types

The connector returns all Postgres data types. Column types in the schema response are
the raw Postgres `data_type` strings from `information_schema`. Examples:

| Postgres type | Returned as |
|---|---|
| `integer`, `bigint`, `smallint` | `integer`, `bigint`, `smallint` |
| `numeric`, `real`, `double precision` | `numeric`, `real`, `double precision` |
| `character varying`, `text` | `character varying`, `text` |
| `boolean` | `boolean` |
| `date` | `date` |
| `timestamp without time zone` | `timestamp without time zone` |
| `timestamp with time zone` | `timestamp with time zone` |
| `jsonb`, `json` | `jsonb`, `json` |
| `uuid` | `uuid` |

Row values are serialised to JSON by the API layer. Timestamps and UUIDs are returned
as strings.

---

## Row limit

The default query limit is **100 rows**. The hard cap is **1,000 rows**.

```json
{
  "source_id": "...",
  "sql": "SELECT * FROM orders",
  "limit": 500
}
```

Write your SQL using real database table names — your SQL is sent to Postgres as-is.
There is no `data` alias for database sources (that's CSV-only). For database-wide
sources you can JOIN across any tables in the schema.

The `limit` field in the query request sets the per-query maximum. TDB appends `LIMIT <n>` to
your SQL if no `LIMIT` clause is present. If your SQL already contains a `LIMIT` clause, TDB
uses it as-is.

---

## Minimum required database permissions

Create a dedicated read-only user for TDB:

```sql
-- Create a dedicated read-only role
CREATE ROLE tdb_reader LOGIN PASSWORD 'strong-password';

-- Grant SELECT on specific tables
GRANT SELECT ON TABLE public.orders TO tdb_reader;
GRANT SELECT ON TABLE public.products TO tdb_reader;

-- Or grant SELECT on all current and future tables in a schema
GRANT SELECT ON ALL TABLES IN SCHEMA public TO tdb_reader;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO tdb_reader;

-- Grant schema usage (required for any table access)
GRANT USAGE ON SCHEMA public TO tdb_reader;
```

TDB does not need `CREATE`, `INSERT`, `UPDATE`, `DELETE`, or `TRUNCATE` permissions.

### Use a least-privileged role

**From enterprise 0.12.0, TDB refuses to query through a role that can reach
the database server's host**: a superuser, or a member of
`pg_read_server_files`, `pg_write_server_files` or `pg_execute_server_program`.
From 0.38.2, a member of any superuser role is refused too: it can make itself
superuser with `set_config('role', …)`.
Such a role can read server files with `pg_read_file()` even inside a
read-only transaction, so every TDB key allowed to query the source — `read`
included — would have that reach too.

**From 0.42.0, a member of `pg_read_all_stats` is refused too**, and so a member of
`pg_monitor`, which contains it, directly or through another role. Such a role sees the
SQL of every session on the server in `pg_stat_activity`, other databases and other
applications included, with its values, so every caller of the source could read it.
A grant `WITH INHERIT FALSE` still counts: `set_config('role', …)` reaches it. The check runs whenever TDB opens a
connection; a refused query returns **403** (MCP: a tool error) and is audited
as `privileged_db_role`.

Check a role before registering it:

```sql
SELECT EXISTS (SELECT 1 FROM pg_roles s
               WHERE s.rolsuper AND pg_has_role(current_user, s.oid, 'MEMBER')) AS superuser,
       pg_has_role(current_user, 'pg_read_server_files', 'MEMBER') AS read_files,
       pg_has_role(current_user, 'pg_write_server_files', 'MEMBER') AS write_files,
       pg_has_role(current_user, 'pg_execute_server_program', 'MEMBER') AS run_programs,
       pg_has_role(current_user, 'pg_read_all_stats', 'MEMBER') AS read_all_stats;
```

All five should be `false`.

!!! warning "Upgrading a source on a managed service's admin user (0.42.0)"
    A managed service's admin role may hold `pg_monitor`: Neon's default role does,
    and Amazon RDS's master user can see every connection. A source registered with
    such a user is refused after upgrading to 0.42.0. Run the query above as the
    source's user before upgrading, and if `read_all_stats` is `true`, create a role
    with only the [minimum permissions](#minimum-required-database-permissions).

### `pg_stat_statements` is refused

The `pg_stat_statements` extension keeps the SQL every session of a role ran, and every
caller of a source shares its role. On PostgreSQL 15 the text TDB's queries leave there
keeps their values; from 16 values are replaced by `$1`, `$2`, …, but table and column
names remain. **From 0.42.0 TDB refuses SQL naming `pg_stat_statements`** (the view, the
function and `pg_stat_statements_info`), with a 400 audited `sql_validation_failed`, on
REST, MCP and the wire gateway. The name is matched anywhere in the statement, quotes
included, so a column whose name starts with it is refused too. If the extension is
installed in the source's database, also take it away from TDB's role:

```sql
REVOKE ALL ON pg_stat_statements FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION pg_stat_statements(boolean) FROM PUBLIC;
``` If a deployment genuinely must use such a role,
`TDB_ALLOW_PRIVILEGED_DB_ROLE=true` turns the check off — see the
[environment variables](../reference/environment-variables.md).

### Stop callers ending each other's queries

Every caller of a source runs as its one database role, and PostgreSQL lets a role
cancel or end its own sessions. **From 0.38.4 TDB refuses SQL naming
`pg_terminate_backend` or `pg_cancel_backend`**, and the functions that run SQL given as
text (`query_to_xml…`, `ts_stat`, `ts_rewrite`), so one key cannot end another's query.
From 0.38.8 the advisory-lock functions (`pg_advisory_*`, `pg_try_advisory_*`) are refused too:
a session lock outlives a rollback, so a read could hold one against your own applications,
and with `TDB_POOL_SIZE` set a pooled connection kept it after the query. The pool now
releases every advisory lock when a connection comes back.
A list of names cannot cover every way to call a function, so also take the right away
in the database, which stops the call however it is made:

```sql
REVOKE EXECUTE ON FUNCTION pg_catalog.pg_terminate_backend(integer, bigint) FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION pg_catalog.pg_cancel_backend(integer) FROM PUBLIC;
```

Run it as a superuser. It applies to every role in the database that has no explicit
grant, so check first that nothing else you run relies on those functions.

!!! warning "Upgrading a source registered as `postgres`"
    A source registered with the `postgres` superuser (common in development)
    is refused after upgrading to 0.12.0. Create a role as above and update the
    source's credentials.

---

## Connection pooling

By default TDB opens a **fresh connection per query** and closes it immediately after,
so it holds nothing open on your server between requests. From 0.5.0 you can set
`TDB_POOL_SIZE` to reuse connections instead (PostgreSQL only, off by default): each
registered source keeps up to that many open, closes idle ones after 5 minutes, and a
pooled session stays read-only across reuse exactly as a fresh one is. Count
`TDB_POOL_SIZE × PostgreSQL sources × TDB processes` against `max_connections` first; see
[connection pooling](../deployment/it-admin-guide.md#35-advanced) in the IT admin guide. A
pooler of your own (PgBouncer, RDS Proxy) between TDB and Postgres also works.

---

## Troubleshooting

### `connection refused` on registration

TDB validates the connection by running `SELECT 1` when you call
`GET /v1/sources/<id>/schema`. If the host is unreachable or credentials are wrong,
you'll see HTTP 503:

```json
{"detail": "Source 'orders' (postgres) is not accessible."}
```

From 0.36.0 the application log says why, in a `source_unreachable` line (WARNING) with
the driver's error and the password masked, for example
`source_unreachable source_type=postgres reason=…`.

Check that:
- The `host` and `port` are reachable from the TDB server
- The `user` and `password` are correct
- The `dbname` exists and the user has `CONNECT` privilege

### `permission denied` on query

If TDB can connect but queries fail, the database user may lack `SELECT` on the
target table. Check your Postgres grants (see [Minimum required permissions](#minimum-required-database-permissions)).

### SSL connections

From enterprise 0.12.0 the `connection` object takes `sslmode` and
`sslrootcert` with libpq's meaning. The default remains `prefer`, which encrypts
when the server supports it **but does not check the server's identity**. For a
database reached over a network you do not control, use:

```json
{"sslmode": "verify-full", "sslrootcert": "/certs/db-ca.pem"}
```

with the CA file mounted into the container.

Independently of `sslmode`, TDB **never sends the database password in
cleartext** unless the server's identity was verified (`verify-full`): it sets
libpq's `require_auth=!password`. SCRAM-SHA-256 and MD5 — every supported
PostgreSQL default — are unaffected. A server configured for cleartext
`password` authentication is refused with `server requested a cleartext
password`; use `verify-full`, or set `require_auth` explicitly to accept the
risk.
