# Execution–Consensus Communication

EL و CL مسئولیت‌های جدا دارند اما برای ساخت و اعتبارسنجی بلاک باید داده مبادله کنند. Engine API این هماهنگی را فراهم می‌کند.

- CL وضعیت fork choice و درخواست ساخت payload را مدیریت می‌کند.
- EL payload را می‌سازد یا از نظر قواعد Execution اعتبارسنجی می‌کند.
- نتیجه بررسی payload به CL بازگردانده می‌شود.

```mermaid
sequenceDiagram
  participant CL as Consensus Client
  participant EL as Execution Client
  CL->>EL: engine_newPayload(...)
  EL-->>CL: VALID / INVALID / SYNCING
  CL->>EL: engine_forkchoiceUpdated(...)
  EL-->>CL: payload status / payloadId
  CL->>EL: engine_getPayload(...)
  EL-->>CL: Execution Payload
```

این نمودار آموزشی است؛ پارامترها و ترتیب فراخوانی‌ها به نسخه Engine API و شرایط شبکه وابسته‌اند.

مرجع: [Execution APIs](https://github.com/ethereum/execution-apis)