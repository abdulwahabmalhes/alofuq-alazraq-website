# مواصفات موقع شركة الأفق الأزرق — WordPress
## المنتج الرئيسي المميّز: Chitocal
> مرجع تصميمي كامل مستوحى من rightangled.com  
> كل قسم قابل للتعديل من لوحة تحكم WordPress (Gutenberg / ACF / Elementor)

---

## نبذة عن المشروع

- **الشركة**: الأفق الأزرق
- **النشاط**: شركة أدوية
- **المنتج الرئيسي**: Chitocal (يُعرض كمنتج Hero رئيسي في الصفحة الرئيسية)
- **باقي المنتجات**: أدوية أخرى تُعرض في صفحة المتجر العامة
- **الهدف**: موقع مماثل بالكامل لـ rightangled.com — نفس البنية، نفس السكشنات، نفس تجربة المستخدم، بتصميم عربي (RTL)

---

## 1. المتطلبات التقنية العامة

| العنصر | المطلوب |
|---|---|
| CMS | WordPress (آخر إصدار مستقر) |
| Page Builder | Elementor Pro **أو** Gutenberg + ACF Pro |
| Theme | Custom child theme أو Astra/GeneratePress |
| Plugin للحقول | Advanced Custom Fields (ACF) Pro |
| WooCommerce | مطلوب لعرض وبيع الأدوية |
| Cache | WP Rocket أو LiteSpeed Cache |
| SEO | Yoast SEO أو RankMath |
| الخطوط | Google Fonts أو Adobe Fonts |
| الألوان الأساسية | أبيض `#FFFFFF`، أزرق داكن `#0A2540`، أزرق فاتح `#2D7DD2`، رمادي فاتح `#F5F7FA`، رمادي نص `#4A4A4A` |
| اللغة الافتراضية | العربية (RTL) |
| Plugin للـ RTL | تفعيل RTL من WordPress إعدادات اللغة |

---

## 2. هيكل الموقع — صفحات مطلوبة

```
الرئيسية (Homepage)         ← Chitocal كمنتج Hero رئيسي
├── Chitocal (صفحة المنتج الرئيسي)
├── الأدوية / المتجر (جميع المنتجات)
├── قصص النجاح (Testimonials)
├── المدونة (Blog)
├── من نحن (About)
├── تواصل معنا (Contact)
├── تسجيل / تسجيل دخول
└── سياسات (خصوصية، شحن، إرجاع، شروط الاستخدام)
```

---

## 3. الهيدر (Header / Navigation)

### الوصف المرئي
شريط علوي ثابت (sticky) بخلفية بيضاء مع ظل خفيف عند التمرير.  
مثل rightangled.com تماماً: شعار في المنتصف، قائمة بسيطة، أيقونات على الجانب.

### العناصر
- **الشعار (Logo)**: شعار الأفق الأزرق — SVG أو PNG شفاف — نسختان: فاتحة وداكنة
- **القائمة الرئيسية**: روابط أفقية — Chitocal | الأدوية | قصص النجاح | المدونة | من نحن
- **أيقونة البحث**: تفتح شريط بحث عند الضغط
- **أيقونة الحساب**: تسجيل دخول / لوحة المستخدم
- **أيقونة السلة**: عدد المنتجات + رابط سلة WooCommerce
- **روابط سوشيال ميديا**: أيقونات صغيرة (Facebook, Instagram, YouTube, TikTok)
- **شريط إعلاني علوي**: نص قابل للتعديل — مثل "توصيل سريع لجميع المناطق ←"

### التعديل من الداشبورد
- **Appearance > Menus**: إضافة/حذف/ترتيب الروابط
- **ACF Options Page** (إعدادات الهيدر):
```
header_logo_light (Image)
header_logo_dark (Image)
header_announcement_text (Text)       ← نص الشريط العلوي
header_announcement_link (URL)
header_social_links (Repeater):
  - platform (Text)
  - url (URL)
  - icon (Image)
```

---

## 4. Hero Section (البانر الرئيسي) — Chitocal

### الوصف المرئي
مثل rightangled.com تماماً:
- صورة كبيرة عالية الجودة تملأ الشاشة كاملة (min-height: 90vh)
- الصورة: شخص أو منتج Chitocal بتصوير احترافي
- العنوان الرئيسي: نص كبير جريء (font-size: 48-64px) — مثال: **"Chitocal — صحتك أولاً"**
- النص الفرعي: وصف قصير للدواء (سطرين)
- زر CTA رئيسي: **"اطلب الآن"** — خلفية أزرق `#2D7DD2`، نص أبيض، border-radius: 30px
- نص صغير تحت الزر: "توصيل سريع لباب منزلك"
- شارات الثقة تظهر أسفل الصورة مباشرة

