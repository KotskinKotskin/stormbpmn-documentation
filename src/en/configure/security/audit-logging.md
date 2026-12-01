---
title: Audit Logging
order: 4
source_hash: 82cf3e6e68d83a98
---

[[toc]]

# Audit Logging {#аудит-логирование}

Stormbpmn maintains a complete log of user actions: one audit entry is written for each "request + response" pair. Log delivery is configured via a **channel** (`AUDIT_CHANNEL`):

-   **`console`** — JSON strings in the application log (container stdout). Default value.
-   **`syslog`** — sending to an external SIEM via the Syslog protocol.
-   **`database`** — writing to a dedicated **TimescaleDB** database, separate from the business database.

---

## Enabling {#включение}

| Variable        | Description                              | Example value             |
| ----------------- | ------------------------------------- | --------------------------- |
| **AUDIT_ENABLED** | Enabling audit                      | `true`                      |
| **AUDIT_CHANNEL** | Log delivery channel                | `console` / `syslog` / `database` |

::: warning Audit is disabled by default
Without `AUDIT_ENABLED=true`, no log is kept at all, even if `AUDIT_CHANNEL` is specified. If the channel
is not specified, `console` is used.
:::

---

## What is logged {#что-попадает-в-журнал}

One entry is written for each "request + response" pair. Preflight requests `OPTIONS` (CORS preflight) are not logged. The rest is filtered as follows:

-   **Authenticated requests** (with the `Authorization` header) — all are logged, **except** paths from
    `AUDIT_EXCLUDE_AUTH_PATH`.
-   **Unauthenticated requests** — logged **only** for paths from `AUDIT_INCLUDE_UNAUTH_PATH`
    (by default — only login).

| Variable                    | Description                                                     | Default                               |
| ----------------------------- | ------------------------------------------------------------ |--------------------------------------------|
| **AUDIT_EXCLUDE_AUTH_PATH**   | Comma-separated RegExp — which authenticated paths to exclude    | `.*/heartbeat$` (service internal request) |
| **AUDIT_INCLUDE_UNAUTH_PATH** | Comma-separated RegExp — which unauthenticated paths to log | `.*/auth/signin$` (system login)         |

::: warning Nuances when specifying values
-   **Escape `$` where the value passes through Docker Compose.** In `docker-compose.yml`
    (section `environment:`) and in Portainer Stacks, `$` means variable substitution, so
    the regex end-of-line anchor must be doubled — `$$`:
    `AUDIT_EXCLUDE_AUTH_PATH=.*/heartbeat$$,.*/diagram/.*/autosave$$`. However, if the variable is set
    as a "raw" container value (the Env field for the container in Portainer, `docker run -e`) — `$`
    is taken literally, and doubling is not required. If in doubt — verify the actual value in
    the container: `docker exec stormbpmn printenv AUDIT_EXCLUDE_AUTH_PATH`.
-   **No spaces around commas.** The list is split strictly by comma; a space will end up inside
    the pattern and break the match.
-   **The pattern is matched against the entire path**, not by substring — start with `.*` to
    catch the path suffix.
:::

### Masking {#маскирование}

Before writing the values of sensitive fields in the body and query parameters, they are replaced with `XXX`:
`password`, `client_secret`, `access_token`, etc.

### Original User IP {#оригинальныи-ip-пользователя}

The user IP is recorded by the `syslog` channel (field `subjectIP`) and the `database` channel
(column `subject_ip`); the `console` channel does not record it.

The address in the log is set by nginx inside the StormBPMN image. By default it is the address
the connection came from. If your reverse proxy or load balancer sits in front of the container,
that is the proxy address, and every user in the log gets the same IP. The `X-Real-IP` and
`X-Forwarded-For` headers sent by your proxy do not change this on their own: they are not
trusted by default, otherwise any client could put someone else's address into the log.

To log the user address, list your proxies in the `TRUSTED_PROXIES` variable (image 9.30.275
and later):

| Variable            | Description                                                                                          | Example value                         |
| ------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **TRUSTED_PROXIES** | Comma-separated IP addresses or subnets of your proxies. Behind them nginx takes the client address from `X-Forwarded-For` | `172.18.0.10` / `172.18.0.10,10.20.0.5` |

The variable is read by the container running nginx: roles `FULLSTACK` (default) and `FRONT`.
Without it everything works as before.

**Which addresses to list.** nginx reads `X-Forwarded-For` from right to left and skips listed
addresses; the first address not on the list goes into the log. So list every hop between the
user and the container that appends `X-Forwarded-For`:

-   a proxy in the Docker network — the address of its container (the one every user has in the
    log now);
