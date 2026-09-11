# ارسال پیام

## Facade

```php
use Alizeinodin\SmsApi\Facades\Sms;

Sms::send('09121234567', 'سلام');
Sms::bulk('سلام', ['0912...', '0935...']);
Sms::sendMapped(['سلام علی', 'سلام سارا'], ['0912...', '0935...']);
Sms::sendTemplate('0912...', 100, ['CODE' => '1234']);
```

## درایور و Failover

```php
Sms::driver('smsir')->send(...);
Sms::failover(['smsir', 'kavenegar'])->send(...);
Sms::failover()->send(...); // لیست پیش‌فرض کانفیگ
```

## سیاست نوع پیام (Policy)

```php
Sms::policy('otp')->failover(['smsir', 'kavenegar'])->sendTemplate(...);
Sms::policy('marketing')->driver('smsir')->send(...);
```

Policy می‌تواند صف پیش‌فرض، کانال rate-limit و ساعت مجاز ارسال را تعیین کند.

## نرمال‌سازی شماره ایران

قبل از ارسال، شماره‌ها یکدست می‌شوند (`09…` / `+98…` / `98…`).

```env
SMSAPI_PHONE_FORMAT=local   # local | e164 | digits
SMSAPI_PHONE_STRICT=false
```

## پیام‌رسان‌ها

```php
Sms::driver('telegram')->send($chatId, 'سلام', ['chat_id' => $chatId]);
```

وقتی به سطح کامل SMS نیاز دارید از `Sms::smsDriver()` استفاده کنید (کانال‌های messenger را رد می‌کند).
