<div dir="rtl" style="text-align: right;">

# ديفوهات (`Defect-Products`)

![version](https://img.shields.io/badge/version-v1.0.0-blue)

**بتعمل إيه:** الموظف بيسجّل قطعة فيها عيب → بتتخصم 1 من مخزون شوبيفاي (`available`)، وبتتحط في **مخزن رقمي** (سجل بكل التفاصيل + صور اختيارية). القطعة القابلة للإصلاح لما تتصلّح بترجع للستوك +1، وغير القابلة بتفضل سجل. + تاب سجل العمليات.
**مين بيستخدمها:** المخزن (كل موظف)
**الإصدار:** Worker `v1.4.0`

> 🔴 **الريبو ده Worker فقط.** الواجهة صفحة جوّه هب المخزن (`Warehouse-Operations-Center`) باسم `Defect-Products.html` (قاعدة `constants` §5.2) — سابقة `Bosta-Orders-Shipped-Scanner`.

## الروابط

```
الواجهة    : https://ecommoda-dev.github.io/Warehouse-Operations-Center/Defect-Products.html   ← صيغة مشتقة من القاعدة، اتأكد إنها منشورة قبل ما تحطها في أي توثيق
الـ Worker : https://defect-products-worker.ecommoda-dev.workers.dev
اسم الـ Worker في الداشبورد: defect-products-worker     ← لازم يطابق name في wrangler.toml
```

## الـ Endpoints

القياسية: `check_employee` · `register_pin` · `verify_employee` · `log_logout` · `get_employees` · `get_logs` · `get_logs_count` · `get_logs_export` · `get_config` · `diag`.
> الهب مابينادش `check_employee`/`register_pin`/`verify_employee`/`log_logout` (الدخول في Worker الهب) — موجودين بالنص حسب `worker-builder` القاعدة ٣.

| `?action=` | طريقة | بيعمل إيه |
|---|---|---|
| `list_skus` | GET | بحث بالـ SKU/الاسم/الباركود (الموقوف مستبعد) + الرصيد المتاح |
| `lookup_barcode` | GET | بحث بالباركود (مطابقة تامة) |
| `get_defect_types` | GET | قايمة أنواع العيب |
| `add_defect_type` | POST | نوع جديد (اسم موحّد ضد التكرار — موجود = `already`) |
| `register_defect` | POST | تسجيل + خصم 1. الرصيد 0 → `needs_decision`؛ `stockMode:'skip'` = تسجيل بدون خصم |
| `set_status` | POST | `repaired` (+1 للستوك) · `unrepairable` · `awaiting_repair` |
| `cancel_defect` | POST | إلغاء تسجيل (+1 للستوك لو كان اتخصم) |
| `add_defect_image` | POST multipart | صورة (JPEG/PNG/WebP، ≤15MB، ≤10 للقطعة) → R2 ثم D1 |
| `delete_defect_image` | POST | مسح صورة (قبل الإصلاح بس) |
| `get_defect_images` | GET | بيانات صور قطعة (مش الملفات) |
| `get_image` | GET | الصورة نفسها stream (بهيدر `Authorization` — `<img src>` مباشر مايشتغلش) |
| `get_defects` · `get_defects_count` · `get_defects_export` | GET | المخزن الرقمي: فلترة/ترتيب/pagination من السيرفر + تصدير بـ `cap`/`total`/`truncated` |
| `get_status_counts` | GET | عدّادات الحالات + «بدون خصم» + «يحتاج مراجعة» |

**عقد الرد:** نتيجة أي عملية = HTTP 200 و`{ ok:true, status, message, ... }` والواجهة بتتفرّع على `status`:
`success` · `warning` · `error` · `rejected` · `already` (constants §12) + `needs_decision` (الرصيد 0 — مفيش كتابة اتعملت). مدخل ناقص/غلط = 400.

## D1

```
tool  : defect_products
type  : registered · status_changed · repaired · cancelled · image_added · image_deleted · defect_type_added · rejected · login · logout
```

جداول الأداة (في `ecommoda-dev-logs`، اتعملت 02-11-2026):

| الجدول | الغرض |
|---|---|
| `defects` | صف لكل قطعة. `request_id` فريد (حماية الضغطة المكررة). `deduct_state` (`pending`/`done`/`skipped`/`unconfirmed`) · `restock_state` (`none`/`pending`/`done`/`unconfirmed`) · `pending_op` (`repair`/`cancel`) |
| `defect_types` | أنواع العيب. `name_key` فريد (الاسم بعد توحيد الألف والتشكيل والمسافات) |
| `defect_images` | `defect_id` + `r2_key` فريد + الحجم والنوع. **الملف نفسه في R2** |

الحالات (`status`): `awaiting_repair` → `repaired` (نهائي) · `unrepairable` ↔ `awaiting_repair` · `cancelled`. القيم بتتحقق في الـ Worker (مفيش CHECK في D1 عشان نقدر نزوّد «تم التخلص منها» بدون تعديل الجدول).

## المخزون — القواعد

- **كل عملية مخزون = `inventoryAdjustQuantities` بـ `delta` نسبي + `changeFromQuantity` + `@idempotent(key: "<requestId>:<deduct|restock|cancel>:<changeFrom>")`** (من Worker v1.2.0 — `changeFromQuantity` و`@idempotent` **إلزاميين من 2026-04**؛ غياب `changeFromQuantity` = `INVALID_FIELD_ARGUMENTS` ومفيش كتابة). المفتاح ثابت لنفس العملية → إعادتها بتدّي نتيجة شوبيفاي الأصلية ومش بتتنفّذ تاني.
- 🔴 **`changeFromQuantity` = available على شوبيفاي قبل الكتابة** (graphql-helper §1B-ب): الخصم = `available_before` (اتقرا من `fetchVariant` قبل إدخال الصف) · الرجوع للستوك = قراءة حيّة (`readAvailable`) وقت الـ claim. **الإعادة لازم تبعت نفس القيمة** — الخصم من `defects.available_before`، والرجوع للستوك من `extra.changeFrom` في صف السجل `warning` بتاع المحاولة المعلّقة (مفيش عمود له في `defects` → مفيش migration). مفيش صف سجل = الإعادة **بتترفض** (مراجعة يدوية) بدل كتابة عمياء.
- 🔴 **STALE بيتفحص قبل المفتاح:** إعادة بعد رد ضايع بترجع `CHANGE_FROM_QUANTITY_STALE` حتى لو الأولى نجحت → الـ Worker بيقرا available: = `changeFrom ± 1` في إعادة = نجاح (`confirmedByRead` في `extra`). أول محاولة: ≠ المتوقع = `rejected` (مفيش أثر) · = المتوقع = `unknown` (مانقدرش نفرّق retry داخلي من بيعة في نفس اللحظة). أي تعارض في إعادة = `unknown` ومفيش كتابة تانية.
- 🔴 **`IDEMPOTENCY_CONCURRENT_REQUEST`** (نفس المفتاح لسه شغّال) = نفس قراءة STALE: في إعادة + = المتوقع → نجاح، غير كده **`unknown`** («النتيجة مش معروفة» — الصف `unconfirmed` والإعادة بنفس المفتاح) — عمره ما بيبقى `rejected`. **`IDEMPOTENCY_PREVIOUS_ATTEMPT_FAILED`** → `rejected` برسالة صريحة (مفيش كتابة).
- 🟠 **فحوصات ما قبل الكتابة** (`available_before` = null · مفتاح غير صالح · `LOCATION_ID`) مابتنادييش شوبيفاي أصلًا: أول محاولة = `rejected` (الصف بيتمسح)، إعادة = `unknown` + «راجع تاريخ المخزون» (المحاولة الأولى ممكن تكون كتبت).
- 🟡 **عمليات اتسابت غير مؤكدة من Worker v1.1.0** (قبل `changeFromQuantity`): الخصم بيتعاد عادي (`available_before` كان بيتسجّل في D1 قبل v1.2.0 كمان، والمفتاح الجديد فيه القيمة دي — الـ CAS بيمنع الخصم المزدوج)، لكن **الرجوع للستوك** (اتصلحت/إلغاء) صف سجله `warning` مافيهوش `extra.changeFrom` → الإعادة **بتترفض ومراجعة يدوية** من تاريخ المخزون في شوبيفاي (المرجع `Defect/<id>`)، مفيش كتابة. بعد 30 دقيقة كل المعلّق بيروح مراجعة يدوية أصلًا.
- الأسباب: `damaged` (خصم) · `restock` (اتصلحت) · `correction` (إلغاء). `referenceDocumentUri = gid://Defect-Products/Defect/<id>` (بيظهر في تاريخ المخزون).
- نتيجة النداء تلات حالات مش اتنين: **نجح ومتأكدين** · **رفض صريح** (مفيش أثر — الصف بيتمسح في أول تسجيل) · **معرفناش** (`unconfirmed` → warning؛ الإعادة بنفس المفتاح آمنة خلال 30 دقيقة، وبعدها مراجعة يدوية).
- 🔴 **التسجيل بدون خصم** (الرصيد 0، بقرار الموظف) → `deduct_state='skipped'`: «اتصلحت» و«إلغاء» **مايضيفوش** للستوك (ما اتخصمش أصلًا). و`skip` مقبول بس لو الرصيد < 1.
- الخصم من `available` زي أداة الجرد؛ القطعة بتتنقل فعليًا لغرفة ديفوهات منفصلة فمش داخلة في جرد الرفوف.
- كمية الخصم **1 دايمًا** (زوج واحد) — «اليمين/اليسار/الفردتين» تصنيف بس.

## المضبوط فعليًا في الداشبورد

> اللي **لازم يتظبط** (مش حالة محققة — أحمد بيعمله بعد اكتمال الريبو):

```
Bindings : DB → ecommoda-dev-logs · IMAGES → defect-products-images (R2)   ← من wrangler.toml
Secrets  : WORKER_SECRET (= قيمة مجموعة warehouse_ops) · CLIENT_ID · CLIENT_SECRET   → ثم Promote
Vars     : SHOP_DOMAIN · LOCATION_ID   ← من [vars] في wrangler.toml
Build watch paths : index.js + wrangler.toml   ← chip لكل ملف في سطر منفصل
```

الـ bucket `defect-products-images` (private) اتعمل 02-11-2026 **قبل** الـ binding (ترتيب إلزامي). موقعه الافتراضي ENAM بينما D1 في فرانكفورت.

## الصور (R2)

- اسم الملف يتولّد من السيرفر: `defects/YYYY/MM/<uuid>.<ext>` — مش اسم الملف المرفوع.
- النوع من **أول بايتات الملف** مش `Content-Type`. SVG ممنوع. HEIC/AVIF مرفوضين برسالة واضحة.
- الترتيب: `R2.put` ← `D1 insert` ← لو D1 فشل `R2.delete` ← لو المسح فشل `warning` فيه المفتاح اليتيم.
- العرض: stream من R2 + `X-Content-Type-Options: nosniff` + `Cache-Control: private` + `ETag`/304 + CSP `sandbox`.
- مفيش مسح صور بعد «اتصلحت» أو «إلغاء». حذف الصف نفسه من D1 مش مدعوم (إلغاء بدل حذف).

## CORS

`ALLOWED_ORIGINS` صارمة (`https://ecommoda-dev.github.io`) — لأن الأداة **بتكتب مخزون**. الـ preflight بيسمح بـ `Authorization` و`Content-Type` (multipart).

## فخاخ الأداة دي

- **ترقية API لـ `2026-04`+**: الميوتيشن بتتطلب `@idempotent` **و`changeFromQuantity`** — الأداة كانت جاهزة للأول بس، والتاني اتضاف في v1.2.0 (قبلها كل خصم/رجوع للستوك كان هيفشل على 2026-04+).
- `LOCATION_ID` ناقص أو غلط = الرصيد يرجع `null` والتسجيل يتوقف (`hasLevel`) — `?action=diag` بيتحقق منه.
- عملية مخزون معلّقة (`pending`/`unconfirmed`) على قطعة بتمنع أي عملية مخزون تانية عليها (مفيش تعارض بين اتصلحت وإلغاء).
- `request_id` مصدره الواجهة (UUID لكل ضغطة «تسجيل»). الواجهة **لازم** تعيد استخدامه عند «إعادة المحاولة» ومايتولّدش جديد.
- `get_image` محتاج هيدر `Authorization` → الواجهة بتعمل `fetch` وتحوّل الرد لـ `blob` (+ `revokeObjectURL` عند الإغلاق). الدالتين `apiUpload`/`apiGetBlob` بتتضافوا لنواة الهب (`shared/core.js`) في **الهبّين** (التوأم).
- `UNKNOWN_OUTCOME_RE` في `index.js` مربوطة برسايل `shopifyGQL` — لو اتغيّر نص رسالة هناك، تصنيف «معرفناش» بيتأثر.

## الفحص

```bash
node check-log-values.mjs        # قيم اللوج (exit 0 قبل أي تسليم)
node docs/worker-check.mjs       # 57 اختبار سلوكي محلي (D1/R2/شوبيفاي مزيّفين — بيحاكي changeFromQuantity/STALE/CONCURRENT/PREVIOUS_ATTEMPT_FAILED) — exit 0
```

> ✅ من 28-12-2026 `check-log-values.mjs` هو النسخة القانونية `CHECK_VERSION = 'v3.2'` (exit 0).

## بصمة المهارات

| المهارة | الإصدار وقت آخر تعديل |
|---|---|
| ecommoda-worker-builder | v4.6.1 |
| ecommoda-html-builder | **v10.7.0** (الواجهة في هب المخزن — `Defect-Products.html` · هب v1.119.0 · 28-12-2026: الجدولين على `EcoTable` `mode:'server'`) |
| ecommoda-constants | v6.5.0 (§1 API Version فقط — باقي البنود ماتراجعتش) |
| shopify-graphql-helper | v3.4.0 (§1B-ب/ج — بنود 2026-10 فقط: `changeFromQuantity` · STALE — باقي البنود ماتراجعتش) |

آخر مطابقة: 28-12-2026 · `index.js` v1.4.0 (Shopify Admin API `2026-10`)
✅ الواجهة اتبنت (`Defect-Products.html` في هب المخزن v1.70.0 + `apiUpload`/`apiGetBlob` في `core.js` الهبّين) — الفحص: صفحة 107 بند · api-layer 16 بند.
🔴 معلّقة: إنشاء الـ Worker `defect-products-worker` + `WORKER_SECRET` (= `warehouse_ops`) + `CLIENT_ID`/`CLIENT_SECRET` + Promote + Build watch paths (أحمد — في الآخر) · تسجيل الأداة في `ecommoda-constants` (فهرس tool→ريبو + عضو `warehouse_ops` رقم ١١ + الـ bucket/binding + قيم اللوج) — `SKILLS-UPDATE-PACK.md` · الاختبار الحي على SKU تجريبي بعد إنشاء الـ Worker.

## مسائل مفتوحة

- 🟡 **`ProductVariant.barcode` deprecated** (على 2026-10 بيرجّع أول باركود بس) — لسه في `VARIANT_FIELDS` و`normalizeVariant` وفلتر المطابقة التامة في `lookupBarcode` (`n.barcode === barcode`): متغيّر بأكتر من باركود، مسح غير الأول بيلاقيه بحث شوبيفاي وبعدين الفلتر بيشيله. الهجرة لـ `barcodes(first: 20) { nodes { type value } }` (graphql-helper §1B-د) لما الأداة تتفتح.
- ⚠️ **ما اتجرّبش حي على 2026-10** — مطلوب: تسجيل + خصم · اتصلحت (+1) · إلغاء (+1) · رد ضايع ثم إعادة = مرة واحدة · رصيد اتغيّر بين القراءة والكتابة → مفيش كتابة.

- موقع الـ bucket ENAM (الافتراضي) بينما D1 في FRA — لو اتضح بطء في عرض الصور يتعاد إنشاء الـ bucket (لسه فاضي) بـ location hint أوروبي.
- مسح الصور اليتيمة وتقرير المساحة (`reconcile_images` / `get_storage_stats` من الملف الأصلي) مؤجّلين — مش في v1.0.0.
- `resolve_unconfirmed` (حسم يدوي لعملية مخزون عدّت نافذة الـ 30 دقيقة) مؤجّل — الحالة نادرة بفضل `@idempotent`؛ حاليًا بتظهر «يحتاج مراجعة» في `get_status_counts`.

آخر تحديث: 28-12-2026 — Worker v1.4.0: مواءمة worker-builder v4.6.1 — سطرين شوبيفاي في diag (التطبيق + API version المطلوب/الفعلي من ثابت واحد) + الرصيد والتكلفة كسطور معلومة + التشيك v3.2 (صفر تغيير في منطق المخزون)

</div>
