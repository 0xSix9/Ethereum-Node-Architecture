# Beacon API

Beacon API رابط HTTP برای تعامل با Consensus Client است.

## کاربردها
- دریافت وضعیت Beacon Chain و اطلاعات بلاک‌ها و epochها.
- بررسی وضعیت Validatorها.
- ارسال برخی پیام‌های اجماع مطابق endpointهای تعریف‌شده.

## تفاوت با Execution JSON-RPC
Execution JSON-RPC برای داده‌ها و عملیات Execution است؛ Beacon API برای داده‌ها و عملیات Consensus. هر دو API هستند و نباید با لایه‌های معماری اشتباه گرفته شوند.

مرجع: [Ethereum Beacon APIs](https://github.com/ethereum/beacon-APIs)