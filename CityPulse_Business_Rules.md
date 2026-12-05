# CityPulse AI — Business Rules & Decisions Log
# سجل القرارات وقواعد العمل

> **الغرض من الملف:** توثيق كل قرار تقني وتشغيلي تم الاتفاق عليه في المشروع.
> كل قرار فيه: المشكلة، الخيارات المتاحة، القرار النهائي، والسبب.
> **يُحدَّث هذا الملف فور اتخاذ أي قرار جديد.**
>
> **Status Legend:**
> - ✅ DECIDED — تم الاتفاق النهائي
> - 🔄 PENDING — لم يُحسم بعد
> - ⚠️ REVISIT — قرار مؤقت قابل للتغيير

---

## فهرس القرارات

| # | الموضوع | القرار | الحالة |
|---|---|---|---|
| BR-01 | تعارض تصنيف المواطن مع اقتراح الـ AI | الاحتفاظ بالقيمتين منفصلتين + Operator يقرر | ✅ DECIDED |
| BR-02 | هل الصور تدخل في تحليل الـ AI؟ | تحليل منفصل (NLP + CV) والـ Backend يجمع النتيجتين | ✅ DECIDED |
| BR-03 | أي تصنيف يُستخدم في البحث عن Duplicates؟ | التصنيف المؤكد إن وُجد، وإلا المتاح مؤقتاً | ✅ DECIDED |
| BR-04 | ماذا يحدث بعد Reopened؟ | يرجع إلى Under Review والـ Operator يقرر | ✅ DECIDED |
| BR-05 | كيف نخزن الموقع في الـ Database؟ | الاتنين: وصف نصي + إحداثيات PostGIS | ✅ DECIDED |
| BR-06 | AI DB Access | لا يوجد — Backend هو الوسيط الوحيد | ✅ DECIDED |
| BR-07 | هل الـ Duplicate merge تلقائي؟ | لا — Operator يقرر يدوياً دائماً | ✅ DECIDED |
| BR-08 | البلاغ لو فشل الـ AI؟ | يُحفظ ويظل متاحاً للمراجعة اليدوية | ✅ DECIDED |
| BR-09 | الخريطة والـ GPS | Leaflet.js + OpenStreetMap — بدون Google Maps | ✅ DECIDED |
| BR-10 | لغة التقارير | عربي — مع دعم RTL في الواجهة | ✅ DECIDED |
| BR-11 | نهج قاعدة البيانات | Code First مع EF Core Migrations | ✅ DECIDED |
| BR-12 | دور الـ AI في المنظومة | استشاري فقط — الإنسان يتخذ القرار النهائي | ✅ DECIDED |
| BR-13 | الصور هل هي إلزامية؟ | اختيارية عند التقديم | ✅ DECIDED |
| BR-14 | دمج دور Supervisor مع Operator في MVP؟ | يمكن الدمج مع إبقاء الكود قابلاً للفصل لاحقاً | ✅ DECIDED |
| BR-15 | نسبة Similarity لاعتبار البلاغ Duplicate Candidate | أكبر من 0.75 | ✅ DECIDED |
| BR-16 | نطاق البحث الجغرافي للـ Duplicates | 100 متر | ✅ DECIDED |
| BR-17 | الإبلاغ بدون حساب (Anonymous) | غير مدعوم في MVP | 🔄 PENDING |
| BR-18 | قنوات الإشعارات | داخل المنصة فقط في MVP | ✅ DECIDED |

---

## تفاصيل القرارات

---

### BR-01 — تعارض تصنيف المواطن مع اقتراح الـ AI
**Category Conflict: Citizen vs AI**

**المشكلة:**
المواطن يختار Category بنفسه أثناء تقديم البلاغ، وفي نفس الوقت الـ AI يقترح Category بناءً على تحليله للوصف والصورة.
قد يتعارض الاختياران — مثال: المواطن اختار "Garbage" لكنه كتب "فيه حفرة كبيرة في الشارع" فالـ AI اقترح "Potholes".

**الخيارات المدروسة:**

| الخيار | الوصف | المشكلة |
|---|---|---|
| A ✅ | الاحتفاظ بالقيمتين منفصلتين + Operator يحدد النهائي | لا توجد مشكلة |
| B ❌ | الـ AI يستبدل اختيار المواطن تلقائياً | يتعارض مع مبدأ أن AI استشاري فقط |
| C ❌ | المواطن يختار مرة ثانية بعد رؤية اقتراح الـ AI | يعقد تجربة المستخدم |

**القرار النهائي: الخيار A ✅**

