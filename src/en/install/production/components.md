---
title: External Services
order: 2
source_hash: 25830d0ffb4683db
---

[[toc]]

# External services {#внешние-сервисы}

Deployment of services that StormBPMN depends on: object storage, Redis, PlantUML, document conversion, and email. The basic checklist and load balancer are covered in the [Production deployment overview](./README.md).

## S3 Storage for Files {#s3-хранилище-для-фаилов}

### What is stored in S3: {#что-хранится-в-s3}

-   **Business process images** - schemas and diagrams
-   **User avatars** - profile images
-   **Document templates** - for report generation
-   **Attachments** - files attached to processes

::: tip What to choose if there is no corporate S3
StormBPMN works with any S3-compatible storage that supports path-style addressing.
For self-host, we recommend **[SeaweedFS](#рекомендуемое-решение-seaweedfs)**: a single container,
Apache 2.0 license, keys and buckets are configured via environment variables. The
[quick start script](/en/install/quickstart/QUICKSTART_SCRIPT.md) installs it as well.
:::

::: warning MinIO no longer distributes images
Since autumn 2025, MinIO has stopped publishing community images: `quay.io/minio/minio` and `minio/minio` from
Docker Hub cannot be downloaded, and the client `mc` from `dl.min.io` is also unavailable. An already running MinIO
will continue to work with StormBPMN; it is not necessary to change it. For new installations, use SeaweedFS
or corporate S3.
:::

### Recommended Solution: SeaweedFS {#рекомендуемое-решение-seaweedfs}

#### Startup {#запуск}

```bash
export STORM_S3_SECRET="$(openssl rand -hex 32)"
docker run -d \
  --name seaweedfs \
  --restart unless-stopped \
  -p 8333:8333 \
  -v seaweedfs_data:/data \
  -e AWS_ACCESS_KEY_ID=stormbpmn \
  -e AWS_SECRET_ACCESS_KEY="$STORM_S3_SECRET" \
  -e S3_BUCKET=storm-uploads,storm-users,storm-imports \
  chrislusf/seaweedfs:4.52
```

Store the generated secret in your secret manager: use **the very same value** for the application's `S3_SECRET_KEY`. `STORM_S3_SECRET` exists only in your current shell session, so do not lose it.

The default image starts `weed mini -dir=/data`: all SeaweedFS components and the S3 API run in a single process on port **8333**. On the first start, the container creates a user with keys from `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` and buckets from `S3_BUCKET`; on subsequent starts, it does not recreate anything.

::: warning Set the keys explicitly
Without `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, S3 in SeaweedFS works **without authentication**: anyone with network access to port 8333 can read and delete files.
:::

Expose only port `8333` externally. The other ports `weed mini` (master, filer, and admin web interfaces) have no authentication, so do not expose them to users.

Pin the image tag (`chrislusf/seaweedfs:4.52`, not `latest`): this ensures the storage is updated only when you change the tag.

#### StormBPMN Environment Variables {#переменные-окружения-stormbpmn}

```bash
S3_ENDPOINT=http://seaweedfs:8333            # address used by the Storm server to access S3
S3_EXTERNAL_ENDPOINT=http://10.0.0.15:8333   # address used by browsers to open files
S3_ACCESS_KEY=stormbpmn
S3_SECRET_KEY=PASTE_SAME_SECRET_HERE
S3_BUCKET_UPLOADS=storm-uploads
S3_BUCKET_USERS=storm-users
S3_BUCKET_IMPORTS=storm-imports
S3_SINGLE_USERS_BUCKET=true
```

#### Verification {#проверка}

Open **Administration → System Check**: the "File Storage (S3)" card should be green, and the browser check should show no warnings. For details, see
["System Check"](/en/operation/system-check.md#проверка-фаилового-хранилища-из-браузера).

SeaweedFS documentation: [Quick Start with weed mini](https://github.com/seaweedfs/seaweedfs/wiki/Quick-Start-with-weed-mini),
[Amazon S3 API](https://github.com/seaweedfs/seaweedfs/wiki/Amazon-S3-API).

### AWS SDK checksum compatibility with S3-compatible storage (cloud.ru OBS)

Starting with **AWS SDK for Java 2.x 2.30.0**, the SDK **automatically adds CRC32 checksums** to object-upload requests (such as `PutObject`). Some S3-compatible gateways handle these requests differently from Amazon S3. If the initial **System Check → File Storage (S3)** fails with cloud.ru OBS or another compatible service, inspect the response and logs for checksum errors. This is a **possible compatibility issue**, not a confirmed diagnosis for every OBS deployment.

For an **AWS SDK that supports these standard environment variables**, try limiting optional checksum calculation/validation to required operations:

```bash
AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
AWS_RESPONSE_CHECKSUM_VALIDATION=WHEN_REQUIRED
```

For Helm installations, add these values to the root `extraEnv` list in your `values.yaml` (preserve any existing entries):

```yaml
extraEnv:
  - name: AWS_REQUEST_CHECKSUM_CALCULATION
    value: WHEN_REQUIRED
  - name: AWS_RESPONSE_CHECKSUM_VALIDATION
    value: WHEN_REQUIRED
```

See the [AWS SDK for Java documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/s3-checksums.html). Required integrity checks remain enabled. **Note:** these variables only affect SDKs that recognize them. Setting them in the StormBPMN container does **not** guarantee that its built-in S3 client will change behavior; unsupported clients may require an application-level fix.

After changing the configuration, repeat the test-object write/read/delete check and verify file access **from the browser**. If it still fails, inspect `S3_ENDPOINT`, region, path-style/virtual-host-style addressing, bucket permissions, and `400`, `InvalidRequest`, `SignatureDoesNotMatch`, or checksum errors. See [System Check](/en/operation/system-check.md).

### S3 Environment Variables {#переменные-окружения-s3}

| Variable                 | Description                               | Example Value           |
|----------------------------|----------------------------------------|---------------------------|
| **S3_ENDPOINT**            | Storage URL                          | `http://192.168.0.4:8333` |
| **S3_ACCESS_KEY**          | Access key                           | `stormbpmn`               |
| **S3_SECRET_KEY**          | Secret key                         | `<секрет>`                |
| **S3_REGION**              | Storage region — set it if your storage has one | `ru-3`      |
| **S3_BUCKET_UPLOADS**      | Default bucket                     | `storm-uploads`           |
| **S3_BUCKET_USERS**        | Bucket for users                | `storm-users`             |
| **S3_BUCKET_IMPORTS**      | Bucket for imports                     | `storm-imports`           |
| **S3_SINGLE_USERS_BUCKET** | Single bucket mode for users | `true`                    |
| **S3_EXTERNAL_ENDPOINT**   | Address at which the **browser** opens file links (optional) | `https://s3.company.com`  |

Create the `S3_BUCKET_UPLOADS` bucket in advance: the application does not create it when uploading files. The application creates user and import buckets on the first write if the key has permission to create buckets. If the storage does not let the application create a bucket, [System Check](/en/operation/system-check.md) shows what to fix.

::: tip S3_EXTERNAL_ENDPOINT
The Storm server accesses the storage via `S3_ENDPOINT` (usually an internal address), while users are issued temporary (presigned) links to files that their browser opens. If the internal address is not accessible from user computers, specify the external address of the same storage in `S3_EXTERNAL_ENDPOINT`. If the variable is not set, links are constructed using `S3_ENDPOINT`. The [System Check](/en/operation/system-check.md#проверка-фаилового-хранилища-из-браузера) verifies the operation of this address from the browser. After changing `.env`, restart the container.
:::

When using a different S3 storage compatible with AWS SDK v2, you may also need to:
- Set the `S3_REGION` variable to match your storage configuration
- Set the `S3_VIRTUAL_HOST=true` variable for vHosted addressing type (default is `false` for Path-Style)

:::info Single User Bucket
- For a fresh installation, we recommend using `S3_SINGLE_USERS_BUCKET=true`.
- If you already have Storm installed and connected to an S3 storage where each user has their own bucket (of the form `user123`),
you can migrate them to a single bucket (for example, `storm-users`), specify it in the `S3_BUCKET_USERS` variable,
and switch the operating mode to `S3_SINGLE_USERS_BUCKET=true`. In this case, the path to user files will
look like `s3://storm-users/user123/...`
:::

---

## Video in Prism {#prism-video}

### Playback and storage {#prism-video-playback}

The player receives video through Storm in pieces: `Range` requests and `206 Partial Content` responses. The original video is not deleted after processing: it stays in S3 for as long as Prism files are retained, and the player plays it. Allow for this when you size the storage and write lifecycle rules: a rule that expires objects sooner will break playback.

If your own load balancer or reverse proxy sits in front of the container, configure it as described below.

### If an external load balancer or reverse proxy sits in front of Stormbpmn {#prism-external-lb}

These rules apply to every hop between the browser and the container: nginx, HAProxy, NGINX Ingress, Traefik, Envoy, a corporate WAF. If there are several, configure each one. The addresses in question are:

- `GET /api/v1/prism/runs/{runId}/files/{fileId}/stream?ticket=…` — the video or audio stream itself;
- `POST /api/v1/prism/runs/{runId}/files/{fileId}/media-ticket` — issues the temporary `ticket` pass to that stream.

::: warning nginx built into the image
Turning off buffering and masking `ticket` in the nginx inside the Stormbpmn image will arrive in an upcoming image update. Until your image version includes it, `ticket` ends up in the container log (stdout). Your external proxy needs the same rules either way: the image settings do not affect it.
:::

#### Do not buffer the stream {#prism-lb-buffering}

A buffering proxy tries to pull the response from Storm faster than the browser reads it and stores the video in memory or in a temporary file. Seeking becomes slow, the proxy disk fills up, and long requests time out. For `…/stream`:

- pass the response on as it arrives, with no buffer and no cache;
- do not enable gzip, brotli or any other compression;
- pass the `Range`, `If-Range`, `Accept-Ranges`, `Content-Range` and `Content-Length` headers and the `206` and `416` status codes through unchanged. Seeking does not work without them.

Storm does not send `X-Accel-Buffering: no` for this stream, so buffering has to be turned off in the proxy settings.

#### Hide `ticket` and do not cache passes {#prism-lb-ticket}

`ticket` is a temporary pass to the file: it is valid for 30 minutes and can be used more than once. Anyone who reads it in a log can open the recording while the pass is valid. Mask it in access logs (and in error, WAF and APM logs) the same way as `access_token` and `refresh_token`: the simplest option is not to log the query string at all.

Storm returns `…/media-ticket` and `…/stream` responses with `Cache-Control: no-store`. Do not override this header, and do not cache these addresses on a proxy or CDN.

#### Timeouts and request size {#prism-lb-limits}

- Recordings are uploaded through the Storm server, and a Prism recording can be up to 50 MB. The `50M` / `50m` values in the basic nginx and Ingress examples are not enough: with the multipart form overhead the request is larger, and the proxy responds with `413`. Raise `client_max_body_size` (in ingress-nginx, `proxy-body-size` on the main Ingress) to at least `60M`, preferably `100M` as in the built-in nginx.
- Avoid short timeouts for playback. Limits on the **total** duration of a request are the most harmful: they cut off a long stream even while data is flowing.

#### nginx {#prism-lb-nginx}

```nginx
# in the http block
log_format storm_no_query '$remote_addr - [$time_local] "$request_method $uri $server_protocol" '
                          '$status $body_bytes_sent "$http_user_agent"';

# in the server block
client_max_body_size 100M;

location ~ ^/api/v1/prism/runs/[^/]+/files/[^/]+/(?:media-ticket|stream)$ {
    access_log /var/log/nginx/access.log storm_no_query;
    error_log  /var/log/nginx/error.log crit;

    proxy_pass http://127.0.0.1:8080;   # your Storm upstream
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_buffering off;
    proxy_cache off;
    gzip off;
    proxy_read_timeout 300s;   # pause between chunks from Storm, not the viewing time
    send_timeout 300s;         # pause between chunks towards the browser
}
```

#### Kubernetes: NGINX Ingress (ingress-nginx) {#prism-lb-ingress}

Buffering is off by default in ingress-nginx, but it may have been turned on in the global ConfigMap. Annotations apply to the whole Ingress object, so it is convenient to create a separate one for the Prism addresses. Note that `use-regex: "true"` changes how all paths of this host are matched, including those of the main Ingress, and restrictions set on the main Ingress (by IP, for example) do not carry over to the separate one, so repeat them.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: stormbpmn-prism-media
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/enable-access-log: "false"   # keeps ticket out of the log
spec:
  ingressClassName: nginx
  tls:
    - hosts: [storm.example.com]
      secretName: storm-tls
  rules:
    - host: storm.example.com
      http:
        paths:
          - path: /api/v1/prism/runs/[^/]+/files/[^/]+/(media-ticket|stream)
            pathType: ImplementationSpecific
            backend:
              service:
                name: stormbpmn   # your installation's service
                port:
                  number: 80
```

If you need an access log for these addresses, keep it enabled and remove the query string from `log-format-upstream` in the controller ConfigMap instead: the standard `$request` variable includes `ticket`. The controller's error log can also contain the full address, so restrict access to it.

#### HAProxy, Traefik, Envoy, WAF {#prism-lb-other}

Option names depend on the version, so check the documentation for yours.

- **HAProxy.** Do not apply `compression` to `video/*` and `audio/*`, and do not enable `cache` for these paths. `timeout client` and `timeout server` limit pauses with no data transfer; set them to `300s`, for example. The standard `option httplog` writes the whole request line: define your own `log-format` with the path without the query string (`%HPO` instead of `%r`).
- **Traefik.** Do not attach the `buffering` or `compress` middleware to this route. Disable the access log for the router (`observability.accessLogs: false`) or drop the path field from the JSON log (`accesslog.fields.names.RequestPath=drop`). The entry point's `respondingTimeouts.readTimeout` limits reading the whole request, so raise it if uploads go over a slow link.
- **Envoy.** Set `timeout: 0s` on this route: by default 15 seconds are allowed for the whole response. Do not apply the `buffer` or `compressor` filters. In the access log format, replace the path with a variant without the query string.
- **Corporate WAF.** For `…/stream`, turn off full buffering and response body inspection, compression and caching; allow `Range` requests; mask `ticket` in event logs.

To check: open a recording in Prism and seek to the middle. In the browser developer tools, the `…/stream` request should get a `206` response with `Content-Range` and without `Content-Encoding`, and the proxy logs should not contain the `ticket` value.

### Direct upload of videos up to 5 GB {#prism-large-upload}

::: warning Not yet available in Enterprise
Direct browser-to-S3 (multipart) upload of recordings up to 5 GB currently works only in Stormbpmn Cloud. No setting, environment variable or flag turns it on in Enterprise. The rest of this section describes how to prepare your infrastructure for future support.
:::

There is nothing to change today: Prism uploads files through the Storm server, and the browser does not send them to S3 directly. Direct upload is designed for recordings up to 5 GB and no longer than 60 minutes.

#### Browser access to S3 {#prism-s3-access}

The user's browser will send the file in 32 MB parts straight to the storage, using temporary signed links.

- S3 needs an HTTPS address that user workstations can reach. If `S3_ENDPOINT` is internal, put the external address in `S3_EXTERNAL_ENDPOINT`: when it is set, links are signed for it, otherwise for `S3_ENDPOINT`.
- With `S3_VIRTUAL_HOST=false` (the default) a link looks like `https://s3.example.com/storm-imports/…`; with `true` it looks like `https://storm-imports.s3.example.com/…`. The latter needs a DNS record and a certificate for the name that includes the bucket.
- `storm-media` works with files through the same kind of links, so it must reach the external address too. The Storm server does not need it: the server talks to the storage via `S3_ENDPOINT`. When exchanging data with S3, `storm-media` currently picks up neither a corporate certificate authority nor the `HTTP_PROXY` / `HTTPS_PROXY` variables: it needs direct access without a proxy, and the S3 certificate has to come from a public authority.
- A reverse proxy in front of S3 must pass `Host` through unchanged (otherwise the signature will not match) and accept request bodies of at least 32 MB (`client_max_body_size`).

::: danger Isolated networks
If user computers cannot reach S3, do not enable direct upload unless there is a reverse proxy in front of the storage that they can reach.
:::

#### CORS on the imports bucket {#prism-s3-cors}

Recordings go to the `S3_BUCKET_IMPORTS` bucket. Create it in advance and allow `PUT` from the address of your installation:

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://storm.example.com"],
      "AllowedMethods": ["PUT"],
      "AllowedHeaders": ["*"],
      "MaxAgeSeconds": 3600
    }
  ]
}
```

```bash
aws s3api put-bucket-cors --bucket storm-imports \
  --cors-configuration file://cors.json \
  --endpoint-url https://s3.example.com
```

- Do not add `OPTIONS` to `AllowedMethods`: S3 answers preflight requests itself and rejects that value.
- You do not need `ETag` in `ExposeHeaders`: the Storm server asks S3 for the list of uploaded parts itself.
- Not every S3-compatible storage configures CORS per bucket. The open-source edition of MinIO, for example, sets allowed origins for the whole server with `MINIO_API_CORS_ALLOW_ORIGIN`.

It also helps to add an `AbortIncompleteMultipartUpload` lifecycle rule (after 2 days, say), so that abandoned parts do not take up space.

#### CSP on the reverse proxy {#prism-csp}

If your proxy adds a `Content-Security-Policy` header, add the address the browser sends parts to into `connect-src`: `https://s3.example.com`, or `https://storm-imports.s3.example.com` for virtual-host style. Leave `media-src` and `form-action` as they are: the player gets video through Storm.

#### Disk space for storm-media {#prism-storm-media-disk}

`storm-media` downloads the whole source file into the temporary directory `TMP_DIR` (`/tmp/storm-media` by default) and produces the audio and screenshots there.

- Mount a persistent volume on `TMP_DIR`: the queue of recording jobs is kept there too.
- Free space must be at least the file size plus 512 MB, or the job will not start. For recordings up to 5 GB plan for 10 GB or more, and more still if the volume also serves other attachment processing.
- Downloading the file from S3 is limited to 300 seconds by default (`FETCH_TIMEOUT_SEC`), so 5 GB needs about 17 MB/s. Raise the value on a slower network. Audio and video processing is limited by `FFMPEG_TIMEOUT_SEC` (1200 seconds).
- Processing a recording as a whole has upper limits too: the Storm server waits 20 minutes for the result (`PRISM_MEDIA_TIMEOUT`), and `storm-media` stops the job after 30 minutes (`JOB_TIMEOUT_SEC`). The download counts towards them, so raising `FETCH_TIMEOUT_SEC` alone may not be enough.

For deploying the service itself, see [Voice input (storm-media)](/en/ai/voice-input.md).

---

## Redis: Collaborative Diagram Editing {#redis-совместное-редактирование-диаграмм}

Redis is used for the **real-time collaborative diagram editing** feature. It provides:

-   **Pub/Sub** - message delivery between application instances (cursors, XML changes, presence)
-   **Session storage** - information about current collaborative editing participants

::: tip When is Redis required?
-   **Single StormBPMN instance** — Redis is **not required**. Data is stored in the application memory (InMemory mode)
-   **Multiple instances** (multi-instance / HA) — Redis is **mandatory** for synchronization between nodes
:::

### Installation {#установка}

```bash
# Запуск Redis в Docker
docker run -d \
  -p 6379:6379 \
  --name redis \
  redis:7-alpine
```

For production, it is recommended to set a password:

```bash
docker run -d \
  -p 6379:6379 \
  --name redis \
  redis:7-alpine \
  redis-server --requirepass your-secure-password
```

### Configuring Environment Variables {#настроика-переменных-окружения}

| Variable            | Description                | Example Value    | Required                |
| --------------------- | ----------------------- | ------------------ | -------------------------- |
| **REDIS_ENABLED**     | Enabling Redis         | `true`             | For multi-instance         |
| **REDIS_HOST**        | Redis host              | `192.168.0.7`      | When REDIS_ENABLED=true     |
| **REDIS_PORT**        | Redis port              | `6379`             | When REDIS_ENABLED=true     |
| **REDIS_PASSWORD**    | Redis password            | `your-password`    | If set on the server      |
| **REDIS_DATABASE**    | Redis database number | `0`                | Optional (default 0)  |
| **REDIS_TIMEOUT**     | Connection timeout     | `1000ms`           | Optional                |

### Functionality Check {#проверка-работоспособности}

After configuration, open one diagram in two browser tabs — you should see the avatars of other participants on the canvas and real-time synchronization of changes.

### Load Balancer Configuration for WebSocket {#настроика-балансировщика-для-websocket}

Collaborative editing uses **WebSocket** (STOMP over SockJS) via the path `/ws`. Ensure that the load balancer proxies WebSocket connections. A configuration example is provided in [the section above](README.md#конфигурация-nginx).

::: warning Sticky Sessions
When using multiple nodes behind the load balancer, WebSocket connections must support **sticky sessions** (node affinity) — otherwise, the SockJS fallback may not work correctly.
:::

---

---

## PlantUML server (optional) {#plantuml-сервер-опционально}

Provides UML diagram generation in the application interface.

:::info
If you used the [script](/en/install/quickstart/QUICKSTART_SCRIPT.md) for quick start,
PlantUML is already successfully deployed and connected to the system.
:::

### Installation {#установка-1}

```bash
# Запуск PlantUML сервера
docker run -d \
  -p 8090:8080 \
  --name plantuml \
  plantuml/plantuml-server:jetty
```

### Configuration {#настроика}

| Variable          | Description             | Example value            |
| ------------------- | -------------------- | -------------------------- |
| **PLANTUML_SERVER** | PlantUML server URL | `http://192.168.0.5:8090/` |

#### Additional protection (optional) {#дополнительная-защита-по-желанию}

By default, PlantUML downloads files from links in the diagram code (`!include https://…`), and the requests go out from the network where it runs. To allow only the libraries you need, set these environment variables for the PlantUML container:

| Variable                      | Description                                                                                                                  | Example value                                                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **PLANTUML_SECURITY_PROFILE** | Open only links from the list                                                                                                | `ALLOWLIST`                                                                                                                |
| **PLANTUML_ALLOWLIST_URL**    | Allowed link prefixes separated by `;`. If you need a file from a corporate server, add its address                         | `https://raw.githubusercontent.com/plantuml-stdlib/;https://raw.githubusercontent.com/tupadr3/plantuml-icon-font-sprites/` |
| **JAVA_TOOL_OPTIONS**         | Wait no longer than 10 seconds for a response from a link. Without it, if GitHub is unreachable from your network, a diagram with such a link can take up to 5 minutes to render | `-Dsun.net.client.defaultConnectTimeout=5000 -Dsun.net.client.defaultReadTimeout=10000`                                    |

Built-in libraries (`!include <C4/C4_Container>` and others) work without links and without internet access. If a link is not in the list, PlantUML draws the error "Cannot open URL" instead of the diagram.

---

---

## Document Conversion Service {#сервис-конвертации-документов}

Gotenberg renders diagram images — previews in lists, the image of a saved version, the diagram in a regulation document — and exports documents to PDF.

:::info
If you used the [script](/en/install/quickstart/QUICKSTART_SCRIPT.md) for a quick start,
Gotenberg is already successfully deployed and connected to the system.
:::

### Installing Gotenberg {#установка-gotenberg}

```bash
# Запуск Gotenberg
docker run -d \
  -p 3001:3000 \
  --name gotenberg \
  gotenberg/gotenberg:8
```

We recommend Gotenberg 8.33 or later for sharper diagram images. If the `gotenberg/gotenberg:8` image was pulled long ago, pull it again (`docker pull`) and recreate the container.

::: tip You can use our Gotenberg image
If external registries (Docker Hub) are prohibited in your organization, use the Gotenberg mirror in our private registry — this is the official image `gotenberg/gotenberg:8`, **signed with the same Cosign signature** as the main StormBPMN image, and available using the **same** login from the [Enterprise portal](/en/install/portal.md#доступ-к-образам):

```bash
docker run -d \
  -p 3001:3000 \
  --name gotenberg \
  registry.stormbpmn.com/stormbpmn-enterprise/gotenberg:8
```

The signature is verified in the same way as for the main image (see [Changelog → “Image signature verification (Cosign)”](/en/Changelog/README.md)). Transferring the image to the corporate registry — follow the instructions in the [Quick Start](/en/install/quickstart/QUICKSTART_MANUAL.md).
:::

### Configuration {#настроика-1}

| Variable        | Description                | Example Value           |
| ----------------- | ----------------------- | ------------------------- |
| **GOTENBERG_URL** | Conversion service URL | `http://192.168.0.5:3001` |
| **GOTENBERG_WAIT_FOR_EXPRESSION** | Optional. JavaScript expression that Gotenberg waits for on the page before printing to PDF. Do not change: the default value is suitable for Storm pages | `window.overlayReady != undefined && window.overlayReady` |

Gotenberg opens application pages at the address from the `baseUrl` setting in the administrative panel, so it must be set as well.

::: warning If Gotenberg is not connected
PDF export does not work, diagram images are rendered in a simplified form, and users see the notification “Gotenberg is not installed, contact your administrator” when saving a diagram. If `baseUrl` is not set, the same happens with the notification “The application address is not set, contact your administrator”.

Once Gotenberg is connected, diagram images are updated the next time the diagram is saved. You can check the connection in the admin panel on the “System Status” tab — see [“System Check”](/en/operation/system-check.md).
:::

#### Additional configuration for complex network setups {#дополнительная-настроика-для-сложных-сетевых-конфигурации}

If load balancers or complex SSL configurations are used, you may need to specify the direct container address:

**In the administrative interface:**

-   **gotenbergOverrideBaseUrl** - direct address: `http://corp.storm.internal`

Gotenberg opens Storm pages itself, so this address must be accessible from the Gotenberg container. If [“System Check”](/en/operation/system-check.md) reports that Gotenberg could not open the application page, specify the internal Storm address here.

---

---

## Configuring Email Notifications {#настроика-почтовых-уведомлении}

### Selecting an Email Provider {#выбор-проваидера-почты}

| Option          | When to Use                                                         | Configuration Complexity |
| ---------------- | -------------------------------------------------------------------------- | ------------------- |
| **ListMonk**     | You need to customize email layouts and texts, and maintain a sending log        | ⭐⭐                |
| **Simple SMTP** | Stormbpmn's ready-made emails are sufficient, and sending is done via a corporate SMTP      | ⭐                  |

::: tip Formatted emails in both options
In builds after October 7, 2026, all notifications (comments, approvals, invitations, access requests,
simulations, password recovery, etc.) are sent formatted: a card with a logo, header, button,
and a text version of the email. For SMTP, the layout is built into the application and requires no external resources — the logo
is embedded in the email itself. For ListMonk, the same templates are set up with a single click — see below.
:::

You must specify this value in the administrative panel so that correct URLs are generated in emails. This setting is required for any provider:

| Parameter    | Description                         | Example                          |
| ----------- | -------------------------------- | ------------------------------- |
| **baseUrl** | Base URL for links in emails | `https://stormbpmn.company.com` |

### Option 1: ListMonk (beautiful emails) {#вариант-1-listmonk-красивые-письма}

#### Installing ListMonk {#установка-listmonk}

```bash
# Скачивание конфигурации
 curl -LO https://github.com/knadh/listmonk/raw/master/docker-compose.yml

# Запуск (при необходимости измените порты в docker-compose.yml)
docker compose up -d
```

#### Configuring ListMonk {#настроика-listmonk}

1. **Open the admin panel**: `http://localhost:9000`
2. **Create a super-user** and log in to the system
3. **Configure general settings** (Settings → General):

    - Specify the default email address for sending

    ![Default email configuration](../../../install/production/list_monk_1.png)

4. **Configure SMTP** (Settings → SMTP):

    - Specify the corporate SMTP server parameters
    - Test the connection

    ![SMTP configuration](../../../install/production/list_monk_2.png)

5. **Create an API user**:

    - Users → New → Type: API
    - Role: Super Admin
    - Save the API token

    ![Creating an API user](../../../install/production/list_monk_3.png)

#### Environment variables for StormBPMN {#переменные-окружения-для-stormbpmn}

```bash
EMAIL_PROVIDER=listmonk
LISTMONK_BASE_URL=http://localhost:9000/api
LISTMONK_USERNAME=stormbpmn  # имя API пользователя
LISTMONK_PASSWORD=api-token-here  # API токен
```

#### Email templates {#шаблоны-писем}

##### Quick path: the "Configure basic templates in Listmonk" button {#быстрыи-путь-кнопка-«настроить-базовые-шаблоны-в-listmonk»}

In builds after October 7, 2026, you do not need to create templates manually. Open the admin panel
**Application Settings → "📧 Email" tab** and click **"Configure basic templates in Listmonk"**. Stormbpmn:

1. creates a transactional template in ListMonk for each notification type — with names like
   `Storm BPMN · NEW_COMMENT`, using the same layout as plain SMTP emails;
2. records the ID of each template in the corresponding setting (`commentEmailTemplateId`, etc. — see the table below).

You can then edit the templates directly in ListMonk: change texts, colors, logos — Stormbpmn will still
send emails using the IDs from the settings.

Pressing the button again is safe:

- a template that already exists in ListMonk under that name is **not recreated or overwritten** — your
  edits to it are preserved;
- a setting that already contains the ID of a **different** template (you linked the event to your own) is **not changed** —
  such settings are listed in a warning after the click;
- empty settings (and the placeholder `0`) are filled in.

::: warning Application permissions and address
The ListMonk user from `LISTMONK_USERNAME` needs permissions for templates (Super Admin, as in the step above).
The logo in ListMonk emails is loaded from the address `<baseUrl>/email/storm-logo.png` — ensure that `baseUrl`
is specified and accessible to recipients.
:::

If ListMonk refuses (incorrect login, unavailable), the button displays the reason and a list of already configured
events — pressing it again will complete the rest.

##### Manual configuration {#ручная-настроика}

If you manage your own templates, create them in ListMonk based on the topics in the table and record the ID of each template in the Stormbpmn admin panel.

::: warning Substitution syntax
Listmonk uses Go template syntax: variables are accessed via `{{ .Tx.Data.имя }}`, not `{имя}`. For example, `{{ .Tx.Data.diagram_name }}`.
:::

![Templates](../../../install/production/list_monk_4.png)

| Notification type                         | Setting in admin panel                  | Possible substitutions                                                                                                       |
| --------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **New comment**                   | `commentEmailTemplateId`             | `{{ .Tx.Data.comment_author }}`, `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`, `{{ .Tx.Data.html_text }}`     |
| **Approval request**              | `approvalTemplateId`                 | `{{ .Tx.Data.invite_author }}`, `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`                                 |
| **Password recovery**               | `restorePasswordTemplateId`          | `{{ .Tx.Data.restoreCode }}`                                                                                                |
| **Approval completed**              | `approvalCompletedTemplateId`        | `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`                                                                 |
| **User activation**              | `userActivationTemplateId`           | `{{ .Tx.Data.activation_token }}`                                                                                           |
| **Invitation to diagram**             | `secureUpdateTemlateId`              | `{{ .Tx.Data.invite_author }}`, `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`                                 |
| **Invitation + registration**           | `inviteDiagramAndRegisterTemplateId` | `{{ .Tx.Data.invite_author }}`, `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`, `{{ .Tx.Data.register_url }}`   |
| **Invitation to team**               | `teamInviteTemplateId`               | `{{ .Tx.Data.invite_author }}`, `{{ .Tx.Data.team_name }}`                                                                  |
| **Invitation to team + registration** | `teamInviteAndRegisterTemplateId`    | `{{ .Tx.Data.invite_author }}`, `{{ .Tx.Data.team_name }}`, `{{ .Tx.Data.register_url }}`                                   |
| **Access request to diagram**          | `accessRequestTemplateId`            | `{{ .Tx.Data.requester_name }}`, `{{ .Tx.Data.diagram_name }}`, `{{ .Tx.Data.diagram_url }}`, `{{ .Tx.Data.request_message }}` |
| **Warm-up emails (Storm Master)**     | `retentionEmailTemplateId`           | `{{ .Tx.Data.subject }}`, `{{ .Tx.Data.body }}` — the body is already ready HTML, output via `{{ with .Tx.Data.body }}{{ Safe . }}{{ end }}`. See ["Warm-ups"](/en/ai/retention.md) |

::: tip Typo in the key
The key `secureUpdateTemlateId` is specified **with a typo intentionally** — that is exactly how it is named in the system settings (without `p` in `Temlate`).
:::

#### Specify the template ID in the Stormbpmn admin panel {#укажите-id-шаблон-в-адмнике-stormbpmn}

![Templates in the admin panel](../../../install/production/list_monk_5.png)

### Option 2: Simple SMTP {#вариант-2-простои-smtp}

#### Environment Variables {#переменные-окружения}

| Parameter           | Description                                                  | Example                  |
| ------------------ | --------------------------------------------------------- | ----------------------- |
| **EMAIL_PROVIDER** | Enable simple SMTP                                     | `smtp`                  |
| **SMTP_HOST**      | SMTP host                                                 | `smtp.company.com`      |
| **SMTP_PORT**      | SMTP port                                                 | `587`                   |
| **SMTP_USERNAME**  | SMTP user                                         | `stormbpmn@company.com` |
| **SMTP_PASSWORD**  | SMTP password                                               | `secure-password`       |
| **SMTP_FROM**      | Sender email                                         | `stormbpmn@company.com` |
| **SMTP_PROTOCOL**  | SMTP/STARTTLS/SMTPS. STARTTLS - default              | `STARTTLS`              |
| **SMTP_USE_AUTH**  | `false` — do not use authentication, even if `SMTP_USERNAME` is specified. Without `SMTP_USERNAME`, authentication is not used for any value | `false`                 |

Emails sent via simple SMTP are already formatted (card, button, text version), and the logo is embedded in the email — nothing is loaded from the closed environment. You can verify sending using the **"Send test email"** button on the "📧 Email" tab of the admin panel: in case of an error, it displays the actual reason for the SMTP rejection.

#### Environment Variables {#переменные-окружения-1}

```bash
EMAIL_PROVIDER=smtp
SMTP_PROTOCOL=
SMTP_HOST=
SMTP_PORT=
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM=
SMTP_USE_AUTH=

```

::: tip Restart required
All SMTP settings are applied **only after a restart** of the application.
:::

### Testing Email Notifications {#тестирование-почтовых-уведомлении}

To verify email delivery, leave a comment with the following content:

```
@your.email@company.com test
```

---
