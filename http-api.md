# HTTP API & webhooks

## HTTP send API

```bash
php artisan smsapi:install api
```

```env
SMSAPI_API_ENABLED=true
SMSAPI_API_TOKEN=secret
SMSAPI_API_PREFIX=smsapi
```

```http
POST /smsapi/messages
X-SMSAPI-Token: secret
Content-Type: application/json

{
  "to": "09121234567",
  "message": "Hello"
}
```

Middleware returns **404** when the API is disabled.

## Delivery webhooks

```bash
php artisan smsapi:install delivery
```

```env
SMSAPI_WEBHOOK_ENABLED=true
SMSAPI_WEBHOOK_TOKEN=secret
```

```http
POST /smsapi/webhooks/delivery
```

Optional sync:

```bash
php artisan smsapi:sync-delivery
```