**التطبيق في الـ Database:**

```
Reports Table:
├── citizen_category      VARCHAR   -- اختيار المواطن الأصلي (لا يتغير أبداً)
├── ai_suggested_category VARCHAR   -- اقتراح الـ AI (يُخزن في AIAnalysis)
└── confirmed_category    VARCHAR   -- القرار النهائي للـ Operator (NULL حتى المراجعة)
```

**قواعد التطبيق:**
- `citizen_category` يُخزَّن عند التقديم ولا يُعدَّل أبداً.
- `ai_suggested_category` يُخزَّن في جدول `AIAnalysis` المنفصل.
- `confirmed_category` يُحدَّد فقط بواسطة الـ Operator بعد المراجعة.
- الـ Operator يرى الثلاثة أمامه في صفحة المراجعة.
- في حالة عدم وجود AI analysis، يرى الـ Operator فقط اختيار المواطن.

---

### BR-02 — هل الصور تدخل في تحليل الـ AI؟
**Image Analysis Scope**

**المشكلة:**
عندنا فريقين للـ AI:
- **NLP Team:** يحلل الوصف النصي العربي.
- **Computer Vision Team:** يحلل الصور.

المواطن يرفع صورة اختيارية. هل الـ AI يحلل النص فقط، الصورة فقط، أم الاثنين معاً؟

**الخيارات المدروسة:**

| الخيار | الوصف | المشكلة |
|---|---|---|
| A | دمج تحليل النص والصورة في نتيجة واحدة | تعقيد تقني عالٍ في MVP |
| B ✅ | تحليل منفصل — NLP يحلل النص، CV يحلل الصورة، Backend يجمع | فصل واضح للمسؤوليات |
| C | النص فقط في MVP، الصور كأدلة | يُضعف دور CV Team |

**القرار النهائي: الخيار B ✅**

**التطبيق:**

```
Backend يستقبل من NLP:
{
  "text_category": "potholes",
  "text_confidence": 0.87
}

Backend يستقبل من CV:
{
  "image_category": "potholes",
  "image_confidence": 0.91
}

Backend يحفظ النتيجتين منفصلتين في AIAnalysis:
{
  "nlp_suggested_category": "potholes",
  "nlp_confidence": 0.87,
  "cv_suggested_category": "potholes",
  "cv_confidence": 0.91,
  "final_suggested_category": "potholes"  -- يُحسب بقاعدة الأعلى ثقة أو الاتفاق
}
```

**قاعدة دمج النتيجتين (Fusion Rule):**

```
إذا اتفق NLP و CV على نفس الفئة → استخدم الفئة المتفق عليها
إذا اختلفا → استخدم الفئة الأعلى confidence
إذا لم تُرفع صورة → استخدم نتيجة NLP فقط
إذا فشل أحدهما → استخدم نتيجة الآخر مع تسجيل الفشل
```

**ملاحظة مهمة:**
- لو الصورة لم تُرفع → CV لا يُستدعى أصلاً.
- كل service يُستدعى بشكل مستقل من الـ Background Job.
- فشل أحدهما لا يوقف الآخر.

---

### BR-03 — أي تصنيف يُستخدم في البحث عن Duplicates؟
**Category Used for Duplicate Search**

**المشكلة:**
عند البحث عن بلاغات مكررة قريبة جغرافياً، لازم نحدد نبحث بأي تصنيف:
- هل بتصنيف المواطن؟
- هل باقتراح الـ AI؟
- هل بالتصنيف المؤكد من الـ Operator؟

**الخيارات المدروسة:**

| الخيار | الوصف | المشكلة |
|---|---|---|
| A | Citizen Category دائماً | المواطن ممكن يكون اختار غلط |
| B | AI Suggested Category دائماً | AI ممكن يكون مش دقيق |
| C ✅ | Confirmed إن وُجد، وإلا المتاح مؤقتاً | الأكثر دقة على المدى الطويل |

**القرار النهائي: الخيار C ✅**

**منطق التطبيق:**

```
الدالة: GetCategoryForDuplicateSearch(report)

إذا كان confirmed_category موجوداً (Operator راجع)
    → استخدم confirmed_category

إذا لم يكن موجوداً وكان ai_suggested_category موجوداً
    → استخدم ai_suggested_category مؤقتاً

إذا لم يكن أي منهما موجوداً
    → استخدم citizen_category

وفي جميع الحالات: Text Similarity تُحسب بغض النظر عن التصنيف
```

