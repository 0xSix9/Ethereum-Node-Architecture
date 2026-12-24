# Beacon Chain

Beacon Chain زنجیره اجماع Proof of Stake اتریوم است. این زنجیره اطلاعات لازم برای هماهنگی Validatorها، slotها، epochها، رأی‌ها و وضعیت اجماع را مدیریت می‌کند.

## Slot و Epoch

- هر **slot** یک بازه زمانی پروتکلی برای فرصت پیشنهاد بلاک است.
- هر **epoch** از مجموعه‌ای از slotها تشکیل می‌شود.
- Validatorها بر اساس قواعد پروتکل برای وظایف مشخص در slotها و epochها انتخاب می‌شوند.

## نقش Beacon Block

Beacon Block داده‌های اجماع را حمل می‌کند و می‌تواند به Execution Payload مربوط به همان بلاک ارجاع دهد. بنابراین در معماری پس از The Merge، بلاک اجماع و payload اجرایی مفاهیم مرتبط اما متمایزند.

## منابع
- [Consensus specifications](https://github.com/ethereum/consensus-specs)
