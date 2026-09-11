# SMSApi

Laravel package for **multi-provider SMS and messengers** — one API, failover, templates, queues, and an optional OTP vault.

## What it is

| Layer | Responsibility |
|-------|----------------|
| Transport | Send SMS / chat messages through providers |
| Resilience | Failover, rate limits, circuit breaker |
| Templates | Logical names → per-provider IDs |
| OTP vault *(optional)* | Generate → HMAC store → check |
| Observability | Events, `sms_logs`, delivery webhooks |

## What it is not

SMSApi is **not** a full authentication system by itself.

- `Sms::otp()` / `Sms::template()` only **deliver** a code you already built.
- Use `Sms::challenge()` when you want generate + store + verify inside the package.

## Quick start

```bash
composer require alizeinodin/smsapi
php artisan smsapi:install
```

```env
SMSAPI_DRIVER=array   # local: array | log
# SMSAPI_DRIVER=smsir
# SMSAPI_API_KEY=...
```

```php
use Alizeinodin\SmsApi\Facades\Sms;

Sms::send('09121234567', 'Hello');

Sms::template('otp-login')->to('09121234567')->send(['CODE' => '12345']);

// Optional vault
Sms::challenge('login')->template('otp-login')->to($user)->send();
Sms::challenge('login')->check($user, $request->input('code'));
```

## Next

- [Installation](installation)
- [OTP vault](otp-vault)
- [Drivers](drivers)
- [Testing](testing)
