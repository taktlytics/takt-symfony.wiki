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

The `outbound`, `files`, and `exclude_localhost` options also shape the rendered snippet.
