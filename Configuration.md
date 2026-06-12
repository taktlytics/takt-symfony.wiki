# Configuration

Create `config/packages/takt.yaml`:

```yaml
takt:
  domain: 'example.com'
  endpoint: 'https://takt.example.com'
  api_key: '%env(TAKT_API_KEY)%'
  mode: 'inline'   # inline | cdn | asset
  outbound: false
  files: false
  exclude_localhost: true
```

## Options

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | string | `''` | The site domain registered in Takt. |
| `endpoint` | string | `https://takt.example.com` | Base URL of your Takt ingest endpoint. |
| `api_key` | string\|null | `null` | Ingest API key used for server-side events. |
| `mode` | string | `inline` | Client snippet mode: `inline`, `cdn`, or `asset`. |
| `outbound` | bool | `false` | Track outbound link clicks. |
| `files` | bool | `false` | Track file download clicks. |
| `exclude_localhost` | bool | `true` | Skip events when running on localhost. |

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
