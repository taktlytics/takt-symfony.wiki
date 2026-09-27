# takt-symfony

Symfony bundle for [Takt](https://github.com/vskstudio) analytics. It wires the Takt tracking snippet into your templates through a `{{ takt() }}` Twig function and exposes an autowired `Takt` service for server-side events.

Built on top of the core library [`vskstudio/takt-core-php`](https://github.com/taktlytics/takt-core-php).

## Install

```bash
composer require vskstudio/takt-symfony
```

## Bundle registration

With [Symfony Flex](https://symfony.com/doc/current/setup/flex.html) the bundle is enabled automatically. Otherwise add it to `config/bundles.php`:

```php
return [
    // ...
    Vskstudio\Takt\Symfony\TaktBundle::class => ['all' => true],
];
```

## Pages

- [[Installation]] — requirements and bundle registration.
- [[Configuration]] — the `takt` config tree in `config/packages/takt.yaml`.
- [[Client-Side-Tracking]] — the `{{ takt() }}` Twig function.
- [[Server-Side-Events]] — the autowired `Takt` service.

## License

MIT.
