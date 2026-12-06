# رفع الموقع على GitHub Pages — ريبو `kingsReview`

الفولدر ده **جاهز للرفع كما هو** ومبني بالفعل على المسار `/kingsReview/`،
فاللينك النهائي هيبقى:

```
https://<اسم-حسابك>.github.io/kingsReview/
```

- الحجم: **29.4 MB** — 118 ملف — أكبر ملف 1.8 MB
- GitHub بيقبل لحد **25 MB** للملف الواحد من واجهة المتصفح
- **مفيش أي ملف كبير هنا.** السبب في رسالة "الملفات كبيرة" قبل كده كان
  `cloudflared.exe` (54 MB) اللي في فولدر الويب الأصلي — مش موجود هنا.
- أغلب الحجم الجديد صور الملوك الـ50 في `assets/king-images` (حوالي 21.8 MB)،
  ودي صور مضغوطة وكلها أقل من 1 MB.

---

## الخطوات

### 1) ارفع الملفات
افتح الريبو `kingsReview` على GitHub →

**Add file → Upload files**

واسحب **محتويات الفولدر ده كلها** (مش الفولدر نفسه):

```
index.html
404.html
favicon.ico
metadata.json
.nojekyll
assets/        (مجلد)
_expo/         (مجلد)
README-GITHUB.md   (اختياري)
```

ثم **Commit changes**.

> مهم: واجهة GitHub بتقبل **100 ملف كحد أقصى** في المرة الواحدة، وإجمالي عدد
> الملفات هنا 118. فلو ظهرت رسالة حد الملفات، ارفعهم على دفعتين:
>
> - **الدفعة الأولى:** `index.html + 404.html + favicon.ico + metadata.json + .nojekyll`
>   ثم **Commit changes**.
> - **الدفعة الثانية:** مجلد `assets` (اللي جوّاه `king-images` و`node_modules`)
>   ثم **Commit changes**.
> - **الدفعة الثالثة:** مجلد `_expo` ثم **Commit changes**.
>
> الأفضل ترفع `assets` وحدها لأن عدد ملفات الصور كبير.
> لو مجلد واحد كبير أوي، ارفع `assets/king-images` و`assets/node_modules` كل واحد لوحده.

### 2) تأكد من ملف `.nojekyll`
الملف ده موجود بالفعل في الفولدر (فاضي، بالاسم ده بالظبط).
من غيره GitHub Pages بيمنع الملفات والمجلدات اللي بتبدأ بـ `_`،
ومجلد `_expo` هيبوظ والموقع هيطلع أبيض.

> لو مش ظاهر عندك في ويندوز: فعّل **View → Show → Hidden items**،
> أو ارفعه بالأمر: `git add -f .nojekyll`.

### 3) فعّل GitHub Pages
من الريبو: **Settings → Pages**

- **Source:** `Deploy from a branch`
- **Branch:** `main` (أو `master`) — والمجلد **`/ (root)`**
- اضغط **Save**

استنى دقيقة أو دقيقتين، وبعدها افتح:

```
https://<اسم-حسابك>.github.io/kingsReview/
```

### 4) اتأكد إن الروابط المباشرة شغالة
الملف `404.html` معمول نسخة من `index.html`، فلو حد فتح لينك مباشر زي
`/kingsReview/king/alexander_the_great` أو عمل Refresh، GitHub هيرجّعه على
`404.html` والتطبيق هيفتح عادي. متشيلش `404.html`.

---

## ملاحظات مهمة

- **متبدّلش اسم المجلد** `kingsReview` على GitHub، لأن البيلد متظبط على
  المسار `/kingsReview/`. لو غيّرت الاسم، لازم تعيد بناء الموقع بالمسار الجديد.
- **متحاولش تفتح `index.html` بالدبل كليك من الجهاز** — لازم يترفع على سيرفر
  (GitHub Pages أو أي سيرفر)، لأن التطبيق بيستخدم مسارات `/kingsReview/...`.
- لو ظهرت صفحة 404 من GitHub نفسها، استنى دقيقة كمان وجرّب **Ctrl+F5**،
  واتأكد إن الـ Branch والمجلد صح في Settings → Pages.
- لو الموقع فتح أبيض: اتأكد إن `.nojekyll` اترفع، وإن مجلد `_expo` اترفع كامل
  بنفس المسار `_expo/static/js/web/`.
- تحديث الموقع بعد كده: ارفع الملفات الجديدة بنفس الأسماء (Upload files →
  Commit) وهيستبدل القديم.

---

## محتويات الفولدر

| الملف/المجلد | الوظيفة |
| --- | --- |
| `index.html` | صفحة الدخول |
| `404.html` | نسخة من index لدعم الروابط المباشرة والـ Refresh |
| `favicon.ico` | أيقونة الموقع |
| `metadata.json` | بيانات بيلد Expo |
| `.nojekyll` | تعطيل Jekyll على GitHub Pages |
| `assets/` | صور الملوك والخطوط وأصول التطبيق |
| `_expo/` | كود التطبيق (JavaScript) |
