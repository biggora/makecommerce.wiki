# API Reference

> Reviewed 2026-12-24 against @biggora/makecommerce 1.0.9.

`createMakeCommerceClient(options)` returns a client with `shop`, `transactions`, and `refunds` resources.

Required options are `shopId` and `secretKey`. Optional options are `environment` (`test` by default), `baseUrl`, `timeoutMs` (default `30000`), and `fetch` (defaults to `globalThis.fetch`; a custom implementation may be supplied). The client also exposes the typed low-level `request()` method.

See the README [API Reference](https://github.com/biggora/makecommerce#api-reference) and resource examples for the current public surface.
