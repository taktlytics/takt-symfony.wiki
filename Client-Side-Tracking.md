# Client-Side Tracking

The bundle registers a `takt()` Twig function that renders the tracking snippet. Call it inside the `<head>` of your base template (e.g. `templates/base.html.twig`):

```twig
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    {# ... #}
    {{ takt() }}
</head>
<body>
    {% block body %}{% endblock %}
</body>
</html>
```

The output is marked HTML-safe, so it is not escaped.

## Modes

What `{{ takt() }}` renders depends on the `mode` set in [[Configuration]]:

- `inline` — the tracking script is embedded directly in the page.
- `cdn` — a `<script>` tag pointing at the Takt CDN is rendered.
- `asset` — a `<script>` tag pointing at a self-hosted asset is rendered.
- `sdk`: a `<script type="module">` boots the full SDK via `init()`; required for the `exclude`, `scrub_url`, `redact_routes` and `route_templates` options.

The `outbound`, `files`, `file_extensions`, `tagged`, `not_found`, `exclude_localhost` and `nonce` options also shape the rendered snippet. `outbound`, `files`, `tagged` and `not_found` are opt-in autocapture toggles — each adds a token to the single `data-auto` attribute read by the bundled `takt.auto.js`; `file_extensions` narrows which downloads count. See [[Configuration]] for the full list.

## Route templates in the snippet

With `route_templates: true`, `{{ takt() }}` resolves the path of the current route on each render and passes it to the SDK as a constant `routeTemplate` resolver, so the pageview is sent as `/users/{id}` instead of `/users/42`. With `redact_routes`, brace patterns are handed to the browser SDK in bracket form (`{token}` becomes `[token]`). See [[Configuration#route-redaction]].
