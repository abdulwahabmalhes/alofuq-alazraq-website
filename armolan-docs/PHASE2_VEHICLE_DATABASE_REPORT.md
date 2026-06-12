# Phase 2 — Vehicle Database Analysis Report
## Armolan Cutting Platform Research
**Date:** June 11, 2026 | **Status:** Complete | **Version:** Final

---

## Executive Summary

Vehicle pattern databases are the **core asset** of any cutting platform.
This phase answers the critical question: **who owns the patterns, how are they built, and can Armolan access them independently?**

**Key Finding:** Patterns are owned exclusively by the software companies that create them — not by vehicle manufacturers. This creates a direct lock-in risk: switching providers means losing access to all patterns built under that provider's license.

---

## Part A — من يملك الأنماط؟

### الإجابة الواضحة

```
❌ شركات السيارات (Toyota / BMW / Mercedes) لا تملك الأنماط
✅ شركات البرامج هي التي تبني وتملك الأنماط

كيف تُبنى الأنماط؟
الشركة ترسل فنيين لقياس السيارة بدقة
يُحوّلون القياسات لملفات Vector (SVG/DXF)
يختبرون الأنماط على سيارات حقيقية
يُضيفونها لقاعدة البيانات
يُحدّثونها عند اكتشاف أخطاء
```

### الملكية الفكرية — النتيجة القانونية

| الجهة | تملك الأنماط؟ | التفاصيل |
|---|:---:|---|
| شركات السيارات | ❌ | لا تملك أنماط القص — فقط تصميم السيارة |
| شركات البرامج | ✅ | تملك 100% حقوق الأنماط التي بنتها |
| المستخدم (المركّب) | ❌ | يحصل على ترخيص استخدام فقط — لا ملكية |
| Armolan (White Label) | ❌ | تحصل على ترخيص — الأنماط تبقى ملك المورد |

**مثال مباشر:**
> 3M تُعلن صراحةً: *"3M Company maintains copyrights, trademarks, and trade secret rights associated with the pattern data and related metadata."*

**الخلاصة القانونية لـ Armolan:**

```
⚠️ خطر Lock-in حقيقي:
إذا بنيت منصة Armolan على قاعدة أنماط مورد معين
ثم قررت تغيير المورد لاحقاً
→ لا يمكنك نقل الأنماط معك
→ الموزعون يبدأون من الصفر
→ هذا يُصعّب تغيير المورد بشكل كبير
```

---

## Part B — مزودو قواعد الأنماط

### 1. المزودون المدمجون مع برامج القص

