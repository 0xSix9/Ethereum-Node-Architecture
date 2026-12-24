# Consensus Layer Overview

Consensus Layer یا CL مسئول هماهنگی نودها بر سر زنجیره canonical اتریوم و اجرای قواعد Proof of Stake است.

## مسئولیت‌ها

- دنبال‌کردن Beacon Chain.
- مدیریت fork choice.
- پردازش block proposal و attestations.
- محاسبه checkpointها و finality.
- هماهنگی با Execution Layer برای اطمینان از معتبر بودن بخش اجرایی بلاک.

## تعامل با EL

Consensus Client از Engine API برای درخواست ساخت یا اعتبارسنجی Execution Payload استفاده می‌کند. CL درباره اجماع تصمیم می‌گیرد؛ EL صحت اجرای تراکنش‌ها را طبق قواعد Execution بررسی می‌کند.

## منابع
- [Consensus specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof-of-Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
