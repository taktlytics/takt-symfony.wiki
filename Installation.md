# Installation

## Requirements

- PHP 8.1+
- Symfony 6.4 or 7.x (`symfony/framework-bundle ^6.4 || ^7.0`)

The core library `vskstudio/takt-core-php` is pulled in automatically as a dependency.

## Install

```bash
composer require vskstudio/takt-symfony
```

## Register the bundle

If you use [Symfony Flex](https://symfony.com/doc/current/setup/flex.html), the bundle is enabled automatically — nothing else to do.

Otherwise add it manually to `config/bundles.php`:

```php
return [
    // ...
    Vskstudio\Takt\Symfony\TaktBundle::class => ['all' => true],
];
```

Next: [[Configuration]].
