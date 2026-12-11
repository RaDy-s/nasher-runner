# nasher-runner

مشغّل مؤقت لناشر (mivtra.com/nasher) إلى أن تُفعَّل Cron Jobs في cPanel.

- `nasher-run` يعمل كل 5 دقائق، ويستدعي رابط التشغيل في ناشر مرة كل دقيقة لمدة 5 دقائق.
- الرابط محفوظ في السر `NASHER_RUN_URL`، ولا يظهر في الكود ولا في السجلات.
- `keepalive` يعيد تفعيل الجدولة كل شهر، لأن GitHub يوقفها بعد 60 يومًا بلا نشاط.
- ناشر نفسه لم يتغير.

## عند تفعيل Cron في cPanel
1. أضف مهمة «Once Per Minute» بالأمر:
   `curl -s "<رابط التشغيل من إعدادات ناشر>" > /dev/null`
2. أوقف هذا المشغّل: Actions → nasher-run → ⋯ → Disable workflow (وكذلك keepalive)، أو احذف المستودع.
