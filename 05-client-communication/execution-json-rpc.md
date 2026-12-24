# Execution JSON-RPC

Execution JSON-RPC رابطی است که برنامه‌ها از طریق آن با Execution Client تعامل می‌کنند.

## کاربردهای رایج

- خواندن موجودی و اطلاعات بلاک.
- خواندن storage و اجرای call بدون ارسال تراکنش.
- ارسال تراکنش امضاشده.
- دریافت receipt و logها.
- برآورد gas و بررسی وضعیت شبکه.

## نمونه متدها

| Method | کاربرد |
|---|---|
| `eth_chainId` | شناسه زنجیره |
| `eth_blockNumber` | شماره بلاک جاری |
| `eth_getBalance` | موجودی حساب |
| `eth_call` | اجرای call بدون ثبت تراکنش |
| `eth_sendRawTransaction` | ارسال تراکنش امضاشده |
| `eth_getTransactionReceipt` | دریافت receipt |

## مرجع
- [Execution APIs](https://github.com/ethereum/execution-apis)
