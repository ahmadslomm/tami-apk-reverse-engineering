# 🔍 Tami APK — Reverse Engineering Report

تقرير هندسة عكسية تقني كامل لتطبيق **Tami** (`com.ysl.talk`) الإصدار **3.02.128**.

## 📄 التقرير
افتح **[`index.html`](./index.html)** في المتصفح لعرض التقرير الكامل والمنسّق.

## ملخّص
- **نوع التطبيق:** دردشة صوتية اجتماعية / غرف بث حيّ (Voice-Chat Live Rooms)
- **الحزمة:** `com.ysl.talk` · **الإصدار:** 3.02.128 (128) · **الحجم:** 113 MB
- **نقطة البداية:** `blind.ivker.lynxi.SFStPatternInfoUserActivity`
- **المكوّنات:** 84 Activity · 10 Services · 7 Receivers · 8 Providers
- **محرّك الصوت:** Agora RTC · **المراسلة:** Tencent IM + NetEase NIM · **التجميل:** FaceUnity
- **الدخول:** Facebook + Google Sign-In · **الدفع:** Google Play Billing 8.0.0
- **Firebase Project:** `tami-98c4a`

## يتضمّن التقرير
① نظرة عامة · ② نقطة البداية · ③ الشاشات والمكوّنات · ④ خريطة التنقّل ·
⑤ الميزات · ⑥ السيرفرات و API · ⑦ تسجيل الدخول · ⑧ تحليل res/ و dex ·
⑨ المكتبات والتقنيات · ⑩ الملاحظات الأمنية

## المنهجية والأدوات
تحليل ثابت (Static Analysis): `unzip` · `jadx 1.5.0` · `strings` · فحص AndroidManifest والأصول.

> ⚠️ الغرض تعليمي/تحليلي بحت.
