# مُفرِّغ الكتب - تحويل

واجهة ويب عربية (PWA) لتشغيل أداة [tahweel-rs](https://github.com/ieasybooks/tahweel-rs) سحابيًا عبر **GitHub Actions**، مع استضافة الواجهة على **GitHub Pages**.

تحوّل الواجهة ملفات PDF والصور إلى DOCX و/أو TXT دون الحاجة إلى تثبيت أي شيء على الهاتف، ودون خادم خاص.

**الرابط المباشر:** <https://alwaqad-afk.github.io/tahweel-pwa/>

---

## كيف يعمل

1. تنشئ الواجهة معرّف عملية فريدًا (`<id>`) وتتحقق من المستودع.
2. ترفع الملف المختار بصيغة Base64 إلى مسار مؤقت `tmp/<id>/<filename>` عبر **GitHub Contents API** (`api.github.com`).
3. تشغّل سير العمل `convert.yml` عبر `workflow_dispatch` وتمرّر له:
   - `job_id`
   - `file_path`
   - `formats`
4. ينزّل سير العمل أداة `tahweel v0.2.0`، ثم ينزّل الملف المؤقت عبر Contents API، ويحوّله عبر Google Drive OCR.
5. يرفع سير العمل ملفات المخرجات إلى `outputs/<id>/` عبر Contents API، ويحذف الملف المؤقت من `tmp/` ومن مساحة العمل (حتى عند فشل التحويل).
6. تفحص الواجهة مجلد `outputs/<id>/` كل 10 ثوانٍ، وتتابع حالة التشغيل في Actions لإظهار الفشل مبكرًا. عند ظهور المخرجات تعرض أزرار تنزيل تستخدم رابط `download_url` الخام للمستودعات العامة، وإلا تجلب الملف عبر Contents API بترويسة `Accept: application/vnd.github.raw+json`.

> المخرجات تُكتب بجانب ملف الإدخال داخل `work/`، ثم تُرفع إلى المسودة.

---

## المتطلبات

- حساب GitHub ومستودع **عام** (لاستخدام GitHub Pages المجاني).
- تفعيل **GitHub Actions** في المستودع.
- ملف اعتماد **Google Drive OAuth** بصيغة JSON (ناتج تسجيل الدخول في tahweel).
- **Fine-grained PAT** لاستخدام الواجهة من المتصفح.

### صلاحيات الـ PAT المطلوبة

| الصلاحية | المستوى |
|---|---|
| Contents | Read and write |
| Actions | Read and write |
| Metadata | Read-only (إلزامية تلقائيًا) |

اقصر نطاق التوكن على مستودع `tahweel-pwa` فقط.

---

## الإعداد

### 1) إضافة السر `TAHWEEL_TOKEN`

من المستودع:

```
Settings → Secrets and variables → Actions → New repository secret
```

- **Name:** `TAHWEEL_TOKEN`
- **Secret:** محتوى ملف `google-token.json` الخاص بـ Google Drive OAuth كاملًا.

> هذا السر ليس GitHub PAT. هو اعتماد Google Drive الذي تستخدمه أداة tahweel، ويُكتب مؤقتًا في ملف داخل بيئة التشغيل ثم يُحذف.

### 2) تفعيل GitHub Pages

```
Settings → Pages → Source: Deploy from a branch → main → / (root) → Save
```

سيصبح رابط التطبيق:

```
https://<username>.github.io/tahweel-pwa/
```

### 3) فتح التطبيق

1. افتح رابط Pages.
2. افتح قسم **إعدادات الاتصال**.
3. أدخل `username/repo` (مثال: `ALWAQAD-afk/tahweel-pwa`).
4. أدخل الـ Fine-grained PAT.
5. اختر ملفًا (`.pdf` أو `.png` أو `.jpg` أو `.jpeg`) وصيغة المخرجات.
6. اضغط **بدء التحويل**.

تُحفظ بيانات الاتصال في `localStorage` على جهازك فقط.

---

## الصيغ المدعومة

| النوع | الصيغ |
|---|---|
| الإدخال | `.pdf`، `.png`، `.jpg`، `.jpeg` |
| المخرجات | `DOCX`، `DOCX + TXT`، `TXT` |

---

## بنية المشروع

```
tahweel-pwa/
├── .github/
│   └── workflows/
│       └── convert.yml   # تنزيل tahweel، التحويل، ورفع المخرجات
├── index.html            # واجهة PWA العربية (RTL)
├── manifest.json         # تعريف التطبيق والأيقونات
└── README.md
```

### مدخلات سير العمل

| المدخل | مطلوب | الافتراضي | الوصف |
|---|---|---|---|
| `job_id` | نعم | — | معرّف العملية لحفظ المخرجات في `outputs/<job_id>` |
| `file_path` | نعم | — | مسار الملف المؤقت داخل المستودع (`tmp/<id>/<filename>`) |
| `formats` | لا | `docx,txt` | صيغ المخرجات مفصولة بفاصلة |

> يتضمن أرشيف tahweel ملف `libpdfium.so`، ويجب أن يبقى بجانب الملف التنفيذي. يتولى سير العمل نسخه تلقائيًا.

---

## الأمان والخصوصية

- الـ PAT يُحفظ في `localStorage` داخل متصفحك فقط، ولا يُرسل إلى أي خادم غير خادم GitHub (`api.github.com`).
- لا توجد سكربتات خارجية في الصفحة.
- الملف يُرفع مؤقتًا إلى `tmp/` في مستودعك، ويُحذف تلقائيًا بعد انتهاء التحويل.
- اعتماد Google Drive يُخزَّن كـ GitHub Secret، ويُكتب في ملف مؤقت يُحذف فور انتهاء التحويل (حتى عند الفشل).
- استخدم PAT مخصصًا لهذا التطبيق، وألغِه متى شئت.
- لا تشارك رابط المستودع مع توكن مضمّن في الكود؛ لا يوجد أي توكن داخل الملفات.

---

## استكشاف الأخطاء

| المشكلة | السبب المحتمل | الحل |
|---|---|---|
| `401` | التوكن غير صالح أو منتهي | أنشئ PAT جديدًا وأدخله في الإعدادات |
| `403` | صلاحيات ناقصة أو حد المعدل | تحقق من Contents وActions |
| `404` | اسم المستودع خاطئ أو لا وصول للتوكن | تحقق من `username/repo` |
| `404` عند تشغيل الـ workflow | `convert.yml` غير موجود على الفرع الافتراضي | ادفع الملف إلى `main` |
| فشل التشغيل فورًا (0 ثانية) | ملف سير العمل غير صالح (YAML) | تحقق من صحة `.github/workflows/convert.yml` |
| لا تظهر مخرجات | فشل التحويل أو اعتماد Google | راجع سجل Actions |
| فشل تنزيل PDF | `libpdfium.so` غير موجود بجانب `tahweel` | تأكد من نسخه في خطوة التجهيز |

---

## ملاحظات

- التطبيق يعمل كصفحة ويب كاملة، والـ manifest يتيح إضافته إلى الشاشة الرئيسية. التثبيت الكامل كـ PWA في Chrome قد يتطلب Service Worker، وهو غير مضاف حاليًا ضمن الملفات الثلاثة.
- التحويل يعتمد على Google Drive OCR، لذا قد تستغرق الكتب الكبيرة عدة دقائق. تنتظر الواجهة حتى 30 دقيقة ثم تعرض رسالة انتهاء المهلة.
- تُحفظ المخرجات في `outputs/<job_id>/` داخل المستودع، ويمكن إعادة تنزيلها من الواجهة أو من صفحة المجلد في GitHub.

---

## شكر وتقدير

- [tahweel-rs](https://github.com/ieasybooks/tahweel-rs) — أداة التحويل الأصلية (MIT).
- [GitHub Actions](https://docs.github.com/actions) و[GitHub Pages](https://docs.github.com/pages).