**قاعدة إضافية:**
- عند تأكيد الـ Operator للتصنيف، تُعاد حسابات الـ Duplicate Candidates تلقائياً إن احتاج الأمر.
- البلاغات اللي تصنيفها مختلف لكن Text Similarity عالية (> 0.75) تُعرض أيضاً كـ Candidates — لأن المواطن ممكن يكون اختار تصنيف خاطئ.

---

### BR-04 — ماذا يحدث بعد Reopened؟
**Post-Reopened Workflow**

**المشكلة:**
لما تقرير ينتقل من `Resolved` إلى `Reopened`، لازم نحدد الخطوة التالية بوضوح لأن كل انتقال له صلاحيات وإشعارات وسجلات مختلفة.

**مثال عملي:**
1. مواطن بلّغ عن حفرة.
2. تم تعيين عامل ميدان.
3. العامل أصلح وأرسل أدلة.
4. الـ Operator وافق → `Resolved`.
5. المواطن اكتشف إن الحفرة لسه موجودة → `Reopened`.
6. **إيه اللي يحصل بعد كده؟**

**الخيارات المدروسة:**

| الخيار | الوصف | المشكلة |
|---|---|---|
| A ✅ | يرجع إلى Under Review | الأكثر مرونة وأماناً |
| B | يرجع مباشرة إلى Assigned (نفس الـ Worker) | ممكن الـ Worker يكون مش متاح |
| C | Reopened كحالة وسيطة والـ Operator يقرر | يزود التعقيد |

**القرار النهائي: الخيار A ✅**

**Status Transitions المحدَّثة:**

```
Submitted      → Under Review       (Supervisor)
Submitted      → Rejected           (Supervisor — سبب إلزامي)
Under Review   → Needs More Info    (Supervisor)
Needs More Info→ Under Review       (Supervisor)
Under Review   → Assigned           (Supervisor — تحديد Worker إلزامي)
Assigned       → In Progress        (Field Worker)
In Progress    → Resolved           (Supervisor — بعد مراجعة الأدلة)
Resolved       → Reopened           (Supervisor — سبب إلزامي)
Reopened       → Under Review       (تلقائي فور الـ Reopen)
```

**قواعد الـ Reopen:**
- السبب إلزامي عند الـ Reopen.
- يُنشأ `StatusHistory` record يوضح: من فتح التقرير من جديد، متى، وليه.
- الأدلة السابقة (صور العامل) تُحفظ ولا تُحذف.
- يحق للـ Operator تعيين نفس الـ Worker أو عامل آخر بعد المراجعة.
- الـ Assignment السابق يُلغى تلقائياً عند الرجوع لـ Under Review.

---

### BR-05 — كيف نخزن الموقع في الـ Database؟
**Location Storage**

**المشكلة:**
عندنا نوعان من بيانات الموقع:
- **وصف نصي:** "شارع طه حسين، بجوار المدرسة الابتدائية"
- **إحداثيات:** Latitude: 28.1099 / Longitude: 30.7503

**الخيارات المدروسة:**

| الخيار | الوصف | المشكلة |
|---|---|---|
| A | Coordinates فقط | الإنسان مش قادر يفهم الإحداثيات بدون خريطة |
| B | Description فقط | مستحيل عمل Geo Query للـ Duplicates |
| C ✅ | الاتنين معاً | الحل الأمثل |

**القرار النهائي: الخيار C ✅**

**التطبيق في الـ Database:**

```sql
Reports Table:
├── location_description  TEXT        -- وصف المواطن النصي (لا يتغير)
├── location              GEOMETRY    -- PostGIS Point (SRID 4326)
│   -- يُخزَّن كـ: ST_SetSRID(ST_MakePoint(longitude, latitude), 4326)
├── latitude              FLOAT       -- للقراءة السريعة بدون PostGIS parsing
└── longitude             FLOAT       -- للقراءة السريعة بدون PostGIS parsing
```

**في EF Core:**

```csharp
using NetTopologySuite.Geometries;

public class Report
{
    public string LocationDescription { get; set; } = null!;  // النص
    public Point? Location { get; set; }                       // PostGIS Point
    public double? Latitude { get; set; }                      // للعرض السريع
    public double? Longitude { get; set; }                     // للعرض السريع
}
```

**قواعد التخزين:**
- `location_description` إلزامي دائماً (المواطن لازم يصف المكان نصياً).
- `location` (PostGIS Point) يُخزَّن إن توفرت إحداثيات من المواطن.
- `latitude` و `longitude` يُخزَّنان دائماً إن توفرت الإحداثيات (للعرض السريع).
- إذا لم يُحدد المواطن موقعه على الخريطة → يُخزَّن الوصف النصي فقط.
- البحث الجغرافي (Duplicate Detection) يعمل فقط إذا كانت الإحداثيات متوفرة.

