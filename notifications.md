# Notifications

The `sms` channel is registered automatically.

```php
use Alizeinodin\SmsApi\Notifications\NotificationMessage;
use Illuminate\Notifications\Notification;

class LoginCodeNotification extends Notification
{
    public function __construct(private string $code) {}

    public function via($notifiable): array
    {
        return ['sms']; // or Sms::otpChannels()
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
