# Ethereum Node Architecture

## نمای کلی

پس از The Merge، یک نود کامل اتریوم معمولاً از دو کلاینت اصلی تشکیل می‌شود:

1. **Execution Client (EL):** اجرای تراکنش‌ها و نگهداری Execution State.
2. **Consensus Client (CL):** دنبال‌کردن Beacon Chain و اجرای قواعد اجماع Proof of Stake.

این دو کلاینت از طریق **Engine API** با یکدیگر ارتباط برقرار می‌کنند. در صورت اجرای Validator، یک **Validator Client** نیز به Consensus Client متصل می‌شود.

```mermaid
flowchart TB
  APP[Wallets / dApps / Operators]
  RPC[Execution JSON-RPC]
  subgraph NODE[Ethereum Node]
    subgraph EL[Execution Layer]
      EC[Execution Client]
      EVM[EVM + Execution State]
      EC --- EVM
    end
    subgraph CL[Consensus Layer]
      CC[Consensus Client]
      BC[Beacon Chain + Fork Choice]
      CC --- BC
    end
    VC[Validator Client]
    EC <-->|Engine API| CC
    VC <-->|Validator duties / Beacon API| CC
  end
  APP --> RPC --> EC
```

## نقش هر مؤلفه

| مؤلفه | مسئولیت |
|---|---|
| Execution Client | دریافت تراکنش‌ها، اجرای EVM، ساخت و اعتبارسنجی payload اجرایی |
| Consensus Client | همگام‌سازی Beacon Chain، fork choice، attestations و finality |
| Validator Client | مدیریت کلیدهای Validator و ارسال پیام‌های امضاشده برای وظایف اجماع |

Validator Client یک لایه پروتکلی هم‌سطح EL و CL نیست؛ نرم‌افزاری مکمل برای اپراتور Validator است.

## رابط‌ها را با لایه‌ها اشتباه نگیریم

- **Engine API:** ارتباط داخلی EL و CL.
- **Execution JSON-RPC:** رابط برنامه‌ها با Execution Client.
- **Beacon API:** رابط Consensus Client و ابزارهایی مانند Validator Client.

## نکته

این نمودار مفهومی است. جزئیات deployment، ارتباطات P2P، builderها و اجزای اختیاری در آن نمایش داده نشده‌اند.