#### Platinum Cut
> 🌐 [platinumcut.com](https://platinumcut.com/)

| المعيار | التفاصيل |
|---|---|
| **حجم القاعدة** | **+350,000 نمط** — الأكبر عالمياً |
| **التغطية** | يدّعي "virtually all vehicle models in the market" |
| **الأنماط الأوروبية** | ✅ مشمولة |
| **الأنماط — الشرق الأوسط** | ⚠️ غير مؤكد — يحتاج تحقق مباشر |
| **معدل التحديث** | منتظم — تفاصيل غير معلنة |
| **الملكية** | Platinum Cut تملك جميع الأنماط |
| **عند تغيير المورد** | ❌ لا يمكن نقل الأنماط |

---

#### DigiCut
> 🌐 [digicut.com](https://www.digicut.com/) · New Patterns: [digicut.com/new-patterns](https://www.digicut.com/new-patterns/)

| المعيار | التفاصيل |
|---|---|
| **حجم القاعدة** | **+200,000 نمط** — تنمو يومياً |
| **التغطية الجغرافية** | أمريكا الشمالية بشكل رئيسي — دولي محدود |
| **الأنماط الأوروبية** | ⚠️ جزئية |
| **الأنماط — الشرق الأوسط** | ⚠️ غير واضح — يحتاج تحقق |
| **التركيز الحالي** | 1,300+ عميل في 39 ولاية أمريكية |
| **الملكية** | DigiCut تملك جميع الأنماط |
| **عند تغيير المورد** | ❌ لا يمكن نقل الأنماط |

**معدل التحديث الفعلي (2026):**

| الشهر | PPF | Tint | Windshield | المجموع |
|---|:---:|:---:|:---:|:---:|
| يناير 2026 | 11 | 2 | 13 | **26** |
| فبراير 2026 | 8 | 3 | 18 | **29** |
| مارس 2026 | 14 | 4 | 11 | **29** |
| مايو 2026 | 20 | 2 | 27 | **49** |

✅ تحديث منتظم شهرياً — معدل جيد

---

#### FVD — Film & Vinyl Designs
> 🌐 [filmvinyldesigns.com](https://filmvinyldesigns.com/) · Patterns: [filmvinyldesigns.com/patterns](https://filmvinyldesigns.com/patterns)

| المعيار | التفاصيل |
|---|---|
| **حجم القاعدة** | **+130,000 نمط** |
| **التغطية الجغرافية** | USA، Canada، South America |
| **الأنماط الأوروبية** | ✅ جزئية — Audi، BMW، Mercedes، Porsche |
| **الأنماط — الشرق الأوسط** | ⚠️ **غير مذكورة — ضعيفة على الأرجح** |
| **الملكية** | FVD تملك جميع الأنماط |
| **عند تغيير المورد** | ❌ لا يمكن نقل الأنماط |

**⚠️ تحذير مهم لـ Armolan:**
FVD يُركّز على أمريكا الشمالية وأمريكا الجنوبية. إذا كان السوق الرئيسي لـ Armolan هو الشرق الأوسط وأوروبا — هذه نقطة ضعف جوهرية.

---

### 2. المزودون المستقلون للأنماط (اكتشاف مهم)

هؤلاء يبيعون الأنماط **بشكل مستقل** — بدون ربطها ببرنامج قص معين.

---

#### TOPS Film — DAS (Data Assist System)
> 🌐 [topsfilm.com/data-assist-system](https://topsfilm.com/Tops/data_assist_system)

| المعيار | التفاصيل |
|---|---|
| **حجم القاعدة** | **+140,000 نمط** سيارات + **+90,000 كيت PPF** |
| **الادعاء** | "World's largest & most comprehensive pattern repository" |
| **التقنية** | Variable Geometry — تعديل التغطية بدون خطأ |
| **التجربة** | 30 يوم مجاناً |
| **الاستقلالية** | ⚠️ مرتبط بـ TOPS Film brand |
| **API** | ❓ يحتاج استفسار |

---

#### AutoPatterns.art
> 🌐 [autopatterns.art](https://autopatterns.art/)

| المعيار | التفاصيل |
|---|---|
| **النموذج** | بيع أنماط فردية كملفات Vector (بدون اشتراك) |
| **التغطية** | كل موديلات السيارات الشائعة + trucks + motorcycles |
| **الأجهزة** | Roland، GCC Jaguar، Mimaki، Graphtec وغيرها |
| **الملفات** | متوافقة مع أي جهاز قص |
| **الاستقلالية** | ✅ **مستقل تماماً** — لا ربط بمورد بعينه |
| **Middle East** | ✅ Toyota Land Cruiser، أنماط شائعة موجودة |
| **API** | ❓ يحتاج استفسار |
| **نموذج التسعير** | Per-pattern أو اشتراك |

---

#### EvoPatterns
> 🌐 [evopatterns.com](https://evopatterns.com/)

| المعيار | التفاصيل |
|---|---|
| **النموذج** | أنماط PPF وWindow Tint لأي جهاز قص |
| **الاستقلالية** | ✅ مستقل |
| **التغطية** | غير معلن بالتفصيل — يحتاج استفسار |

---

#### XCUT Patterns
> 🌐 [xcutpatterns.com](https://xcutpatterns.com/)

| المعيار | التفاصيل |
|---|---|
| **النموذج** | ملفات أنماط precut جاهزة |
| **الاستقلالية** | ✅ مستقل |
| **التغطية** | يحتاج استفسار |

---

#### Sharpline Converting
> 🌐 [sharplinepro.com](https://sharplinepro.com/patterns)

| المعيار | التفاصيل |
|---|---|
| **النموذج** | أنماط احترافية للتركيب |
| **الاستقلالية** | ✅ مستقل |
| **التغطية** | USA بشكل رئيسي |

---

## Part C — تغطية سيارات الشرق الأوسط

### السيارات الأكثر شيوعاً في الشرق الأوسط

```
Toyota Land Cruiser    ← الأكثر شيوعاً في الخليج
Toyota Prado
Toyota Camry
Toyota Fortuner
Nissan Patrol          ← شائع جداً في الخليج
Nissan Xterra
Nissan Patrol
Lexus LX / GX
GMC Yukon / Tahoe
Ford F-150 Raptor
Mercedes G-Class
RAM 1500
```

### توافر الأنماط

| السيارة | متوفرة؟ | المصدر |
|---|:---:|---|
| Toyota Land Cruiser | ✅ | autopatterns.art + معظم قواعد البيانات |
| Toyota Camry 2025-2026 | ✅ | precutppf.store + DigiCut |
| Nissan Patrol 2019 | ✅ | tintmankits.com |
| Nissan Patrol (حديث) | ⚠️ | يحتاج تحقق |
| GMC Yukon / Tahoe | ✅ | مشمولة في قواعد أمريكية |
| Ford F-150 Raptor | ✅ | مشمولة |
| Mercedes G-Class | ✅ | Opticoat + FVD |

**الخلاصة:**
السيارات الأمريكية والعالمية الشائعة في الشرق الأوسط **موجودة** في معظم قواعد البيانات لأنها تُصنَّع وتُباع عالمياً. لكن السيارات الحصرية للأسواق الخليجية (مثل بعض موديلات نيسان باترول القديمة) قد تكون ناقصة.

---

## Part D — تحليل نموذج الترخيص

### كيف يمكن لـ Armolan الوصول للأنماط؟

```
الخيار 1: عبر المورد (White Label)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
تدفع للمورد (Platinum Cut / DigiCut / FVD)
تحصل على وصول لكامل قاعدة أنماطه
الأنماط مدمجة في البرنامج
التحديثات تلقائية
المخاطرة: lock-in كامل بالمورد

الخيار 2: عبر API (FVD)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
تستخدم FVD REST API
تجلب الأنماط عند الطلب
تبني واجهتك الخاصة
المخاطرة: lock-in بـ FVD + قاعدة أنماط أصغر

الخيار 3: مزود مستقل (AutoPatterns / EvoPatterns)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
تشتري الأنماط كملفات مستقلة
لا lock-in بمورد بعينه
تبني قاعدتك الخاصة تدريجياً
المخاطرة: تكلفة بناء وصيانة مستمرة
```

### مقارنة الخيارات لـ Armolan

| المعيار | White Label | API (FVD) | مستقل |
|---|:---:|:---:|:---:|
| سرعة الإطلاق | ✅ سريع | ⚠️ متوسط | ❌ بطيء |
| Lock-in Risk | 🔴 عالٍ | 🟡 متوسط | ✅ منخفض |
| التكلفة الأولية | ⚠️ متوسطة | ✅ منخفضة | ⚠️ متوسطة |
| التكلفة المستمرة | ⚠️ اشتراك | ✅ منخفضة | ⚠️ Per-pattern |
| حجم القاعدة | ✅ كبيرة | ⚠️ متوسطة | ⚠️ تتراكم |
| تغطية الشرق الأوسط | ⚠️ يحتاج تحقق | ⚠️ محدودة | ✅ مرنة |
| GDPR | ⚠️ يحتاج تحقق | ✅ جيد | ✅ ممتاز |

---

## Part E — التكاليف التقديرية

### نماذج التسعير في السوق

| المورد / النموذج | التكلفة |
|---|---|
| FVD اشتراك سنوي | ~$1,150 USD/سنة |
| SunTek TruCut | ~$300 + $50/شهر = ~$900/سنة |
| TintTek 20/20 | $295 + $139.95/شهر = ~$1,975/سنة |
| Platinum Cut Enterprise | ❓ يحتاج استفسار — يُقدَّر $500-$2,000/شهر |
| DigiCut Enterprise | ❓ يحتاج استفسار |
| AutoPatterns (per pattern) | $5-$30 / نمط |
| AutoPatterns (اشتراك) | يحتاج استفسار |

---

## Part F — المخاطر الرئيسية

### 1. خطر Lock-in (الأهم)
```
🔴 HIGH RISK
الأنماط ملك المورد — لا يمكن نقلها
إذا تعطلت العلاقة مع المورد:
  - الموزعون يفقدون الوصول للأنماط
  - يجب إعادة البناء من الصفر
  - تكلفة تحويل مرتفعة جداً

الحل:
✅ اختر مورداً بعقد واضح وطويل الأمد
✅ تفاوض على حق تصدير البيانات
✅ ابنِ خطة بديلة (مورد ثانوي)
```

### 2. خطر التغطية الجغرافية
```
🟡 MEDIUM RISK
معظم المزودين متمحورون حول أمريكا الشمالية
الشرق الأوسط وأوروبا تغطيتها غير مؤكدة

الحل:
✅ اسأل كل مورد مباشرة عن تغطية الشرق الأوسط
✅ اطلب قائمة بأنماط: Land Cruiser / Patrol / Camry
✅ قيّم القاعدة بناءً على سوق Armolan الفعلي
```

### 3. خطر التحديثات
```
🟡 MEDIUM RISK
الأنماط تحتاج تحديثاً مستمراً للسيارات الجديدة
إذا توقف المورد عن التحديث → المنصة تتقادم

الحل:
✅ تحقق من معدل التحديث الشهري (DigiCut = 30-50/شهر ✅)
✅ اشترط في العقد معدل تحديث أدنى
```

---

## Part G — التوصيات

### للسؤال عن كل مورد مرشح

أضف هذه الأسئلة لرسائل التواصل:

```
1. How many patterns do you have for Middle East vehicles?
   (specifically: Toyota Land Cruiser, Nissan Patrol, Toyota Camry, Lexus LX)

2. What is your geographic coverage breakdown?
   (% North America / Europe / Middle East / Asia)

3. How many new patterns are added monthly on average?

4. Who owns the intellectual property of the patterns?

5. If we end our partnership, can we export our usage data?
   (not the patterns themselves — just our operational data)

6. Do you have a Service Level Agreement (SLA) for pattern accuracy?

7. What happens to our access if your company is acquired or shuts down?
```

---

## ملخص تنفيذي — Phase 2

```
┌──────────────────────────────────────────────────────────────┐
│                  PHASE 2 — EXECUTIVE SUMMARY                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  الملكية: شركات البرامج تملك الأنماط — لا يمكن نقلها      │
│                                                              │
│  أكبر قواعد البيانات المكتشفة:                              │
│  🥇 Platinum Cut   350,000+ نمط (تغطية شاملة مُدَّعاة)    │
│  🥈 DigiCut        200,000+ نمط (أمريكا بشكل رئيسي)        │
│  🥉 TOPS DAS       140,000+ نمط (مستقل — مثير للاهتمام)    │
│     FVD            130,000+ نمط (أمريكا + أمريكا لاتينية)  │
│                                                              │
│  المزودون المستقلون الواعدون:                               │
│  AutoPatterns.art — يبيع أنماط فردية بدون lock-in          │
│  EvoPatterns.com  — مستقل + متعدد الأجهزة                  │
│                                                              │
│  المخاطر الرئيسية:                                         │
│  🔴 Lock-in: الأنماط لا تنتقل عند تغيير المورد            │
│  🟡 الشرق الأوسط: تغطية غير مؤكدة عند معظم المزودين        │
│                                                              │
│  الخطوة التالية:                                            │
│  سؤال مباشر للـ 3 موردين عن تغطية الشرق الأوسط            │
│  قبل اتخاذ القرار النهائي                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Sources

| المصدر | الرابط |
|---|---|
| DigiCut — New Patterns 2026 | [digicut.com/new-patterns](https://www.digicut.com/new-patterns/) |
| DigiCut — May 2026 | [digicut.com/may-2026](https://www.digicut.com/new-patterns/may-2026-new-ppf-and-window-tint-patterns/) |
| DigiCut — Jan 2026 | [digicut.com/january-2026](https://www.digicut.com/new-patterns/january-2026/) |
| DigiCut — Mar 2026 | [digicut.com/march-2026](https://www.digicut.com/new-patterns/march-2026/) |
| Platinum Cut | [platinumcut.com](https://platinumcut.com/) |
| FVD Patterns | [filmvinyldesigns.com/patterns](https://filmvinyldesigns.com/patterns) |
| FVD API | [filmvinyldesigns.com/patterns-api](https://filmvinyldesigns.com/patterns-api) |
| TOPS DAS | [topsfilm.com/data-assist-system](https://topsfilm.com/Tops/data_assist_system) |
| AutoPatterns | [autopatterns.art](https://autopatterns.art/) |
| EvoPatterns | [evopatterns.com](https://evopatterns.com/) |
| XCUT Patterns | [xcutpatterns.com](https://xcutpatterns.com/) |
| Opticoat Pattern DB | [opticoat.com/pages/patterns](https://opticoat.com/pages/patterns) |
| Sharpline Converting | [sharplinepro.com/patterns](https://sharplinepro.com/patterns) |
| Nissan Patrol Tint | [tintmankits.com/nissan-patrol](https://tintmankits.com/vehicle-tint/tint-nissan-patrol-2019/) |
| Toyota Land Cruiser PPF | [autopatterns.art/land-cruiser](https://autopatterns.art/pattern-shop/toyota/toyota-land-cruiser/) |
| 3M Pattern Marketplace | [patternmarketplace.3m.com](https://patternmarketplace.3m.com/) |

---

*Phase 2 Vehicle Database Analysis — Armolan Cutting Platform · June 11, 2026*
