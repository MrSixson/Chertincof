# چرتینکوف | پیام‌رسان خصوصی

رابط فارسی و واکنش‌گرای پیام‌رسان با ظاهر Cyberpunk / Neon. ذخیره پیام‌ها با Supabase انجام می‌شود.

## راه‌اندازی Supabase
1. در [Supabase](https://supabase.com/) یک پروژه بساز.
2. از Project Settings → API مقدار **Project URL** و کلید **anon / publishable** را بردار.
3. در `index.html` مقادیر `SUPABASE_URL` و `SUPABASE_ANON_KEY` را جایگزین کن.
4. فایل `supabase/schema.sql` را در Supabase Dashboard → SQL Editor اجرا کن.
5. پس از push تغییرات، GitHub Actions سایت را منتشر می‌کند.

**هشدار امنیتی:** فقط کلید anon/publishable برای مرورگر است. کلید `service_role` یا secret key را هرگز در سایت یا GitHub قرار نده. سیاست‌های SQL فعلی خواندن/درج ciphertext را برای نقش anon باز می‌گذارند؛ متن پیام‌ها در مرورگر رمزنگاری می‌شود، اما این سیاست‌ها جلوی اسپم یا مشاهده ciphertext را نمی‌گیرند. برای استفاده حساس باید احراز هویت، محدودسازی نرخ و سیاست‌های دقیق‌تر اضافه شود.

## انتشار
در مخزن، Settings → Pages را باز کن و Source را روی **GitHub Actions** قرار بده. Workflow در `.github/workflows/pages.yml` سایت را از ریشه مخزن منتشر می‌کند.
