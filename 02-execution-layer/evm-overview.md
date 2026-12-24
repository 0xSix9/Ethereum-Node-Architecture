# EVM Overview

Ethereum Virtual Machine یا EVM محیط اجرای deterministic قراردادهای هوشمند اتریوم است.

## مفاهیم اصلی

- **Bytecode:** دستورالعمل‌هایی که پس از compile شدن قرارداد تولید می‌شوند.
- **Opcode:** دستورهای سطح پایین EVM مانند ADD، SLOAD و CALL.
- **Stack:** ساختار اصلی نگهداری مقادیر موقت در اجرای opcodeها.
- **Memory:** فضای موقت اجرای یک message call.
- **Storage:** داده پایدار قرارداد که در state ذخیره می‌شود.
- **Gas:** واحد اندازه‌گیری هزینه محاسبات و منابع.

## رابطه EVM با Execution Client

EVM بخشی از منطق اجرای Execution Client است، نه یک کلاینت مستقل شبکه. Execution Client تراکنش را اعتبارسنجی و محیط اجرای مناسب را فراهم می‌کند؛ EVM دستورهای قرارداد را اجرا می‌کند و نتیجه در state اعمال می‌شود.

## منابع
- [Ethereum Virtual Machine](https://ethereum.org/en/developers/docs/evm/)
- [Execution specifications](https://github.com/ethereum/execution-specs)
