# Configuration

Create `config/packages/takt.yaml`:

```yaml
takt:
  domain: 'example.com'
  endpoint: 'https://takt.example.com'
  script_origin: null   # first-party origin to dodge ad-blockers (see below)
  api_key: '%env(TAKT_API_KEY)%'
  mode: 'inline'   # inline | cdn | asset
  outbound: false
  files: false
  file_extensions: []   # e.g. ['pdf', 'zip']; empty keeps the tracker default list
  tagged: false         # track elements marked with data-takt-event
  not_found: false      # track 404 pageviews
  exclude_localhost: true
  exclude: []           # path prefixes never tracked, e.g. ['/app', '/account']; requires mode: sdk
  nonce: null           # CSP nonce for the inline <script> (request-scoped)
```

## Options

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | string | `''` | The site domain registered in Takt. |
| `endpoint` | string | `https://takt.example.com` | Base URL of your Takt ingest endpoint. |
| `script_origin` | string\|null | `null` | First-party origin to serve the tracker + derive the endpoint from (`{origin}/api/event`) — dodge ad-blockers (`endpoint` wins over it). |
| `api_key` | string\|null | `null` | Ingest API key used for server-side events. |
| `mode` | string | `inline` | Client snippet mode: `inline`, `cdn`, or `asset`. |
| `outbound` | bool | `false` | Track outbound link clicks (the `outbound` token in `data-auto`). |
| `files` | bool | `false` | Track file download clicks (the `downloads` token in `data-auto`). |
| `file_extensions` | string[] | `[]` | Restrict download tracking to these extensions, e.g. `['pdf', 'zip']` — emitted as `data-downloads-ext`. Empty keeps the tracker's default list. |
| `tagged` | bool | `false` | Track elements marked in HTML with `data-takt-event` (the `tagged` token). |
| `not_found` | bool | `false` | Track 404 pageviews (the `404` token). |
| `exclude_localhost` | bool | `true` | Skip events when running on localhost. |
| `exclude` | string[] | `[]` | Path prefixes never tracked (segment-bounded), e.g. `['/app', '/account']`. **Requires `mode: sdk`** — core-php throws in other modes rather than silently dropping the paths. |
| `nonce` | string\|null | `null` | CSP nonce for the inline `<script>`. Request-scoped — set a static value only if your policy uses one. |

Autocapture is opt-in: `outbound`, `files`, `tagged` and `not_found` each add a token to the single `data-auto` attribute read by the bundled `takt.auto.js`; `file_extensions` narrows which downloads count.

## API key via environment variable

The `api_key` must be **ingest-scoped and domain-bound**. Keep it out of source control by referencing an environment variable:

```yaml
takt:
  api_key: '%env(TAKT_API_KEY)%'
```

```dotenv
# .env.local
TAKT_API_KEY=your-ingest-key
```

See [[Client-Side-Tracking]] and [[Server-Side-Events]] for usage.
