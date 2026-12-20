# ORIGIN — Marketing & Growth Studio

موقع ثابت (HTML واحد) جاهز لـ GitHub Pages. مفيش build ولا حاجة تتثبّت.

## النشر على GitHub Pages
1. اعمل Repository جديد على GitHub (مثلاً `origin-site`).
2. ارفع الملفات دي في الجذر (root): `index.html` و `.nojekyll` و `404.html`.
3. من Settings ← Pages: Source = `Deploy from a branch`، Branch = `main`، Folder = `/ (root)` ← Save.
4. بعد دقيقة الموقع يظهر على `https://USERNAME.github.io/origin-site/`.

لو عندك موقع قديم في نفس الـ repo، استبدل `index.html` القديم بالجديد.

## ملاحظات
- مكتبة three.js بتتحمل من cdnjs (وفيه بديل jsDelivr)، والخطوط من Google Fonts. لازم الزائر يكون عنده إنترنت.
- لو WebGL مش شغال على جهاز، الموقع بيشتغل عادي من غير الـ 3D.
- غيّر قبل الإطلاق: الإيميل `hello@origin.studio` (في `index.html`) ورابط واتساب `https://wa.me/` (حط رقمك: `https://wa.me/20XXXXXXXXXX`).
- لو حابب دومين خاص: Settings ← Pages ← Custom domain.