-   external load balancers and network devices (F5, HAProxy, ingress-nginx) — their addresses,
    if they send `X-Forwarded-For`.

If a hop does not send `X-Forwarded-For` (proxies TCP, does SNAT), the log shows the address of
that hop: a more precise address cannot be known until it starts sending the header.

Example: users → network device `10.20.0.5` (sends `X-Forwarded-For`) → proxy in the Docker
network `172.18.0.10` → StormBPMN:

```bash
TRUSTED_PROXIES=172.18.0.10,10.20.0.5
```

With `172.18.0.10` alone the log shows the device address `10.20.0.5`.

::: warning Trust only your own proxies
-   nginx takes a listed address at its word. Do not add addresses or subnets users connect to
    the container from: they would be able to put any address into the log.
-   List the exact proxy address rather than the whole Docker network. If a subnet is trusted and
    the container port is published (`-p 8081:8081`), connections to it may arrive from the
    Docker network gateway address — from the host itself or over IPv6. Such a client could also
    put any address into the log.
-   `0.0.0.0/0` and `::/0` are rejected.
:::

**Check.** On start the container log shows
`TRUSTED_PROXIES: адрес клиента берётся из X-Forwarded-For за прокси …` ("client address is taken
from X-Forwarded-For behind proxies …"), and the first field of the nginx access log is the user
address.

**An invalid value** stops the container with the reason in the log, for example
`TRUSTED_PROXIES: «proxy.local» — не IP-адрес и не подсеть` ("not an IP address or subnet"). Only
IP addresses and subnets are accepted: no host names, and IPv4 in plain form rather than
`::ffff:…`. If you replace `nginx.conf`, keep the line `include /tmp/nginx/conf.d/*.conf;` in it —
see [Replacing the internal nginx configuration](../../recipes/Replace_nginx_config.md).

::: tip Request limits per user
With `TRUSTED_PROXIES` the built-in nginx request rate limits apply to each user rather than to
all users behind the proxy together.
:::

---

## Channel `console` (default) {#канал-console-по-умолчанию}

The simplest mode: the audit record is serialized to JSON and written to the application log (container stdout). This is convenient when your stack already collects container logs (Loki, ELK, etc.) — no additional infrastructure is required.

Record structure: `timestamp`, `email`, `method`, `path`, `query`, `request`, `response`,
`status`.

---

## Channel `syslog` (SIEM) {#канал-syslog-siem}

Sending logs to an external SIEM via the Syslog protocol.

| Variable                | Description                    | Example value                   | Default |
| ------------------------- |-----------------------------|-----------------------------------|------------- |
| **SYSLOG_SERVERS**        | List of syslog servers      | `localhost:514,192.168.78.53:601` | ❌  |
| **SYSLOG_SOURCE**         | Application name in logs | `stormbpmn`                       | ✅          |
| **SYSLOG_MESSAGE_FORMAT** | Message format (`RFC_3164` / `RFC_5424` / `RFC_5425`)         | `RFC_3164`  | ✅          |

### Record Structure {#структура-записи}

```json
{
  "timestamp": "2007-12-03T10:15:30:55.000000",
  "sessionId": "n8o7vty4o78cymruxjor84unrjo",
  "source": "stormbpmn",
  "subject": "user@example.com",
  "subjectIP": "192.168.0.1",
  "object": "41bc85d9-1bb5-4d9b-97bd-0193d9807b8b",
  "resource": "diagram",
  "action": "CHANGE",
  "payload": {
    "method": "POST",
    "url": "/api/v1/diagram",
    "request": { "..." },
    "response": { "..." }
  },
  "result": "SUCCESSFUL"
}
```

### Event Types {#типы-событии}

| Action   | Description          |
| ---------- | ----------------- |
| **GET**    | View object  |
| **CREATE** | Create object  |
| **CHANGE** | Modify object |
| **DELETE** | Delete object  |

| Result        | Description          |
| ---------------- | ----------------- |
| **SUCCESSFUL**   | Successful operation |
| **CLIENT_ERROR** | Client error    |
| **SERVER_ERROR** | Server error    |

---

## Channel `database` (TimescaleDB) {#канал-database-timescaledb}

Writing the journal to a **separate TimescaleDB database** (essentially a standard PostgreSQL with an extension), isolated from the business database: its own connection pool, its own schema, and its own lifecycle. This is the recommended mode for independent audit storage: the journal is stored in a structured format, allowing SQL queries for forensics, while TimescaleDB automatically compresses and deletes outdated data.

### Why TimescaleDB {#зачем-timescaledb}

The audit table is a **hypertable** with time-based partitioning, which provides three built-in mechanisms out of the box:

-   **Partitioning** by `timestamp` (daily chunks) — fast range queries.
-   **Compression** of chunks older than 2 days (columnar compression, segmentation by `email`) — significant space savings and targeted forensics for "what did user X do".
-   **Retention**: chunks older than **14 days** are automatically removed (instant DROP, without heavy DELETE).

### Configuration {#настроика}

| Variable                  | Description                                              | Example value                               | Default |
| --------------------------- | ----------------------------------------------------- |-----------------------------------------------|---------|
| **AUDIT_DB_URL**            | JDBC-URL of the audit database (TimescaleDB)                       | `jdbc:postgresql://timescale:5432/storm_audit` | ❌        |
| **AUDIT_DB_USERNAME**       | Audit database user                                 | `audit`                              | ❌        |
| **AUDIT_DB_PASSWORD**       | Password                                                | `password`                                    | ❌        |
| **AUDIT_DB_BODY_MAX_CHARS** | Maximum number of characters in the body; excess is replaced with the marker `_originalChars` | `16384`                                       | ✅       |
| **AUDIT_DB_QUEUE_CAPACITY** | Write buffer capacity                                 | `10000`                                       | ✅       |
| **AUDIT_DB_BATCH_SIZE**     | Insert batch size                                  | `500`                                         | ✅       |
| **AUDIT_DB_FLUSH_INTERVAL_MS** | Maximum delay for flushing a batch, ms             | `1000`                                        | ✅       |

### Database Deployment Example {#пример-развертывания-базы-данных}

::: warning A Community build of TimescaleDB is required.
Use the `timescale/timescaledb` **Community license** image. The tag with the **`-oss` suffix is not suitable** — it is an Apache build without compression and segmentation, on which schema initialization will fail and the application will not start.
:::

A separate TimescaleDB instance is started with a single compose file — the image automatically creates the user, database, and extension `timescaledb`; no manual database configuration is required:

```yaml
name: storm-audit
services:
  audit:
    image: timescale/timescaledb:2.28.0-pg17 # Community-сборка, НЕ -oss
    restart: unless-stopped
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: storm_audit
      POSTGRES_USER: <логин>
      POSTGRES_PASSWORD: <пароль>
    volumes: ["audit-data:/var/lib/postgresql/data"]
volumes:
  audit-data:
```

```bash
docker compose up -d
```

Next, configure the application connection parameters according to the table above and restart it — Liquibase will apply the schema (table, hypertable, compression and retention policies) at startup. The application must have network access to this database at the address specified in `AUDIT_DB_URL` (shared Docker network or accessible host).

### Table structure `audit_log` {#структура-таблицы-audit-log}

| Column        | Type           | Description                                 |
| -------------- | ------------- | ---------------------------------------- |
| **timestamp**  | `timestamptz` | Request time                            |
| **email**      | `text`        | User (subject)                   |
| **session_id** | `text`        | Session ID                                |
| **subject_ip** | `text`        | User IP                          |
| **method**     | `text`        | HTTP method                               |
| **path**       | `text`        | Request path                             |
| **query**      | `text`        | Query string                             |
| **status**     | `integer`     | HTTP response status                       |
| **request**    | `jsonb`       | Request body  |
| **response**   | `jsonb`       | Response body                              |

Bodies are stored as `jsonb` — they can be used for structural queries. A body longer than
`AUDIT_DB_BODY_MAX_CHARS` is not stored in full, but is marked with the marker `{"_originalChars": N}`
(where `N` is the original length) to prevent the log from bloating. Non-JSON bodies are wrapped in a JSON string.

### Forensic Query Example {#пример-форензик-запроса}

"What did the user do today":

```sql
SELECT timestamp, method, path, status
FROM audit_log
WHERE email = 'user@company.com'
  AND timestamp >= current_date
ORDER BY timestamp DESC;
```

### Reliability {#надежность}

Database writes are **asynchronous**: the request thread only places the record in a buffer and immediately responds to the user, while a separate worker writes in batches. Auditing **never blocks or fails** a user request: if the database is unavailable or the buffer is full, records are discarded and logged in aggregate (ERROR), but the application continues to operate.

::: tip Configuring retention policies
Chunks of 1 day, compression for data older than 2 days, and a 14-day retention period are built-in policies defined during schema initialization. If a different retention period is required, you or your DBA can modify the policy using standard TimescaleDB functions (`add_retention_policy` / `remove_retention_policy`, etc.) on the `audit_log` table. The audit database is separate—manage its backup and maintenance independently of the business database.
:::