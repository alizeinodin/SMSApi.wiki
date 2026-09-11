# درایورها

## پیامک (ارائه‌دهندگان ایرانی)

از جمله: `smsir`، `kavenegar`، `ghasedak`، `melipayamak`، `farazsms`، `magfa`، `ippanel`، `niksms`، `mediana`، `avanak` (صوتی)، خانوادهٔ پیامک‌پنل / پیامک‌نوین و …

## پیام‌رسان‌ها

`telegram`، `whatsapp`، `bale`، `eitaa`، `rubika`، `gap`، `igap`، `messenger`، `viber`، `line`، `discord`، `slack`

## ابزار توسعه

| درایور | کاربرد |
|--------|--------|
| `array` | حافظه (تست / لوکال) |
| `log` | نوشتن در لاگ لاراول (`LogTransport`) |

## درایور سفارشی

```php
use Alizeinodin\SmsApi\Facades\Sms;

Sms::registerDriver('my-gateway', MyGatewayDriver::class);

// یا
Sms::extend('my-gateway', fn ($app) => new MyGatewayDriver(config('smsapi.drivers.my-gateway')));
```

برای messengerها `MessageDriver` و برای SMS کامل `SmsDriver` را پیاده کنید.