### محتوى قابل للتعديل (ACF Fields)
```
hero_title (Text)
hero_subtitle (Textarea)
hero_button_text (Text)
hero_button_link (URL)
hero_background_image (Image)
hero_badge_text (Text)           ← النص الصغير تحت الزر
```

---

## 5. Trust Indicators (شارات الثقة)

### الوصف المرئي
- شريط أفقي متحرك (Marquee/Slider) — مثل rightangled.com
- يحتوي على شارات + نصوص تتكرر بحركة بطيئة
- خلفية بيضاء أو رمادي فاتح

### المحتوى المقترح للأفق الأزرق
```
✓ مرخص من وزارة الصحة
✓ أدوية معتمدة رسمياً
✓ توصيل في نفس اليوم
✓ +10,000 عميل راضٍ
✓ متوفر 7 أيام في الأسبوع
```

### محتوى قابل للتعديل (ACF — Repeater)
```
trust_badges (Repeater):
  - badge_icon (Image)
  - badge_text (Text)
```

---

## 6. Value Propositions (لماذا الأفق الأزرق؟)

### الوصف المرئي
- 3 أعمدة متساوية (Desktop) / مكدسة (Mobile)
- كل عمود: أيقونة + عنوان + وصف
- بطاقات بيضاء مع ظل خفيف وحدود ناعمة

### المحتوى
| الأيقونة | العنوان | الوصف |
|---|---|---|
| ⚡ | سريع | توصيل في نفس اليوم أو اليوم التالي |
| 💰 | بأسعار منافسة | أدوية بأسعار تنافسية ومعقولة |
| ✅ | موثوق | أدوية معتمدة من جهات طبية رسمية |

### محتوى قابل للتعديل (ACF — Repeater)
```
value_props (Repeater):
  - icon (Image/SVG)
  - title (Text)
  - description (Textarea)
```

---

## 7. Chitocal Featured Section (قسم Chitocal المميّز)

### الوصف المرئي
هذا هو القسم الأهم في الصفحة الرئيسية — مثل قسم "Weight Loss Plans" في rightangled:
- عنوان ضخم: **"Chitocal"** مع صورة المنتج
- سعر البداية: **"يبدأ من ___ ريال"**
- وصف قصير للمنتج (3-4 أسطر)
- زر كبير: **"اعرف المزيد"** و **"اطلب الآن"**
- خلفية: أزرق فاتح جداً أو أبيض

### محتوى قابل للتعديل (ACF)
```
chitocal_title (Text)
chitocal_tagline (Text)
chitocal_description (Textarea)
chitocal_price_from (Text)
chitocal_image (Image)
chitocal_learn_more_link (URL)
chitocal_order_link (URL)
```

---

## 8. Testimonials Section (قصص النجاح)

### الوصف المرئي — مطابق لـ rightangled.com

#### القسم الأول: عنوان القسم
- عنوان ضخم: **"نجاحكم، فخرنا"**
- نص فرعي: "عملاء حقيقيون. نتائج حقيقية."

#### القسم الثاني: شبكة فيديوهات/صور
- Grid أفقي قابل للتمرير (Horizontal Scroll Carousel)
- 4-6 بطاقات على الديسكتوب
- كل بطاقة: صورة الشخص أو صورة before/after + زر تشغيل (▶)
- عند الضغط: يفتح Lightbox بالفيديو أو الصورة الكاملة

#### القسم الثالث: قصة مميزة كبيرة
- تخطيط: صورة كبيرة (يسار) + نص (يمين)
- عنوان القصة + مقتطف نصي + زر "اقرأ القصة كاملة"
- قصة ثانية بالعكس: نص (يسار) + صورة (يمين)

### محتوى قابل للتعديل (ACF — Repeater)
```
testimonials (Repeater):
  - person_name (Text)
  - person_photo (Image)
  - video_url (URL — YouTube/Vimeo)
  - short_description (Textarea)
  - result_text (Text)          ← مثال: "خسر 10 كيلو"

featured_stories (Repeater):
  - story_name (Text)
  - story_title (Text)
  - story_excerpt (Textarea)
  - story_image (Image)
  - story_full_link (URL)
  - layout_direction (Select: image-left / image-right)
```

### Plugin للـ Lightbox
- FooBox Free أو Elementor Lightbox

---

## 9. How It Works (كيف تطلب دواءك)

### الوصف المرئي
- 4 خطوات مرقّمة في صف أفقي
- رقم دائري ملوّن (أزرق) + عنوان + وصف
- خط رابط بين الخطوات
- خلفية رمادي فاتح أو أزرق داكن

