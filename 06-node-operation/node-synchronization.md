# Node Synchronization

Sync فرایندی است که طی آن نود داده‌های لازم را دریافت می‌کند تا به وضعیت معتبر و جاری برسد.

## همگام‌سازی دو لایه
- Execution Client داده‌های بلاک و state اجرایی را همگام می‌کند.
- Consensus Client داده‌های Beacon Chain و وضعیت اجماع را همگام می‌کند.

روش‌های sync میان کلاینت‌ها متفاوت‌اند؛ برای مثال نام‌ها و رفتار حالت‌هایی مانند snap sync یا checkpoint sync را باید در مستندات همان کلاینت بررسی کرد.

## عوامل مؤثر
- CPU، RAM و نوع دیسک
- کیفیت و پایداری اتصال شبکه
- حجم داده و تاریخچه موردنیاز
- نسخه کلاینت و تنظیمات pruning

منبع: [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)