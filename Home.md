# طرح‌یار (TarhYar) — ویکی دانش پروژه

> این ویکی، آینه‌ای (mirror) از `docs/wiki/` در ریپوی اصلی [`massoudsh/tarhyar`](https://github.com/massoudsh/tarhyar) است. نسخهٔ منبع همیشه همان‌جاست؛ این‌جا برای مرور سریع بدون کلون‌کردن ریپو نگه‌داری می‌شود.

کوپایلوت هوشمند طراحی و بررسی ضوابط معماری برای دفاتر طراحی و شرکت‌های طراحی-ساخت در تهران. پوزیشنینگ: کوپایلوت ضوابط و طراحی — نه گالری نمونه‌کار.

## پشته فنی
Next.js 15 (App Router) + React 19 + TypeScript + TailwindCSS + Framer Motion (حداقلی). داده استاتیک. استقرار: آروان‌کلود (Docker/Container + CDN).

## ساختار کد (`web/src/`)
```
app/            صفحات: home, about, contact, projects, services, copilot, api
components/     home, contact, copilot, projects, layout
data/           projects.ts
lib/            contactSchema.ts، compliance/
```

## دامنه فعلی (MVP)
شش صفحه: خانه، پروژه‌ها، جزئیات پروژه، خدمات، درباره ما، تماس — به‌علاوه بخش «کوپایلوت» (بررسی ضوابط/massing).

## صفحات این ویکی
- [[Index]] — کاتالوگ صفحات
- [[Schema]] — قوانین ساختار و نگه‌داری ویکی
- [[Log]] — تاریخچه تغییرات ویکی

## مخزن
[github.com/massoudsh/tarhyar](https://github.com/massoudsh/tarhyar) — شاخهٔ اصلی `main`.