### المحتوى المقترح
```
1️⃣  ابحث عن دوائك      ← اكتب اسم الدواء في البحث
2️⃣  أضفه للسلة         ← اختر الكمية والحجم
3️⃣  أكمل الطلب          ← ادفع بأمان
4️⃣  استقبله في منزلك   ← توصيل سريع ومضمون
```

### محتوى قابل للتعديل (ACF — Repeater)
```
steps (Repeater):
  - step_number (Number)
  - step_title (Text)
  - step_description (Textarea)
  - step_icon (Image)
```

---

## 10. Stats Section (أرقام وإحصاءات)

### الوصف المرئي
- خلفية أزرق داكن `#0A2540`
- 3-4 أرقام كبيرة بيضاء مع Counter Animation عند Scroll
- مثال: "+10,000 عميل" | "99% أدوية أصلية" | "توصيل خلال 24 ساعة"

### محتوى قابل للتعديل (ACF — Repeater)
```
stats (Repeater):
  - stat_number (Text)
  - stat_label (Text)
```

---

## 11. Newsletter Section (اشترك في نشرتنا)

### الوصف المرئي
- خلفية أزرق فاتح أو رمادي
- عنوان + وصف + حقل بريد + زر "اشترك"

### التعديل من الداشبورد
- Plugin: Mailchimp for WordPress أو Brevo
```
newsletter_title (Text)
newsletter_description (Textarea)
newsletter_button_text (Text)
```

---

## 12. Footer (الذيل)

### الوصف المرئي
مطابق لـ rightangled.com:
- خلفية أزرق داكن `#0A2540`، نص أبيض وفضي
- 4 أعمدة

| العمود 1 | العمود 2 | العمود 3 | العمود 4 |
|---|---|---|---|
| الشعار + وصف + سوشيال | روابط الشركة | روابط المعلومات | تواصل + اشتراك |

**العمود 1 — الأفق الأزرق**
- شعار أبيض
- جملة وصفية: "شركة الأفق الأزرق للأدوية — جودة وثقة"
- أيقونات سوشيال ميديا

**العمود 2 — الشركة**
- من نحن | وظائف | تواصل معنا | الشركاء

**العمود 3 — معلومات**
- Chitocal | الأدوية | المدونة | قصص النجاح

**العمود 4 — تواصل**
- رقم الهاتف (قابل للنقر)
- البريد الإلكتروني
- حقل اشتراك البريدي

**الشريط الأسفل**
- نص حقوق الملكية
- روابط: سياسة الخصوصية | الشروط | الشحن | الإرجاع
- أيقونات الدفع: Visa, Mastercard, Apple Pay, Google Pay, Mada, STCPay

### التعديل من الداشبورد
- **Appearance > Menus**: قوائم الـ Footer
- **ACF Options Page** (Footer):
```
footer_logo (Image)
footer_description (Textarea)
footer_phone (Text)
footer_email (Email)
footer_copyright (Text)
footer_social_links (Repeater)
footer_payment_icons (Gallery)
```

---

## 13. صفحة Chitocal (المنتج الرئيسي)

### الأقسام
1. **Hero صغير**: صورة المنتج + عنوان + سعر + زر "اطلب الآن"
2. **وصف تفصيلي**: ما هو Chitocal؟ فوائده؟ كيف يستخدم؟
3. **مكونات الدواء**: قائمة أو بطاقات بالمكونات
4. **تحذيرات وتعليمات**: Accordion قابل للطي
5. **الأسئلة الشائعة (FAQ)**: Accordion
6. **آراء العملاء**: تقييمات نجوم + تعليقات
7. **أدوية ذات صلة**: Grid من 3-4 منتجات أخرى

### التعديل من الداشبورد
- **WooCommerce > Products**: تعديل سعر، صور، وصف Chitocal
- ACF Fields إضافية للمنتج:
```
product_ingredients (Repeater)
product_warnings (Textarea)
product_usage_instructions (Textarea)
product_video_url (URL)
```

---

## 14. صفحة الأدوية / المتجر

### الوصف المرئي
- WooCommerce Shop Archive
- فلتر جانبي: حسب التصنيف، السعر، الاسم
- Grid: 3 أعمدة (Desktop) / 2 (Tablet) / 1 (Mobile)
- كل بطاقة: صورة + اسم الدواء + سعر + زر "إضافة للسلة"
- Chitocal يظهر أولاً (Pinned/Featured)

---

## 15. Custom Post Types المطلوبة

