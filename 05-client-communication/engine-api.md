# Engine API

Engine API رابط ارتباطی میان Execution Client و Consensus Client در معماری پس از The Merge است.

## چرا لازم است؟

EL و CL مسئولیت‌های جداگانه دارند، اما برای ساخت و اعتبارسنجی بلاک باید اطلاعات را مبادله کنند. Engine API این هماهنگی را فراهم می‌کند.

## نمونه خانواده متدها

- `engine_newPayload`: ارائه payload برای بررسی Execution.
- `engine_forkchoiceUpdated`: اطلاع‌رسانی وضعیت fork choice و در شرایط مناسب درخواست ساخت payload.
- `engine_getPayload`: دریافت payload ساخته‌شده.

نام و رفتار دقیق متدها و نسخه‌ها تابع Engine API Specification و fork فعال شبکه است.

## امنیت ارتباط

Engine API معمولاً روی رابط خصوصی و محافظت‌شده با JWT authentication ارائه می‌شود. نباید آن را بدون محدودیت روی اینترنت عمومی expose کرد.

## مرجع
- [Execution APIs repository](https://github.com/ethereum/execution-apis)
