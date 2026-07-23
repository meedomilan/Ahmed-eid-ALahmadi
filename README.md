# Ahmed Pro Ultimate Signals v1.1 CLEAN

بوت مستقل عن بوت Bollinger، يراقب جميع عقود Binance USDⓈ-M Futures الدائمة والمنتهية بـ USDT.

## الفريمات
15m, 1h, 4h, 1d, 1w

## التنبيهات
- Golden Bullish/Bearish LIVE.
- Golden Bullish/Bearish CONFIRMED بعد الإغلاق.
- BUY / SELL LIVE.
- Golden + High Momentum.
- STRONG BUY / STRONG SELL.
- ULTIMATE BUY / ULTIMATE SELL عند تحقق جميع الشروط القوية.
- تصنيف القوة والنسبة.
- وقت السعودية والسعر وروابط Binance Futures وTradingView.
- منع تكرار نفس الحدث داخل نفس الشمعة.
- طابور Telegram ومعالجة 429 و retry_after.

## Railway Variables
- TELEGRAM_BOT_TOKEN
- TELEGRAM_CHAT_ID
- PYTHONUNBUFFERED=1

لا تضع التوكن داخل الملفات.


## مهم
هذه النسخة لا ترسل Bollinger Upper Touch أو Bollinger Lower Touch كتنبيه مستقل. Bollinger يستخدم فقط كشرط داخل BUY/SELL وSTRONG/ULTIMATE.
