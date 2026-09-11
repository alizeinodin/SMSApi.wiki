# امنیت

## ارسال OTP در برابر Vault

- **ارسال** (`template` / `otp`): کد را خودتان می‌سازید؛ پکیج فقط می‌فرستد.
- **Vault** (`challenge`): پکیج می‌سازد، HMAC ذخیره می‌کند، تلاش و TTL را کنترل می‌کند.

## توصیه‌ها

1. Redact را روشن نگه دارید: `SMSAPI_OTP_REDACT=true` (پیش‌فرض کانفیگ).
2. برای Vault ترجیحاً **sync** بفرستید (`allow_queue=false`).
3. `SMSAPI_OTP_PEPPER` بگذارید یا `APP_KEY` قوی داشته باشید.
4. محدودیت per-recipient را فعال کنید (`smsapi:install resilience`).
5. `$issued->code` را لاگ نکنید مگر در غیرپروداکشن با `reveal_code`.
6. اگر صف Vault روشن است، `jobs` و `failed_jobs` را دادهٔ حساس بدانید.

## Redaction

کلیدهای حساس (`CODE`، `otp`، `token` و …) وقتی redact فعال باشد از `sms_logs.parameters`، `content` و `response` تو در تو حذف/جایگزین می‌شوند.
