# Transaction Lifecycle

این سند مسیر ساده‌شده یک تراکنش در Execution Layer را شرح می‌دهد.

## مراحل

1. کیف‌پول تراکنش را می‌سازد و با کلید حساب امضا می‌کند.
2. تراکنش به Execution Client از طریق JSON-RPC ارسال می‌شود.
3. کلاینت امضا، nonce، محدودیت‌های gas و شرایط پایه را بررسی می‌کند.
4. تراکنش معتبر می‌تواند وارد txpool شود و از طریق شبکه P2P منتشر شود.
5. هنگام ساخت Execution Payload، تراکنش انتخاب و اجرا می‌شود.
6. اجرای تراکنش می‌تواند state، balance، storage، logs و receipt را تغییر دهد.
7. بلاک حاوی payload در جریان اجماع قرار می‌گیرد و وضعیت canonical آن با Consensus Layer هماهنگ می‌شود.

```mermaid
sequenceDiagram
  participant W as Wallet
  participant E as Execution Client
  participant P as Txpool / P2P
  participant C as Consensus Client
  W->>E: eth_sendRawTransaction
  E->>E: Validate transaction
  E->>P: Add and gossip
  C->>E: Engine API payload request
  E->>E: Build / execute payload
  E-->>C: Execution payload
  C->>C: Consensus processing
```

## نکته

این جریان عمداً ساده شده است؛ مسیر دقیق ساخت payload به نسخه پروتکل، تنظیمات کلاینت و سازوکارهای builder بستگی دارد.
