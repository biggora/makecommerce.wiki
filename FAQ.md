# FAQ

## Which Node.js versions are supported?

Node.js 20 or newer.

## Which environment is used by default?

The client uses the `test` environment by default. Set `environment: 'live'` for production or provide a custom `baseUrl`.

## How should notification callbacks be handled?

Read the transaction identifier from the notification, retrieve the transaction server-side, and confirm its status before fulfilling an order.
