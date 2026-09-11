# پیکربندی

فایل منتشرشده: `config/smsapi.php` (کلید کانفیگ: `smsapi`).

## کلیدهای مهم

| کلید | کاربرد |
|------|--------|
| `default` | درایور / connection پیش‌فرض |
| `drivers.*` | اطلاعات احراز هویت ارائه‌دهنده‌ها |
| `connections.*` | حساب‌های نام‌دار (مثلاً `smsir-otp`) |
| `templates.*` | قالب منطقی → ID هر پنل |
| `messages.*` | سیاست ارسال (`otp`، `marketing`، …) |
| `queue.*` | نام صف‌ها و retry |
| `otp.channel` | کانال پیش‌فرض قالب (`sms` / `mail` / `both`) |
| `otp.vault.*` | OTP Vault اختیاری |
| `otp.redact.*` | پنهان‌کردن `CODE` در لاگ |
| `resilience.*` | Circuit breaker و rate limit |
| `logging.*` | ذخیره در `sms_logs` |
| `phone.*` | نرمال‌سازی شماره ایران |

## چند حساب روی یک پنل (Named connections)

```php
'connections' => [
    'smsir-otp' => [
        'driver' => 'smsir',
        'api_key' => env('SMSAPI_OTP_API_KEY'),
        'line_number' => env('SMSAPI_OTP_LINE'),
    ],
],
```

```php
Sms::connection('smsir-otp')->sendTemplate(...);
Sms::driver('smsir-otp')->send(...); // معادل
```

## فلگ‌های محیطی بولین

مقادیر بولین با `FILTER_VALIDATE_BOOLEAN` خوانده می‌شوند (`false` / `0` / `off` درست کار می‌کنند):

```env
SMSAPI_OTP_VAULT_ENABLED=true
SMSAPI_OTP_REDACT=true
SMSAPI_LOGGING_ENABLED=false
SMSAPI_RATE_LIMIT_ENABLED=true
```
