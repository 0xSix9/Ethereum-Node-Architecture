# Finality

Finality در اتریوم به وضعیتی اشاره دارد که یک checkpoint با قواعد اجماع Proof of Stake نهایی شده است.

## تفاوت با تأیید اولیه

- **Inclusion:** تراکنش در یک بلاک قرار گرفته است.
- **Canonical head:** بلاک در حال حاضر بخشی از زنجیره منتخب fork choice است.
- **Finalized:** checkpoint مربوطه طبق قواعد اجماع نهایی شده است.

قرار گرفتن تراکنش در بلاک به‌تنهایی معادل finality نیست.

## Casper FFG

سازوکار finality اتریوم بر رأی‌های Validatorها به checkpointها متکی است. برای درک دقیق، باید مفاهیم source checkpoint، target checkpoint، supermajority link و epoch را مطالعه کرد.

## منبع
- [Consensus specifications](https://github.com/ethereum/consensus-specs)