```
1. Testimonials (قصص النجاح)
   Fields: person_name, photo, video_url, description, result, product

2. FAQ (أسئلة شائعة)
   Fields: question, answer, product_category

3. Team Members (فريق العمل) — اختياري
   Fields: name, title, photo, bio
```

---

## 16. ACF Options Page — إعدادات الموقع الكاملة

```
[إعدادات الهيدر]
- header_logo_light (Image)
- header_logo_dark (Image)
- header_announcement_text (Text)
- header_announcement_link (URL)
- header_phone (Text)

[إعدادات الفوتر]
- footer_logo (Image)
- footer_description (Textarea)
- footer_phone (Text)
- footer_email (Email)
- footer_copyright (Text)
- social_links (Repeater)
- payment_icons (Gallery)

[الصفحة الرئيسية — إظهار/إخفاء السكشنات]
- show_stats_section (True/False)
- show_newsletter_section (True/False)
- show_how_it_works_section (True/False)
- show_blog_section (True/False)

[الإعدادات العامة]
- google_analytics_id (Text)
- facebook_pixel_id (Text)
- whatsapp_number (Text)        ← زر واتساب عائم في كل الصفحات
- whatsapp_message (Text)       ← الرسالة الافتراضية
```

---

## 17. الـ Plugins الموصى بها

| الغرض | Plugin |
|---|---|
| Page Builder | Elementor Pro |
| Custom Fields | ACF Pro |
| متجر الأدوية | WooCommerce |
| نماذج | Gravity Forms أو WPForms Pro |
| Cache | WP Rocket |
| SEO | RankMath Pro |
| Email Marketing | Mailchimp for WP |
| Lightbox للفيديو | FooBox أو Elementor Lightbox |
| واتساب عائم | WP Social Chat |
| GDPR/Cookies | CookieYes |
| Security | Wordfence |
| Backup | UpdraftPlus |

---

## 18. ملاحظات RTL والعربية

- تفعيل RTL: Settings > General > Site Language = Arabic
- كل flexbox و grid يعمل مع `direction: rtl`
- الأسهم الاتجاهية تُعكس في RTL
- اختبار على: Chrome, Safari, Firefox — Desktop + Mobile (iOS/Android)
- الخط المقترح: **Tajawal** أو **Cairo** (Google Fonts — عربي احترافي)

---

## 19. ملاحظات الأداء

- جميع الصور بصيغة **WebP** مع fallback JPG
- **Lazy Loading** على كل الصور والفيديوهات
- فيديوهات Testimonials: Thumbnail فقط — الفيديو يُحمّل عند الضغط
- **Schema Markup**: Pharmacy, Product, FAQPage
- **SSL** (HTTPS) إلزامي

---

## 20. ملخص التعديل من الداشبورد

```
WordPress Admin
│
├── Pages > الرئيسية > Edit (Elementor)
│   └── تعديل مرئي لكل سكشن
│
├── ACF > Options > إعدادات الموقع
│   ├── هيدر (شعار، إعلان، روابط سوشيال)
│   ├── فوتر (رقم، إيميل، حقوق، دفع)
│   └── عام (Analytics, WhatsApp)
│
├── WooCommerce
│   ├── Products > Chitocal (سعر، صور، وصف)
│   ├── Products > باقي الأدوية
│   └── Product Categories
│
├── Testimonials (CPT)
│   └── إضافة / تعديل / حذف قصص النجاح
│
├── FAQ (CPT)
│   └── إضافة / تعديل الأسئلة الشائعة
│
└── Appearance > Menus
    ├── القائمة الرئيسية (Header)
    └── قوائم الـ Footer
```

---

## 21. مراحل التطوير

| المرحلة | المحتوى | المدة المقدرة |
|---|---|---|
| 1 | WordPress + Theme + Plugins | 1-2 يوم |
| 2 | Header + Footer + ACF Options | 1-2 يوم |
| 3 | الصفحة الرئيسية (كل السكشنات) | 3-4 أيام |
| 4 | صفحة Chitocal + صفحة المتجر | 2-3 أيام |
| 5 | Custom Post Types (Testimonials, FAQ) | 1-2 يوم |
| 6 | صفحات ثانوية (About, Contact, Blog) | 1-2 يوم |
| 7 | RTL + Mobile + Optimization | 2 يوم |
| 8 | اختبار شامل + تسليم | 1 يوم |
| **المجموع** | | **~12-18 يوم عمل** |

---

*هذا الملف يمثل المواصفات الكاملة لموقع شركة الأفق الأزرق على WordPress.  
التصميم المرجعي: rightangled.com — نفس البنية والسكشنات مع تخصيص كامل للهوية والمحتوى.*