---

### BR-06 — AI DB Access
**AI Service Database Access**

**القرار النهائي: ✅ AI Service لا تملك أي وصول مباشر للـ Database**

**التطبيق:**

```
Angular Frontend
      ↓
.NET Backend API  ←── الوسيط الوحيد مع الـ DB
      ↓
Python AI Service  ←── يستقبل بيانات من .NET فقط
      ↓
PostgreSQL  ←── لا يتصل به AI مطلقاً
```

**السبب:**
- الـ .NET Backend هو مصدر الحقيقة الوحيد (Single Source of Truth).
- يمنع أي تعديل غير مصرح به للبيانات.
- يبسّط الـ Security — نقطة وصول واحدة للـ DB.

---

### BR-07 — هل الـ Duplicate Merge تلقائي؟
**Automatic Duplicate Merging**

**القرار النهائي: ✅ لا يوجد دمج تلقائي في MVP — Operator يقرر يدوياً دائماً**

**التطبيق:**

```
AI يقترح → "هذا البلاغ يشبه البلاغ #123 بنسبة 87%"
                    ↓
            Operator يرى الاقتراح
                    ↓
        يختار: تأكيد التكرار | رفض التكرار
                    ↓
    .NET يسجل القرار في جدول DuplicateLinks
    + ينشئ StatusHistory record
```

**ما لا يحدث تلقائياً:**
- لا يُحذف أي بلاغ تلقائياً.
- لا يُدمج أي بلاغ تلقائياً.
- لا يتغير status البلاغ تلقائياً بسبب اكتشاف التكرار.

---

### BR-08 — البلاغ لو فشل الـ AI؟
**AI Failure Behavior**

**القرار النهائي: ✅ البلاغ يُحفظ ويظل متاحاً للمراجعة اليدوية**

**التطبيق:**

```
حالات الفشل:
├── AI Service غير متاح (timeout / down)
├── AI رجع response غير صالح
└── AI confidence منخفضة جداً (< 0.50)

في كل الحالات:
✅ البلاغ يُحفظ كاملاً في الـ DB
✅ AIAnalysis.ProcessingStatus = FAILED أو PENDING
✅ يظهر للـ Operator: "AI analysis unavailable — manual review required"
✅ Retry job يُضاف في Queue (max 3 مرات)
❌ لا يُحذف البلاغ
❌ لا يُوقف workflow المراجعة اليدوية
```

---

### BR-09 — الخريطة والـ GPS
**Maps & Location Technology**

**القرار النهائي:**

| التقنية | القرار |
|---|---|
| مكتبة الخرائط | Leaflet.js + ngx-leaflet ✅ |
| Tiles (خلفية الخريطة) | OpenStreetMap ✅ (مجاني 100%) |
| GPS | browser navigator.geolocation ✅ (مجاني، built-in) |
| Google Maps API | ❌ لا يُستخدم |

**السبب:** Google Maps API مدفوع وغير ضروري للـ MVP.

---

### BR-10 — لغة التقارير
**Report Language**

**القرار النهائي: ✅ اللغة العربية — مع دعم RTL في الواجهة**

**التطبيق:**
- الوصف النصي للبلاغ: عربي.
- نموذج الـ NLP: CAMeL-BERT / AraBERT (مخصص للعربية).
- الواجهة: تدعم RTL.
- واجهة الـ Admin والـ Dashboard: يمكن أن تكون إنجليزي (قرار Frontend team).

---

### BR-11 — نهج قاعدة البيانات
**Database Approach**

**القرار النهائي: ✅ Code First مع EF Core Migrations**

**السبب:**
- EF Core مع Npgsql يعمل بنفس طريقة SQL Server.
- الـ Migrations محفوظة في الكود ومتتبَّعة في Git.
- أسهل للتعديل عند تغيير المتطلبات.

```bash
# الأوامر الأساسية
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package NetTopologySuite

# إنشاء Migration
dotnet ef migrations add InitialCreate

# تطبيق Migration
dotnet ef database update
```

---

### BR-12 — دور الـ AI في المنظومة
**AI Role**

**القرار النهائي: ✅ AI استشاري فقط — الإنسان يتخذ القرار النهائي دائماً**

**ما يفعله AI:**
- يقترح الفئة + نسبة الثقة.
- يقترح الأولوية.
- يقترح الجهة المختصة.
- يكتشف المرشحين للتكرار.
- يولّد ملخصاً قصيراً.

