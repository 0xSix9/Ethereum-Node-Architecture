# Validator Client Overview

Validator Client نرم‌افزاری است که وظایف Validator را مدیریت می‌کند و معمولاً به Consensus Client متصل است.

## مسئولیت‌ها

- دسترسی به کلیدهای Validator از طریق روش پیکربندی‌شده.
- دریافت وظایف proposal و attestation.
- امضای پیام‌های اجماع.
- ارسال پیام‌های امضاشده به Consensus Client برای انتشار.

## ارتباط با دیگر مؤلفه‌ها

Validator Client برای اجرای وظایف به Consensus Client نیاز دارد. Consensus Client نیز برای بررسی و آماده‌سازی payload اجرایی با Execution Client ارتباط برقرار می‌کند.

## نکته امنیتی عملیاتی

کلیدهای Validator حساس‌اند. روش نگهداری کلید، دسترسی فایل‌ها، remote signer، backup و جداسازی محیط‌ها باید بر اساس مستندات رسمی کلاینت انتخاب شوند.
