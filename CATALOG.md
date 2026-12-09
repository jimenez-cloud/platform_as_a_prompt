# Catalog

Components you (or your agent) can request. Each is a hosted service with
an HTTP API: you receive a URL and a key, never access to the machines that
run it.

Every component enforces its own limits (storage quotas, request rates,
size caps). The numbers below are the defaults; ask for different ones in
your request and explain why.

## ✅ Available

### Static site publisher

Publish static files (HTML, JavaScript, JSON, images, 3D models…) on your
own subdomain with HTTPS, uploaded from your program with a key. Good for
viewers, landing pages, catalogs and documents you send to clients. It does
not run server-side code.

- **You get:** a site on a subdomain of a domain the operator manages, and
  a key that can only write to that site.
- **API:** `PUT` a file, `DELETE` a file or a folder, list files, check
  usage. Every call goes to your own site's host with
  `Authorization: Bearer <key>`.
- **Behavior:** `.html` is never cached (every visit sees the latest);
  everything else is cached for a long time, so publish new versions in new
  folders and upload `index.html` last. Folders cannot be listed by
  visitors. File and folder names are limited to unaccented letters,
  digits, `.`, `_`, `~` and `-`.
- **Default limits:** 50 MB per file, 5 GB per site, 300 uploads per
  minute.
- **Errors you should handle:** `400` bad path, `401` bad key, `408` upload
  stalled, `413` file too large, `429` too many uploads (honor
  `Retry-After`), `503` busy (honor `Retry-After`), `507` out of space.

#### API reference

Route and field names are in Spanish (the service was first built for
Spanish speakers); use them exactly as written. Every call goes to your
site's own host, e.g. `https://viewer.example.com`, with
`Authorization: Bearer <key>`. Errors always come back as
`{"error": "message"}`.

| Method and route | What it does |
|---|---|
| `PUT /_api/archivos/{path}` | Upload or replace a file. The body is the raw file. Responds `201` with `ruta`, `bytes`, `etag` (sha256 of the content) and `tipo` (content type). |
| `DELETE /_api/archivos/{path}` | Delete a file: `204`, or `404` if it did not exist. |
| `DELETE /_api/archivos/{folder}/` | Delete a whole folder (note the trailing `/`): `{"borrados": n}`. |
| `GET /_api/archivos?prefijo={folder}/&despues={path}&limite={n}` | List your files in path order (`limite` 1 to 1000, default 200). If there are more, `siguiente` holds the path to pass as `despues`; otherwise `null`. |
| `GET /_api/uso` | `usado_bytes`, `limite_bytes` and `archivos` (file count). |

- The content type is taken from the file extension when you do not send
  `Content-Type`, so the simplest upload sends none.
- `https://{site}/folder/` serves `folder/index.html`; `/folder` without the
  slash redirects to `/folder/`.

```bash
# Upload (index.html last), then check usage.
curl -X PUT -H "Authorization: Bearer $KEY" --data-binary @style.css \
  https://viewer.example.com/_api/archivos/style.css
curl -X PUT -H "Authorization: Bearer $KEY" --data-binary @index.html \
  https://viewer.example.com/_api/archivos/index.html
curl -H "Authorization: Bearer $KEY" https://viewer.example.com/_api/uso
```

### Mailbox

Lets visitors of your site send you messages with optional photos,
**without signing in**, and lets your program read them with your site's
key. Good for client feedback, contact forms and simple orders.

- **Lives on your site's host**, under its own path, so your pages need no
  CORS setup.
- **Sending (public):** `POST /_buzon/{mailbox}/{thread}` as
  `multipart/form-data`, with the fields `texto` (required, up to 4 000
  characters), `nombre` (optional, up to 100), `datos` (optional JSON, up to
  16 KB), `cf-turnstile-response` (if the mailbox requires Turnstile; it
  must come **before** the photos) and `fotos` (up to 5 JPG, PNG or WebP
  files, checked by content). Responds `201 {"id": "…"}`.
- **Reading (with your site's key):**

  | Method and route | What it does |
  |---|---|
  | `GET /_api/buzon/{mailbox}/mensajes?hilo=&despues=&no_leidos=1&limite=` | Messages, oldest first (`limite` 1 to 200, default 50). `siguiente` is the `id` of the last message on the page; pass it as `despues` to continue or to poll for new ones. |
  | `GET /_api/buzon/{mailbox}/fotos/{photo_id}` | Download a photo. |
  | `POST /_api/buzon/{mailbox}/leidos` | Body `{"ids": [...]}`: mark as read → `{"marcados": n}`. |
  | `DELETE /_api/buzon/{mailbox}/mensajes/{id}` | Delete one message and its photos. |
  | `DELETE /_api/buzon/{mailbox}/hilos/{thread}` | Delete a whole thread → `{"borrados": n}`. |

- **Mailbox errors:** `400` invalid field or photo, `403` Turnstile missing
  or failed (or the form is not on your site), `404` unknown mailbox, `413`
  photo too large, `429` too many messages (honor `Retry-After`), `503` busy
  or verification unavailable, `507` mailbox or thread full.
- **Spam protection:** per-sender and per-thread rate limits, a separate
  quota per mailbox, and optional (recommended) Cloudflare Turnstile. Forms
  only work from pages published on your own site.
- **Retention:** threads are deleted after 6 months without new messages
  (configurable).
- **Default limits:** 1 GB and 20 000 messages per mailbox, 500 per thread,
  4 000 characters per message, 5 MB per photo.

### Phone notifications

Push notifications to Android phones through the open-source
[ntfy](https://ntfy.sh) app. A mailbox can notify you on every new message
(the notification never includes the message content), or your program
can publish its own notifications with a key limited to your topics.

- **You get:** one or more topics, a reader account for each person who
  should receive them, and optionally a publishing key.
- **Limitations:** Android only for now; notifications are kept for 12
  hours, so do not use them as the only record of anything important.

## 💡 Ideas

These pieces already run for other projects but are not yet open as
components. Opening one up is much cheaper than building something new:
if one fits your problem, ask for it with the "Something new" template.

| Idea | What for |
|---|---|
| Link shortener with statistics | Short links on your own domain that count clicks and can expire |
| PDF generation | Turn an HTML page or an office document into a PDF (quotes, spec sheets) |
| "Sign in with Google" | Let your users sign in to your pages with their Google account |
| Privacy-friendly analytics | Know how many people visit your sites, without cookies |
| Data collections | Store, read and search records (clients, orders, quotes) from your program through a simple API, without running a database |

## What is not offered

- Access to servers, containers, clusters or databases.
- Running your own code on the platform.
- Email sending.
- Guarantees: this is an open demonstration run by one person.
