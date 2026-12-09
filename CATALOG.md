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

### Mailbox

Lets visitors of your site send you messages with optional photos,
**without signing in**, and lets your program read them with your site's
key. Good for client feedback, contact forms and simple orders.

- **Lives on your site's host**, under its own path, so your pages need no
  CORS setup.
- **Sending (public):** a `multipart/form-data` POST with a text, an
  optional name, an optional JSON `data` field and up to 5 photos (JPG,
  PNG or WebP, checked by content).
- **Reading (with your key):** list messages by thread with cursor
  pagination, download photos, mark as read, delete a message or a whole
  thread.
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
