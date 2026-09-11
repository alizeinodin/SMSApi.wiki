# تست

```php
use Alizeinodin\SmsApi\Facades\Sms;

Sms::fake();

Sms::send('09121234567', 'سلام');
Sms::template('otp-login')->to('09121234567')->send(['CODE' => '1']);

Sms::assertSent();
Sms::assertSentTo('09121234567');
Sms::assertTemplateSent('09121234567', 'otp-array'); // ID حل‌شده برای درایور array
Sms::assertNothingSent(); // قبل از ارسال
```

## OTP Vault در تست

```php
config([
    'smsapi.otp.vault.enabled' => true,
    'smsapi.otp.vault.reveal_code' => true,
    'smsapi.otp.vault.throttle.enabled' => false,
]);

Sms::fake();

$issued = Sms::challenge('login')
    ->template('otp-login')
    ->to('09121234567')
    ->usingCode('12345') // اختیاری؛ کد ثابت برای تست
    ->send();

Sms::challenge('login')->check('09121234567', '12345');
```

برای کانال ایمیل از `Mail::fake()` استفاده کنید — `Sms::fake()` فقط مسیر SMS را می‌گیرد.
