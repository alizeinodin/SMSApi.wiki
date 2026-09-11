# قالب‌ها

یک‌بار نام منطقی تعریف کنید؛ برای هر ارائه‌دهنده ID قالب / پترن را نگاشت کنید.

```php
// config/smsapi.php
'templates' => [
    'otp-login' => [
        'smsir' => 100000,
        'kavenegar' => 'verify',
        'array' => 'otp-array',
        'mail' => [
            'subject' => 'کد ورود شما',
        ],
    ],
],
```

## ارسال قالب

```php
// کد را خودتان می‌سازید
Sms::template('otp-login')->to($user)->send(['CODE' => '12345']);

// Alias — باز هم فقط ارسال است، نه Vault
Sms::otp('otp-login')->to($user)->send(['CODE' => '12345']);

// کانال‌ها
Sms::otp('otp-login')->to($user)->mail()->send(['CODE' => '12345']);
Sms::otp('otp-login')->to($user)->both()->send(['CODE' => '12345']);
```

```env
SMSAPI_OTP_CHANNEL=sms   # sms | mail | both
```

!!! warning
    `Sms::otp()` کد را **نمی‌سازد و بررسی نمی‌کند**. برای آن به [OTP Vault](otp-vault) مراجعه کنید.
