# Server-Side Events

The bundle exposes an autowired `Takt` service. Type-hint `Vskstudio\Takt\Takt` in any controller or service and Symfony injects it.

```php
use Symfony\Component\HttpFoundation\Response;
use Vskstudio\Takt\Revenue;
use Vskstudio\Takt\Takt;

final class CheckoutController
{
    public function __construct(private readonly Takt $takt)
    {
    }

    public function complete(): Response
    {
        // Custom event with props and revenue
        $this->takt->event('Signup', ['plan' => 'pro'], new Revenue('29.00', 'EUR'));

        // Pageview
        $this->takt->pageview();

        return new Response('ok');
    }
}
```

## Route templates

With `redact_routes` set, the page URL and same-origin referrer of every call are sent as the matching pattern (`/verify/abc123` becomes `/verify/{token}`). With `route_templates` on, the path of the current Symfony route becomes the default `route` of every call. Any call can pick its own template, which wins over that default:

```php
$this->takt->event('Verified', url: $request->getUri(), route: '/verify/{token}');

$this->takt->withRoute('/invoices/{id}')->pageview($request->getUri());
```

`withRoute()` returns a client whose calls are all sent under that template; it also accepts a closure, resolved at send time. With a template, a same-origin referrer is reduced to the site origin. See [[Configuration#route-redaction]] for the patterns.

## Request attribution

The autowired service is bound to the current request via `RequestStack`. On construction it calls `withVisitor()` with the request's client IP (`Request::getClientIp()`) and `User-Agent` header, so events are automatically attributed to the visitor making the request.

## Trusted proxies caveat

The attributed IP comes from `Request::getClientIp()`. Behind a proxy or load balancer this only returns the real client IP when the request is trusted — Symfony only honours `X-Forwarded-For` once you configure [`framework.trusted_proxies`](https://symfony.com/doc/current/deployment/proxies.html).

Without trusted proxies, `X-Forwarded-For` is spoofable: any client can forge the header. **Never treat the attributed IP as authoritative** unless your trusted-proxy configuration is correct.
