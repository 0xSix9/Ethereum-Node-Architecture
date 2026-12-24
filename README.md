# Ethereum Node Architecture

A technical guide to Ethereum node architecture, execution and consensus clients, validator software, and their interactions.

> هدف این مخزن، مستندسازی فنی معماری نود اتریوم است؛ تمرکز آن بر اجزای نود، مسئولیت کلاینت‌ها، ارتباط میان لایه‌ها و عملیات پایه نود است.

## Scope

- Execution Layer (EL) and Execution Clients
- Consensus Layer (CL) and Consensus Clients
- Validator Client and validator operations
- Engine API, Execution JSON-RPC, and Beacon API
- Node synchronization and node data types
- Architecture and lifecycle diagrams

این مخزن عمداً وارد آموزش DeFi، توسعه قرارداد هوشمند یا ممیزی امنیت قراردادها نمی‌شود؛ آن موضوعات خارج از محدوده این پروژه‌اند.

## Architecture at a glance

```mermaid
flowchart TB
  APP[Wallets / dApps] --> RPC[Execution JSON-RPC]
  subgraph NODE[Ethereum Node]
    EL[Execution Client]
    CL[Consensus Client]
    VC[Optional Validator Client]
    EL <-->|Engine API| CL
    VC <-->|Beacon API / validator duties| CL
  end
  RPC --> EL
```

Execution و Consensus دو لایه اصلی معماری پس از The Merge هستند. Validator Client مؤلفه‌ای مکمل است و برای نودهای غیر-Validator الزامی نیست.

## Repository structure

| Directory | Topics |
|---|---|
| `01-node-overview` | تعریف نود، معماری کلی و انواع نود |
| `02-execution-layer` | EL، کلاینت‌ها، چرخه تراکنش، EVM و state |
| `03-consensus-layer` | CL، Beacon Chain، PoS، proposal، attestation و finality |
| `04-validator-client` | نقش و چرخه عمر Validator و عملیات |
| `05-client-communication` | Engine API، JSON-RPC و Beacon API |
| `06-node-operation` | sync، Full Node، Archive Node و Light Client |
| `diagrams` | دیاگرام‌های معماری و جریان داده |
| `references` | منابع رسمی و کدبیس کلاینت‌ها |

## Suggested learning path

1. [What is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md)
2. [Node Architecture](01-node-overview/node-architecture.md)
3. [Execution Layer](02-execution-layer/execution-layer-overview.md)
4. [Consensus Layer](03-consensus-layer/consensus-layer-overview.md)
5. [Validator Client](04-validator-client/validator-overview.md)
6. [Engine API](05-client-communication/engine-api.md)
7. [Node Synchronization](06-node-operation/node-synchronization.md)

## Important terminology

- **Execution Layer:** اجرای تراکنش‌ها و محاسبه Execution State.
- **Consensus Layer:** دنبال‌کردن Beacon Chain و اجرای قواعد اجماع.
- **Validator Client:** مدیریت وظایف و کلیدهای Validator.
- **Engine API:** رابط داخلی EL و CL.
- **Execution JSON-RPC:** API مربوط به Execution Client.
- **Beacon API:** API مربوط به Consensus Client.

## Accuracy and versioning

محتوا برای آموزش معماری در سطح مفهومی نوشته شده است. رفتار دقیق APIها، فرایند sync، جزئیات ساخت بلاک و قابلیت‌های هر کلاینت ممکن است با نسخه نرم‌افزار و fork فعال شبکه تغییر کند. برای جزئیات اجرایی، specification رسمی و مستندات نسخه مورد استفاده را بررسی کنید.

## Official references

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Execution Specs](https://github.com/ethereum/execution-specs)
- [Consensus Specs](https://github.com/ethereum/consensus-specs)
- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Beacon APIs](https://github.com/ethereum/beacon-APIs)

## Contributing

برای اصلاحات، پیشنهاد موضوع یا گزارش خطا از GitHub Issues استفاده کنید. لطفاً برای ادعاهای فنی، لینک specification یا مستندات رسمی مرتبط را اضافه کنید.
