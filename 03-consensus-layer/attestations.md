# Attestations

Attestation پیام امضاشده Validator است که اطلاعات رأی او را درباره وضعیت زنجیره و checkpointها منتقل می‌کند.

## چرا Attestation مهم است؟

رأی‌های Validatorها در fork choice و محاسبه finality نقش دارند. وزن رأی‌ها با stake مربوط به Validatorها مرتبط است.

## اجزای مفهومی

Attestation شامل داده‌ای درباره slot، committee، رأی به head و رأی‌های checkpoint است؛ ساختار دقیق آن در Consensus Specs تعریف می‌شود.

## مسیر کلی

Validator Client وظیفه را از Consensus Client دریافت می‌کند، داده را امضا می‌کند و پیام امضاشده برای انتشار به Consensus Client بازگردانده می‌شود.

## منبع
- [Ethereum Consensus Specs](https://github.com/ethereum/consensus-specs)
