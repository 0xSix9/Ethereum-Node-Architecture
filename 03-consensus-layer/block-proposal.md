# Block Proposal

در Proof of Stake، برای هر slot طبق قواعد پروتکل یک Validator به‌عنوان proposer انتخاب می‌شود.

## جریان مفهومی

1. Consensus Client وضعیت اجماع و وظیفه proposer را دنبال می‌کند.
2. Validator Client وظیفه مربوطه را دریافت و پیام لازم را امضا می‌کند.
3. proposer داده‌های اجماع و Execution Payload مناسب را در بلاک قرار می‌دهد.
4. بلاک از طریق شبکه اجماع منتشر می‌شود.
5. سایر نودها آن را از نظر قواعد اجماع و Execution بررسی می‌کنند.

```mermaid
flowchart TD
  S[Slot begins] --> C[Consensus Client identifies proposer]
  C --> V[Validator Client signs proposal]
  V --> E[Execution payload prepared via EL]
  E --> B[Beacon block assembled]
  B --> N[Broadcast and validation]
```

## محدودیت مدل

این نمودار مسیر پایه را نشان می‌دهد. جزئیات انتخاب payload، builderها و proposer-builder separation در پیاده‌سازی و نسخه‌های پروتکل می‌تواند پیچیده‌تر باشد.
