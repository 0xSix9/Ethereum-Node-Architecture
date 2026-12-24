# Execution Clients

Execution Client نرم‌افزاری است که قواعد Execution اتریوم را پیاده‌سازی می‌کند. کلاینت‌های مختلف باید در برابر ورودی یکسان، مطابق مشخصات پروتکل رفتار سازگار داشته باشند.

## نمونه‌های شناخته‌شده

| Client | Repository |
|---|---|
| Geth | https://github.com/ethereum/go-ethereum |
| Nethermind | https://github.com/NethermindEth/nethermind |
| Besu | https://github.com/hyperledger/besu |
| Erigon | https://github.com/erigontech/erigon |
| Reth | https://github.com/paradigmxyz/reth |

## چرا چند پیاده‌سازی وجود دارد؟

تنوع کلاینت‌ها وابستگی شبکه به یک کدبیس واحد را کاهش می‌دهد. تفاوت در زبان برنامه‌نویسی، معماری ذخیره‌سازی، عملکرد و ابزارهای عملیاتی می‌تواند انتخاب کلاینت را برای اپراتورها متفاوت کند.

## نکته عملیاتی

قبل از انتخاب کلاینت، مستندات رسمی همان پروژه را برای سخت‌افزار، pruning، روش sync، نسخه‌های پشتیبانی‌شده و تنظیمات API بررسی کنید. وجود چند کلاینت به معنی سازگاری کامل تمام گزینه‌ها یا برابری عملکرد آن‌ها نیست.
