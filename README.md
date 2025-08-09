# Next.js + Supabase Starter (Arabic RTL)

مهيأ لك كنقطة بداية سريعة فيها:
- Next.js (App Router) + Tailwind
- Supabase (Auth + DB + Realtime)
- Prisma (Schema + Migrations)
- صفحة `/admin` لإضافة عناصر (اسم + وصف) وعرضها مباشرة

## 1) الإنطلاق محلياً
```bash
npm i
cp .env.example .env
# عبّئ مفاتيح Supabase و DATABASE_URL في .env
npm run dev
```
يفتح على: http://localhost:3000

## 2) تجهيز Supabase
1. أنشئ مشروع جديد في https://supabase.com
2. من Settings > API خذ:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
3. من Settings > Database خذ `DATABASE_URL` (Connection string) وضعه في `.env`

### إنشاء الجدول عبر Prisma
```bash
npx prisma migrate dev --name init
```
سيتم إنشاء جدول `items` تلقائياً.

> تأكد من تفعيل Realtime لجدول `items` من Supabase > Database > Replication > Realtime.

## 3) النشر على Vercel (Preview تلقائي)
1. ادفع المشروع إلى GitHub.
2. في https://vercel.com اختر Import project واربطه بمستودع GitHub.
3. أضف متغيرات البيئة (Environment Variables) التالية في مشروع Vercel:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `DATABASE_URL`
4. انشر. سيعطيك Vercel رابط **Preview** لكل تعديل (PR/commit).

## 4) QR Code للرابط
بعد نشر نسخة Preview، انسخ الرابط واستخدم أي مولّد QR عام (أو أضف صفحة مطورين تولّد QR لاحقاً).
مثال سريع (خارجي): https://www.qr-code-generator.com/

## 5) تخصيص سريع
- عدّل المظهر من `styles/globals.css`
- نموذج البيانات يبدأ بـ `Item` ويمكنك إضافة جداول جديدة في `prisma/schema.prisma`
- استخدم `/admin` لإدارة المحتوى البسيط — أو ابنِ لوحة كاملة حسب رغبتك.

بالتوفيق! 🚀

## نشر بخطوة واحدة على Vercel
1) ارفع هذا المجلد إلى GitHub (أو اسحب ZIP مباشرة في Vercel Import).
2) في Vercel، أضف نفس القيم في Project → Settings → Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `DATABASE_URL`  (نفس القيمة الموجودة في `.env`)
3) اضغط Deploy. أثناء البناء سيتم تشغيل `prisma migrate deploy` تلقائياً لإنشاء جدول `items`.
4) بعد انتهاء النشر، افتح رابط الـ Preview:
   - الصفحة الرئيسية: `/`
   - لوحة الإدارة: `/admin` (أضف/احذف عناصر وستظهر فوراً).
