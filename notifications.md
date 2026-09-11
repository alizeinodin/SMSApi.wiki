# نوتیفیکیشن

کانال `sms` به‌صورت خودکار ثبت می‌شود.

```php
use Alizeinodin\SmsApi\Notifications\NotificationMessage;
use Illuminate\Notifications\Notification;

class LoginCodeNotification extends Notification
{
    public function __construct(private string $code) {}

    public function via($notifiable): array
    {
        return ['sms']; // یا Sms::otpChannels()
    }

    public function toSms($notifiable): NotificationMessage
    {
        return NotificationMessage::create()
            ->template('otp-login', ['CODE' => $this->code])
            ->failover(['smsir', 'kavenegar']);
    }
}
```

```php
$user->notify(new LoginCodeNotification('12345'));
```
