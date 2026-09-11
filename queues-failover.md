# صف و Failover

## صف

```php
Sms::queue('otp')->sendTemplate('0912...', 'otp-login', ['CODE' => '1']);
Sms::onQueue('sms-otp')->send(...);
Sms::later(now()->addMinutes(5))->send(...);

Sms::template('otp-login')->to($user)->queue('otp')->send(['CODE' => '1']);
Sms::template('otp-login')->to($user)->sync()->send(['CODE' => '1']);
```

```env
SMSAPI_QUEUE_OTP=sms-otp
SMSAPI_QUEUE_OTP_TRIES=5
```

```bash
php artisan queue:work --queue=sms-otp,sms,default
```

## Failover

```env
SMSAPI_DRIVER=failover
SMSAPI_FAILOVER_DRIVERS=smsir,kavenegar
```

```php
Sms::failover(['smsir', 'kavenegar'])->send(...);
```

اگر همه fail شوند، `FailoverException` با لیست `attempts` پرتاب می‌شود.

## Resilience

```bash
php artisan smsapi:install resilience
```

- Circuit breaker به ازای هر درایور
- Rate limit: سراسری / درایور / کانال / **گیرنده**
