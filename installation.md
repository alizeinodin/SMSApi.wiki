# نصب

## نیازمندی‌ها

- PHP **۸.۱+**
- Laravel **۱۰ / ۱۱ / ۱۲**
- افزونه‌ها: `mbstring`، `json`، `pdo` (برای لاگ و OTP Vault)

## نصب پکیج

```bash
composer require alizeinodin/smsapi
php artisan smsapi:install
```

با Auto-discovery، `SmsApiServiceProvider` و Facadeی `Sms` ثبت می‌شوند.

## قابلیت‌های اختیاری

هستهٔ پکیج بدون migration کار می‌کند. هر وقت لازم بود:

```bash
php artisan smsapi:install logging      # جدول sms_logs
php artisan smsapi:install delivery     # وب‌هوک تحویل + sync
php artisan smsapi:install api          # API ارسال HTTP
php artisan smsapi:install messaging    # راهنمای درایورهای پیام‌رسان
php artisan smsapi:install balance      # هشدار کمبود اعتبار
php artisan smsapi:install resilience   # circuit breaker + rate limit
php artisan smsapi:install otp          # OTP Vault
php artisan smsapi:install all
```

انتشار دستی:

```bash
php artisan vendor:publish --tag=smsapi-config
php artisan vendor:publish --tag=smsapi-migrations
php artisan vendor:publish --tag=smsapi-mail
```

## حداقل تنظیمات `.env`

```env
SMSAPI_DRIVER=smsir
SMSAPI_API_KEY=your-api-key
SMSAPI_LINE_NUMBER=30007

# لوکال / CI بدون پنل واقعی:
# SMSAPI_DRIVER=array
```
