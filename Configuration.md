# Configuration

Create `config/packages/takt.yaml`:

```yaml
takt:
  domain: 'example.com'
  endpoint: 'https://taktlytics.com'   # defaults to the hosted Takt origin
  script_origin: null   # first-party origin to dodge ad-blockers (see below)
  api_key: '%env(TAKT_API_KEY)%'
  mode: 'inline'   # inline | cdn | asset | sdk
  outbound: false
  files: false
  file_extensions: []   # e.g. ['pdf', 'zip']; empty keeps the tracker default list
  tagged: false         # track elements marked with data-takt-event
  not_found: false      # track 404 pageviews
  exclude_localhost: true
  nonce: null           # CSP nonce for the inline <script> (request-scoped)

  # Advanced options — omit a key (null) to keep the tracker default.
  sample_rate: null     # e.g. 0.5 keeps ~50% of hits
  track_query: null     # true keeps the raw query string + hash in URLs
  query_params: []      # params to keep when track_query is off, e.g. ['utm_source']
  respect_dnt: null     # false stops honoring the browser Do-Not-Track header
  enabled: null         # false disables tracking entirely (kill-switch)
  exclude: []           # path prefixes never tracked; requires mode: sdk
  scrub_url: null        # raw JS fn to rewrite URLs; requires mode: sdk
  redact_routes: []      # sensitive routes sent as their pattern; requires mode: sdk
  route_templates: false # send every page as its route path; requires mode: sdk
```

## Options

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | string | `''` | The site domain registered in Takt. |
| `endpoint` | string | `https://taktlytics.com` | Takt ingest target. Accepts the origin (`https://taktlytics.com`) or the full collect URL (`https://taktlytics.com/api/event`), normalised for both the snippet and the S2S client. Point it at your first-party proxy to collect from your own domain. |
| `script_origin` | string\|null | `null` | First-party origin to serve the tracker + derive the endpoint from (`{origin}/api/event`) — your Takt domain or a custom domain you proxy through to dodge ad-blockers (`endpoint` wins over it). |
| `api_key` | string\|null | `null` | Ingest API key used for server-side events only. |
| `mode` | string | `inline` | Client snippet mode: `inline`, `cdn`, `asset`, or `sdk`. |
| `outbound` | bool | `false` | Track outbound link clicks (the `outbound` token in `data-auto`). |
| `files` | bool | `false` | Track file download clicks (the `downloads` token in `data-auto`). |
| `file_extensions` | string[] | `[]` | Restrict download tracking to these extensions, e.g. `['pdf', 'zip']`. Empty keeps the tracker's default list. |
| `tagged` | bool | `false` | Track elements marked in HTML with `data-takt-event` (the `tagged` token). |
| `not_found` | bool | `false` | Track 404 pageviews (the `404` token). |
| `exclude_localhost` | bool | `true` | Skip events when running on localhost. |
| `nonce` | string\|null | `null` | CSP nonce for the inline `<script>`. Request-scoped — set a static value only if your policy uses one. |
| `sample_rate` | float\|null | `null` | Sample a fraction of hits, e.g. `0.5` keeps ~50%. Null tracks everything. |
| `track_query` | bool\|null | `null` | Keep the raw query string + hash in tracked URLs (default strips them). |
| `query_params` | string[] | `[]` | Query params to keep when `track_query` is off, e.g. `['utm_source', 'utm_medium']`. |
| `respect_dnt` | bool\|null | `null` | Set to `false` to stop honoring the browser Do-Not-Track header. |
| `enabled` | bool\|null | `null` | Kill-switch: set to `false` to disable tracking entirely. |
| `exclude` | string[] | `[]` | Path prefixes never tracked (segment-bounded), e.g. `['/app', '/account']`. **Requires `mode: sdk`** — core-php throws in other modes rather than silently dropping the paths. |
| `scrub_url` | string\|null | `null` | Raw JS function to rewrite URLs before sending, e.g. `"(u) => u.split('#')[0]"`. **Requires `mode: sdk`** and is dev-controlled only — injected verbatim into the page; never build it from user input. |
| `redact_routes` | string[] | `[]` | Sensitive routes sent as their pattern instead of the real path, e.g. `['/verify/{token}']`. Snippet **requires `mode: sdk`**. See [Route redaction](#route-redaction). |
| `route_templates` | bool | `false` | Send every page as its Symfony route path (`/users/{id}`), in the snippet and in the `Takt` service. Snippet **requires `mode: sdk`**. |

Autocapture is opt-in: `outbound`, `files`, `tagged` and `not_found` each add a token to the single `data-auto` attribute read by the bundled `takt.auto.js`; `file_extensions` narrows which downloads count.

The advanced options (`sample_rate`, `track_query`, `query_params`, `respect_dnt`, `enabled`) map straight to the engine's tracker options: `null` means "unset" so the tracker default applies, and only a non-default value is rendered.

## SDK mode: `exclude` and `scrub_url`

`exclude` and `scrub_url` live only in the full SDK, so they are expressible only in `mode: sdk` (a `<script type="module">` that boots the tracker via `init()`). The minimal (≤ 1 kB) snippet used by the other modes carries neither, so `SnippetRenderer` fails fast — core-php throws — rather than silently dropping them.

```yaml
takt:
  mode: sdk
  exclude: ['/app', '/account']
  scrub_url: "(u) => u.split('#')[0]"
```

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

## Route redaction

Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. Since 0.6.0 (`vskstudio/takt-core-php` 0.6), two opt-in settings replace real paths with route templates, in the `takt()` snippet and in the autowired `Takt` service alike. In the snippet both **require `mode: sdk`**: the minimal snippet of the other modes cannot honor them, so the `SnippetRenderer` throws.

```yaml
takt:
  mode: sdk
  redact_routes: ['/verify/{token}', '/reset/{code}']
```

`redact_routes` lists the sensitive routes. A matching path is sent as the pattern, every other path keeps its real value. Patterns accept the Symfony syntax (`{token}`, `{page?}`) as well as `[param]`, `[[optional]]`, `[...rest]`, `(group)`, `:param`, `:param?`, `*` and `**`. Inline requirements and defaults are stripped from the pattern that is sent (`{id<\d+>?1}` becomes `{id}`).

The browser SDK reads `{token}` as `[token]`, so a browser pageview reports `/verify/[token]` where a server event reports `/verify/{token}`. Write `/verify/[token]` if both must land on the same row.

```yaml
takt:
  mode: sdk
  route_templates: true
```

`route_templates` sends every page as its route path: `/users/42` becomes `/users/{id}`. The bundle then registers a private `Vskstudio\Takt\Symfony\RouteTemplate` service that resolves the `_route` of the main request through the router (`Route::getPath()`). The `takt()` function renders that path into the snippet, and the autowired `Takt` service uses it as the default `route` of every `pageview()` and `event()`. It is not translated to brackets, so browser and server both report `/users/{id}`. A request with no matched route keeps its real path, still subject to `redact_routes`.

It suits fully private apps; on a public site it merges every article into one row.

Resolving a route path loads the router's route collection. Under PHP-FPM, where nothing is kept between requests, this mode therefore adds a small cost to every request that renders the snippet or sends a server-side event.

The WordPress plugin does not expose these options.

See [[Client-Side-Tracking]] and [[Server-Side-Events]] for usage.