**ما لا يفعله AI:**
- لا يغلق بلاغاً.
- لا يدمج بلاغات.
- لا يعيّن عمالاً.
- لا يتخذ أي قرار نهائي.

---

### BR-13 — الصور هل هي إلزامية؟
**Photo Upload Requirement**

**القرار النهائي: ✅ الصور اختيارية عند تقديم البلاغ**

**قواعد التطبيق:**
- المواطن يمكنه تقديم بلاغ بدون صورة.
- إذا لم تُرفع صورة → CV Analysis لا يُستدعى.
- الوصف النصي إلزامي دائماً.
- الموقع (نصي على الأقل) إلزامي دائماً.

---

### BR-14 — دمج Supervisor مع Operator في MVP
**Role Merging in MVP**

**القرار النهائي: ✅ يمكن الدمج مع إبقاء الكود قابلاً للفصل لاحقاً**

**التطبيق:**
- في MVP: دور واحد باسم `Supervisor` يملك صلاحيات الاثنين.
- في الكود: الصلاحيات تُعرَّف بـ Claims وليس بالـ Role Name مباشرة.

```csharp
// بدلاً من:
[Authorize(Roles = "Supervisor")]

// استخدم:
[Authorize(Policy = "CanAssignReports")]

// وفي الـ Policy:
options.AddPolicy("CanAssignReports",
    policy => policy.RequireClaim("Permission", "reports.assign"));
```

هكذا يمكن لاحقاً فصل الدورين بدون تغيير الـ endpoints.

---

### BR-15 — نسبة Similarity لاعتبار البلاغ Duplicate Candidate
**Similarity Threshold**

**القرار النهائي: ✅ Score > 0.75 للظهور كـ Duplicate Candidate**

| النسبة | الإجراء |
|---|---|
| > 0.75 | يظهر كـ Duplicate Candidate للـ Operator |
| 0.50 – 0.75 | لا يُعرض (تشابه منخفض) |
| < 0.50 | يُهمَل تماماً |

> **ملاحظة:** هذه القيمة قابلة للضبط (configurable) — ممكن تتغير بعد الاختبار الفعلي.

---

### BR-16 — نطاق البحث الجغرافي للـ Duplicates
**Geographic Search Radius**

**القرار النهائي: ✅ 100 متر**

```sql
-- PostGIS Query
SELECT * FROM Reports
WHERE ST_DWithin(
    location::geography,
    @newLocation::geography,
    100  -- 100 متر
)
AND status NOT IN ('Resolved', 'Rejected')
```

> **ملاحظة:** القيمة قابلة للضبط — 100 متر مناسب للمناطق الحضرية.

---

### BR-17 — الإبلاغ بدون حساب (Anonymous)
**Anonymous Reporting**

**الحالة: 🔄 PENDING — لم يُحسم بعد**

**الخيارات:**
- A: غير مدعوم في MVP (تسجيل الدخول إلزامي).
- B: مدعوم مع قيود (بدون تتبع الحالة).

> **يتطلب قرار الفريق قبل Sprint 1.**

---

### BR-18 — قنوات الإشعارات
**Notification Channels**

**القرار النهائي: ✅ إشعارات داخل المنصة فقط في MVP**

**ما هو مدعوم في MVP:**
- إشعار داخل التطبيق عند كل تغيير في حالة البلاغ.

**ما هو مؤجل لما بعد MVP:**
- SMS notifications.
- Push notifications (للموبايل).
- Email notifications.

---

## قواعد عامة غير قابلة للتفاوض

```
1. بيانات المواطن الأصلية لا تُعدَّل أبداً بعد التقديم.
2. AI لا يتصل بالـ Database مباشرة أبداً.
3. لا يُحذف أي بلاغ تلقائياً لأي سبب.
4. كل تغيير في الحالة يُنشئ StatusHistory record إلزامياً.
5. الرفض وإعادة الفتح يستلزمان سبباً مكتوباً إلزامياً.
6. فشل الـ AI لا يوقف workflow المراجعة اليدوية.
7. المواطن يرى بلاغاته فقط — لا يرى بلاغات الآخرين.
8. الملاحظات الداخلية (Internal Notes) لا تظهر للمواطن أبداً.
```

---

## سجل التعديلات

| التاريخ | القرار | التغيير | بواسطة |
|---|---|---|---|
| ديسمبر 2026 | BR-01 إلى BR-18 | الإنشاء الأولي | Ahmed + AI |

---

*CityPulse AI — Business Rules & Decisions Log — الإصدار 1.0 — ديسمبر 2026*
