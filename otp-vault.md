# OTP Vault

ماژول اختیاری: **ساخت کد → ذخیره HMAC-SHA256 → ارسال → بررسی**.

## فعال‌سازی

```bash
php artisan smsapi:install otp
```

```env
SMSAPI_OTP_VAULT_ENABLED=true
SMSAPI_OTP_LENGTH=5
SMSAPI_OTP_TTL=300
SMSAPI_OTP_MAX_ATTEMPTS=5
# SMSAPI_OTP_VAULT_STORE=database  # یا cache
# SMSAPI_OTP_PEPPER=               # پیش‌فرض: APP_KEY
```

## صدور و بررسی

```php
use Alizeinodin\SmsApi\Facades\Sms;

// purpose = فضای نام vault (مثلاً login)
// template = نام قالب پیامک/ایمیل
Sms::challenge('login')
    ->template('otp-login')
    ->to($user)
    ->send();

Sms::challenge('login')->check($user, $request->input('code'));

$result = Sms::challenge('login')->check($user, $code, throw: false);
if ($result->ok()) {
    // …
}
```

## مدل امنیتی

| قانون | رفتار |
|-------|--------|
| ذخیره | فقط HMAC — بدون plaintext در دیتابیس |
| اتصال | هش شامل recipient + purpose + code |
| مصرف | اتمیک — موفقیت همزمان دوم رد می‌شود |
| تلاش | روی mismatch زیاد می‌شود؛ بعد از سقف قفل |
| TTL | چالش منقضی رد می‌شود |
| صدور مجدد | چالش فعال قبلی باطل می‌شود |
| Throttle | به ازای گیرنده (+ purpose) هنگام صدور |
| پیش‌فرض sync | تا `CODE` روی صف نرود |

### ارسال صف‌شده (اختیاری)

```env
SMSAPI_OTP_VAULT_ALLOW_QUEUE=true
```

```php
Sms::challenge('login')->template('otp-login')->to($user)->queue('otp')->send();
```

اگر job برای همیشه fail شود، چالش از طریق `SendMessageJob::failed()` باطل می‌شود.

!!! danger
    در حالت صف، `CODE` داخل payload جاب می‌ماند. برای OTP تولیدی، ترجیحاً sync بماند.

## نام‌گذاری

| API | معنی |
|-----|------|
| `Sms::otp('tpl')` | فقط ارسال قالب (خودتان `CODE` می‌دهید) |
| `Sms::challenge('purpose')` | چرخه Vault |
| `Sms::otpVault()` | سرویس سطح پایین Vault |
