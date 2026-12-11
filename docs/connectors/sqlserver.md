# SQL Server Connector

The SQL Server connector provides read-only SQL access to a SQL Server database.
A source can be registered in two modes: **database-wide** (all tables in the
configured schema) or **single-table** (scoped to one specific table).

---

## Prerequisites

!!! warning "TDB does not include the SQL Server driver"
    The TDB Enterprise image does **not** contain the Microsoft ODBC Driver 18 for SQL Server,
    and we do not redistribute it. Without it, a SQL Server source registers but every query
    fails (`500`, logged as `Can't open lib 'ODBC Driver 18 for SQL Server'`). Download it
    **directly from Microsoft**, which also means you accept
    [Microsoft's licence terms](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server) for it yourself.

Add the driver in a thin image of your own, built on the TDB image you received. The
recipe follows [Microsoft's Debian install steps](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server) and keeps TDB's non-root user:

```dockerfile
FROM tdb-enterprise:vX.Y.Z
USER root
# Microsoft ODBC Driver 18 for SQL Server, from Microsoft's own repository.
# ACCEPT_EULA=Y accepts Microsoft's licence terms for the driver.
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && . /etc/os-release \
    && curl -fsSL -o /tmp/packages-microsoft-prod.deb \
       "https://packages.microsoft.com/config/debian/${VERSION_ID}/packages-microsoft-prod.deb" \
    && dpkg -i /tmp/packages-microsoft-prod.deb \
    && rm /tmp/packages-microsoft-prod.deb \
    && apt-get update \
    && ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18 libgssapi-krb5-2 \
    && apt-get purge -y curl \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*
USER tdb
```

```bash
docker build -t tdb-enterprise-sqlserver:vX.Y.Z .
docker run --rm --entrypoint odbcinst tdb-enterprise-sqlserver:vX.Y.Z -q -d
# [ODBC Driver 18 for SQL Server]
```

Run `tdb-enterprise-sqlserver:vX.Y.Z` wherever you ran `tdb-enterprise:vX.Y.Z`.
**Rebuild it on every upgrade**, from the new TDB image. The build needs access to
`packages.microsoft.com`; for an air-gapped host, build it where that is reachable and
move the image with `docker save` / `docker load`, as you move the TDB image. We check this
recipe against each release's image with a real SQL Server.

---

## Connection configuration

When registering a SQL Server source, the `connection` object requires:

| Key | Type | Required | Default | Description |
|---|---|---|---|---|
| `host` | string | Yes | — | SQL Server host or IP |
| `port` | integer | Yes | — | SQL Server port (typically 1433) |
| `database` | string | Yes | — | Database name |
| `user` | string | Yes | — | SQL Server login |
| `password` | string | Yes | — | Login password |
| `table` | string | No | — | Omit to register the whole database; set to scope to one table |
| `schema` | string | No | `"dbo"` | Schema name (scopes both modes) |
| `driver` | string | No | `"ODBC Driver 18 for SQL Server"` | ODBC driver **name** as listed in `odbcinst.ini`. From 0.35.0 a path, or text with `;`, `=`, `{` or `}`, is refused (400 `invalid_connection`): ODBC loads a library from a path given here |
| `trust_server_certificate` | boolean | No | `false` | Set `true` to accept self-signed certificates (dev / Docker only) |

### Connection string format

TDB constructs the pyodbc connection string internally as:

```
DRIVER={ODBC Driver 18 for SQL Server};SERVER={host,port};DATABASE={...};UID={...};PWD={...};Encrypt=yes;TrustServerCertificate=yes/no;
```

From 0.35.0 every value is braced, with `}` doubled, so a `;` or `=` in a password is part of the
password and cannot add a connection attribute.

Encryption is always enabled (`Encrypt=yes`). The `trust_server_certificate` field
controls whether the certificate chain is validated.

---

## Registration modes

### Database-wide (recommended)

Omit `table` to register an entire database as a single source. One registration
covers all tables in the configured `schema` (default `dbo`). Users can query any
table or write JOINs across tables using standard SQL.

```bash
curl -X POST http://localhost:8000/v1/sources \
  -H "Authorization: Bearer <YOUR_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "production_db",
    "source_type": "sqlserver",
    "connection": {
      "host": "sql.internal",
      "port": 1433,
      "database": "production",
      "user": "tdb_reader",
      "password": "s3cret",
      "schema": "dbo"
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
    { "name": "customers", "columns": [{"name": "id", "type": "int"}, ...] },
    { "name": "orders",    "columns": [{"name": "id", "type": "int"}, ...] }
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
    "source_type": "sqlserver",
    "connection": {
      "host": "sql.internal",
      "port": 1433,
      "database": "production",
      "user": "tdb_reader",
      "password": "s3cret",
      "table": "orders",
      "schema": "dbo"
    },
    "description": "Order records only",
    "tags": ["production", "finance"]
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
  schema endpoint reports — it does not restrict SQL. Queries are sent to SQL Server
  as-is, so a query against the `orders` source can still read (or JOIN) any table
  the configured login can see. If per-table sources are meant to be real access
  boundaries, give each source its own login whose grants cover only that table
  (see [Minimum required permissions](#minimum-required-database-permissions)).
- **Credentials are stored per source.** Each registration keeps its own copy of
  the connection config. When you rotate the login password, delete and
  re-register every source that points at that database — there is no update
  endpoint.
- **Overlapping sources duplicate the catalog.** A database-wide source plus
  single-table sources over the same tables expose the same data under several
  source names — in the sources list, in MCP tool responses, and in audit log
  entries. Pick one style per database unless you have a reason to mix them.

---

## Read-only enforcement

SQL Server has no session-level read-only flag equivalent to PostgreSQL's
`conn.read_only` or MySQL's `transaction_read_only`. Two layers are used instead:

1. **SQL validator** — TDB rejects any SQL that does not start with `SELECT`
   or `WITH`, and any SQL containing a write keyword (see
   [what SQL is accepted](../api/query.md#what-sql-is-accepted)),
   before it reaches the database. Returns HTTP 400 with a clear error message.

    !!! note "CTEs and the row ceiling on SQL Server"

        A `WITH … SELECT` query is accepted, but the row ceiling is **not**
        pushed into it as a `TOP` clause — `TOP` has to sit on the statement's
        final `SELECT`, and locating that means parsing the statement. The
        response is still capped and `truncated` is still accurate; SQL Server
        simply does more work before the rows are cut. Add your own `TOP` to a
        large CTE if that matters.

2. **Always-rollback transactions** — Every connection is opened with
   `autocommit=False`. After every query — including schema introspection and
   connection validation — the connection is **always rolled back** in the `finally`
   block. A write that somehow bypassed the validator would be rolled back and could
   not persist. One exception: a rollback does not undo a sequence's
   `NEXT VALUE FOR`. That needs `UPDATE` on the sequence, which a `SELECT`-only
   login does not have.

The production recommendation is to compound these application-level safeguards with
a database login that holds only `SELECT` permissions (see
[Minimum required permissions](#minimum-required-database-permissions)).

---

## Schema introspection

Schema is pulled live from `information_schema.columns`:

```bash
GET /v1/sources/<source_id>/schema
```

Results are filtered by the configured `schema` (default `dbo`). The response shape
depends on the registration mode:

- **Database-wide:** `tables` array is populated; `columns` is empty.
  Each element names a table and lists its columns in `ordinal_position` order.
- **Single-table:** `columns` array is populated; `tables` is null.
  Lists the registered table's columns in `ordinal_position` order.

The introspection query runs on demand — it always reflects the current live
database structure.

---

## Supported data types

The connector returns all SQL Server data types. Column types in the schema response
are the raw SQL Server `data_type` strings from `information_schema`. Examples:

| SQL Server type | Returned as |
|---|---|
| `int`, `bigint`, `smallint`, `tinyint` | `int`, `bigint`, `smallint`, `tinyint` |
| `decimal`, `numeric`, `float`, `real` | `decimal`, `numeric`, `float`, `real` |
| `varchar`, `nvarchar`, `char`, `nchar` | `varchar`, `nvarchar`, `char`, `nchar` |
| `datetime2`, `datetime`, `date`, `time` | `datetime2`, `datetime`, `date`, `time` |
| `bit` | `bit` |
| `uniqueidentifier` | `uniqueidentifier` |

Row values are serialised to JSON by the API layer. `datetime2` and
`uniqueidentifier` values are returned as strings.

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

Write your SQL using real database table names — your SQL is sent to SQL Server as-is.
There is no `data` alias for database sources (that's CSV-only). For database-wide
sources you can JOIN across any tables in the schema. SQL Server uses `TOP n` rather
than `LIMIT`. TDB injects `SELECT TOP <n>` into your query automatically if no `TOP`
clause is present. If your SQL already includes `TOP`, TDB leaves it unchanged.

Note: **do not use `LIMIT` in hand-written SQL for this connector** — SQL Server does
not support that syntax. Use `TOP n` instead:

```sql
-- Correct for SQL Server
SELECT TOP 200 * FROM orders WHERE status = 'open'

-- Incorrect — will cause a syntax error
SELECT * FROM orders WHERE status = 'open' LIMIT 200
```

---

## Minimum required database permissions

Create a dedicated read-only login for TDB:

```sql
-- Create a server-level login
CREATE LOGIN tdb_reader WITH PASSWORD = 'strong-password';

-- Create a database user mapped to the login
USE production;
CREATE USER tdb_reader FOR LOGIN tdb_reader;

-- Option 1: grant SELECT on a specific table
GRANT SELECT ON dbo.orders TO tdb_reader;

-- Option 2: use the db_datareader role (grants SELECT on all tables in the database)
ALTER ROLE db_datareader ADD MEMBER tdb_reader;

-- Option 3: grant SELECT on an entire schema
GRANT SELECT ON SCHEMA::dbo TO tdb_reader;
```

TDB does not need `INSERT`, `UPDATE`, `DELETE`, `CREATE`, or any other permission.

**Do not add the login to `db_owner`, and do not grant `VIEW SERVER STATE`, `VIEW SERVER
PERFORMANCE STATE`, `VIEW DATABASE STATE`, `VIEW DATABASE PERFORMANCE STATE` or the
`##MS_ServerStateReader##` role.** Every caller of a source runs as this one login, and those let
it read other sessions' SQL, with their values: the database's Query Store (which `db_owner` can
read), and with the server permissions every running request and the plan cache on the server,
other applications' included. With the grants above SQL Server refuses all of these views, and
**from enterprise 0.41.0 TDB refuses a login that holds any of them** (next section; see
[Security & updates](../security/updates.md)).

### Use a least-privileged role

**From enterprise 0.12.0, TDB refuses to query as a login in `sysadmin` or
`bulkadmin`, or holding `CONTROL SERVER` or `ADMINISTER BULK OPERATIONS`.**
Those can read server files with `OPENROWSET(BULK …)` inside a transaction
TDB rolls back, so every TDB key allowed to query the source would have that
reach. `sa` is refused. **From enterprise 0.41.0 it also refuses a login that
holds `VIEW DATABASE STATE` or `VIEW DATABASE PERFORMANCE STATE` on the source's
database**, which `db_owner`, `VIEW SERVER STATE`, `VIEW SERVER PERFORMANCE STATE`
and `##MS_ServerStateReader##` all carry: such a login reads other sessions' SQL
(see above). A refused query returns **403** (MCP: a tool error) and is audited
as `privileged_db_role`. The check runs on every new connection, so a grant made
after registration is caught too.

Check before registering, connected as the login to the source's database — the
result must be `0` (on SQL Server 2019 the `PERFORMANCE STATE` name is unknown and
counts as not held):

```sql
SELECT CASE WHEN IS_SRVROLEMEMBER('sysadmin') = 1
              OR IS_SRVROLEMEMBER('bulkadmin') = 1
              OR HAS_PERMS_BY_NAME(NULL, NULL, 'CONTROL SERVER') = 1
              OR HAS_PERMS_BY_NAME(NULL, NULL, 'ADMINISTER BULK OPERATIONS') = 1
              OR HAS_PERMS_BY_NAME(DB_NAME(), 'DATABASE', 'VIEW DATABASE STATE') = 1
              OR HAS_PERMS_BY_NAME(DB_NAME(), 'DATABASE', 'VIEW DATABASE PERFORMANCE STATE') = 1
            THEN 1 ELSE 0 END;
```

`TDB_ALLOW_PRIVILEGED_DB_ROLE=true` turns the check off for a deployment that
accepts the risk — see the [environment variables](../reference/environment-variables.md).

---

## Connection pooling

TDB opens and closes a connection for each query, and the ODBC driver manager reuses the
underlying session: pyodbc turns ODBC connection pooling on by default. Measured against
SQL Server 2022, a connect and close cost 3.2 ms with it against 24.5 ms without. TDB sets
manual commit on every connection it gets and rolls back after every query, and in the same
test an uncommitted change did not carry into the reused session. `TDB_POOL_SIZE` does not
apply to SQL Server.

---

## Troubleshooting

### `connection refused` on registration

TDB validates the connection by running `SELECT 1` when you call
`GET /v1/sources/<id>/schema`. If the host is unreachable or credentials are wrong,
you'll see HTTP 503:

```json
{"detail": "Source 'orders' (sqlserver) is not accessible."}
```

From 0.36.0 the application log says why, in a `source_unreachable` line (WARNING) with
the driver's error and the password masked, for example
`source_unreachable source_type=sqlserver reason=…`.

Check that:

- The `host` and `port` are reachable from the TDB server
- The `user` and `password` are correct
- The `database` exists and the login has `CONNECT` access

### Certificate errors in development

By default, TDB requires a trusted TLS certificate (`TrustServerCertificate=no`).
For development environments or Docker setups with self-signed certificates, set:

```json
"trust_server_certificate": true
```

Do not enable this in production — use a properly signed certificate instead.

### Named instances

If your SQL Server uses a named instance (e.g., `SQLSERVER\SQLEXPRESS`), supply the
instance name in the `host` field using a backslash:

```json
"host": "SQLSERVER\\SQLEXPRESS"
```

Named instances typically use a dynamic port. Either configure SQL Server Browser
to resolve the instance, or pin a static port and use that in the `port` field.

### ODBC driver not found

`Can't open lib 'ODBC Driver 18 for SQL Server'` in TDB's log means the image has no
driver: build the image in [Prerequisites](#prerequisites). To list the drivers an image
has:

```bash
docker run --rm --entrypoint odbcinst <image> -q -d
```

Set the `driver` field in the connection config to exactly match the name shown there. A path to the driver's library is refused; use the name.

### `permission denied` on query

If TDB can connect but queries fail, the database login may lack `SELECT` on the
target table or schema. Check your SQL Server grants (see
[Minimum required permissions](#minimum-required-database-permissions)).
