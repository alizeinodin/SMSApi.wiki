# SMSApi

پکیج لاراول برای **ارسال پیامک و پیام‌رسان با چند ارائه‌دهنده** — یک API، Failover، قالب، صف، و ماژول اختیاری OTP Vault.

## این پکیج چیست؟

| لایه | مسئولیت |
|------|----------|
| ارسال | پیامک / پیام‌رسان از طریق پنل‌ها |
| پایداری | Failover، محدودیت نرخ، Circuit Breaker |
| قالب | نام منطقی → ID هر ارائه‌دهنده |
| OTP Vault *(اختیاری)* | ساخت کد → ذخیره HMAC → بررسی |
| مشاهده‌پذیری | Event، جدول `sms_logs`، وب‌هوک تحویل |

## این پکیج چه چیزی نیست؟

SMSApi به‌تنهایی یک سیستم احراز هویت کامل نیست.

- `Sms::otp()` / `Sms::template()` فقط **ارسال** می‌کنند (کد را خودتان می‌سازید).
- برای ساخت + ذخیره + چک کد از `Sms::challenge()` استفاده کنید.

## شروع سریع

```bash
composer require alizeinodin/smsapi
php artisan smsapi:install
```

```env
SMSAPI_DRIVER=array   # لوکال: array | log
# SMSAPI_DRIVER=smsir
# SMSAPI_API_KEY=...
```

```php
use Alizeinodin\SmsApi\Facades\Sms;

Sms::send('09121234567', 'سلام');

Sms::template('otp-login')->to('09121234567')->send(['CODE' => '12345']);

// Vault اختیاری
Sms::challenge('login')->template('otp-login')->to($user)->send();
Sms::challenge('login')->check($user, $request->input('code'));
```

## ادامه مطالعه

- [نصب](installation)
- [OTP Vault](otp-vault)
- [درایورها](drivers)
- [تست](testing)
