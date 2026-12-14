# Christmas shop: DevOps overview

Four small HTTP services for ordering Christmas gifts. Each service has its own git repository and README, with everything needed to write its Dockerfile. There are no Dockerfiles yet.

| Repository | Language | Port | What it does | Build output / runtime files |
|---|---|---|---|---|
| [order-service](https://github.com/kirill-of-astra/order-service) | Node.js 20+ | 8080 | Accepts orders; calls the other three | `package.json`, `src/` |
| [gift-catalog](https://github.com/kirill-of-astra/gift-catalog) | Java 17+ | 8081 | Gifts and prices | `build/gift-catalog.jar` |
| [wrap-pricing](https://github.com/kirill-of-astra/wrap-pricing) | Python 3.9+ | 8082 | Wrapping cost and discount | `app.py` |
| [sleigh-delivery](https://github.com/kirill-of-astra/sleigh-delivery) | Go 1.22+ | 8083 | Delivery cost and date | `sleigh-delivery` binary |

```
client --> order-service:8080 --+--> gift-catalog:8081
                                +--> wrap-pricing:8082
                                +--> sleigh-delivery:8083
```

## Common to all services

- No database, volumes, secrets or third-party packages.
- Only `order-service` has to be reachable from outside.
- `PORT` changes the listening port. `GET /health` is the health check.
- Slim base images often have no `curl`, so check that your health check command exists in the image.
- No root needed. Use the exec form of `CMD`/`ENTRYPOINT` so the process receives `SIGTERM`.

## Connecting them

Put all four on one network and give `order-service` these variables (host names are your container or service names):

```
CATALOG_URL=http://gift-catalog:8081
PRICING_URL=http://wrap-pricing:8082
DELIVERY_URL=http://sleigh-delivery:8083
```

The only other setting is `DISCOUNT_PERCENT` (0-100, optional) on `wrap-pricing`.

## Check that everything works

With port 8080 published:

```sh
curl -d '{"giftId":"teddy","quantity":2,"wrapping":"deluxe","country":"FI"}' http://localhost:8080/orders
```

Expect an order with `"totalCents":6100` (with no discount set). This one request uses all four services.
