# Execution Layer Overview

Execution Layer یا EL مسئول اجرای تراکنش‌ها و محاسبه تغییرات وضعیت حساب‌ها و قراردادهای هوشمند است.

## مسئولیت‌ها

- دریافت و انتشار تراکنش‌ها از طریق شبکه همتابه‌همتا.
- بررسی اعتبار تراکنش در سطح Execution.
- اجرای bytecode قراردادها در EVM.
- محاسبه gas و تغییرات state.
- ساخت و اعتبارسنجی Execution Payload.
- ارائه Execution JSON-RPC به برنامه‌ها.

## ورودی و خروجی مفهومی

ورودی اصلی اجرای یک بلاک، parent state و فهرست تراکنش‌هاست. اجرای ترتیبی تراکنش‌ها state جدید و receiptها را تولید می‌کند. نتیجه با قواعد پروتکل و commitmentهای بلاک بررسی می‌شود.

```mermaid
flowchart LR
  T[Transactions] --> V[Transaction Validation]
  P[Parent State] --> E[EVM Execution]
  V --> E
  E --> S[New Execution State]
  E --> R[Receipts / Logs]
  S --> H[State Root]
```

## EL به‌تنهایی چه کاری انجام نمی‌دهد؟

در شبکه پس از The Merge، Execution Client به‌تنهایی تصمیم نهایی درباره زنجیره canonical را بر اساس اجماع Proof of Stake نمی‌گیرد. این مسئولیت در Consensus Layer قرار دارد و دو کلاینت با Engine API هماهنگ می‌شوند.
