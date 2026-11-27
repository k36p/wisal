# وِصال | تصميم قاعدة البيانات وعقد API الأولي

هذه الوثيقة مكملة لـ PROJECT_SPEC_AR.md. وهي عقد تأسيسي لتنسيق عمل Frontend وBackend، وتحتاج إلى تحديث عند اعتماد التفاصيل النهائية أو تغيير أي حقل.

## 1. قواعد عامة

- بادئة المسارات: /api/v1.
- البيانات JSON بترميز UTF-8.
- التواريخ بصيغة ISO 8601 وبتوقيت UTC.
- معرفات MongoDB ObjectId ترسل كسلاسل نصية.
- الإحداثيات GeoJSON بترتيب [longitude, latitude]، وليس latitude ثم longitude.
- الطلبات المحمية تستخدم Authorization: Bearer accessToken.
- القوائم تستخدم items وpagination أو Cursor متفقاً عليه.
- لا تُرسل الاستجابة أسراراً أو بيانات مصادقة أو معلومات خاصة بالمستخدمين.

**استجابة نجاح مقترحة:** success: true، data: object، meta: object اختياري.

**استجابة خطأ مقترحة:** success: false، error: { code, message, details }.

رموز الأخطاء المقترحة: UNAUTHENTICATED، FORBIDDEN، NOT_FOUND، VALIDATION_ERROR، RATE_LIMITED، CONFLICT، INTERNAL_ERROR.

## 2. مجموعات MongoDB

### users
الحقول: _id، displayName، email اختياري، phone اختياري، passwordHash، role، status، reputationScore، createdAt، updatedAt.

- role: user أو moderator أو admin.
- status: active أو suspended أو deleted.
- فهرس فريد جزئي على email وphone عند وجودهما.
- لا تحفظ كلمة المرور بصورتها الأصلية، ولا تعرض passwordHash في API.

### places
الحقول:
- _id، name، slug، description.
- category: cafe، coworking، community_center، library، mosque، school، university، training_center، other.
- location: GeoJSON Point، coordinates: [longitude, latitude].
- address: area، landmark، details.
- services: internet، electricity، charging، workspace (Boolean).
- liveStatus: electricity، internet، availableSeats، reportedAt، validUntil، confirmations.
- openingHours، contact، photos.
- moderation: status، reviewedBy، reviewedAt، reason.
- createdBy، createdAt، updatedAt.

حالات الخدمة الحية: available أو unavailable أو unknown. وحالة المراجعة: pending أو approved أو rejected أو hidden.

**مهم:** services تصف ما يقدمه المكان عادة، أما liveStatus فتعرض الحالة المبلغ عنها الآن. لا تخلط بينهما.

الفهارس:
- 2dsphere على location.
- فهرس مناسب على moderation.status وcategory وحقول الخدمات بحسب الاستعلامات الفعلية.

### place_status_reports
الحقول: _id، placeId، userId، electricity، internet، availableSeats، note، reportedAt، validUntil، moderationStatus.

- الكهرباء والإنترنت: available أو unavailable أو unknown أو null إذا لم يتضمن التقرير هذا الحقل.
- availableSeats عدد صحيح غير سالب أو null.
- كل تقرير يحفظ كسجل مستقل لتتبع التعارضات ومصدر التحديث.
- فهارس على placeId + reportedAt وعلى validUntil.
- لا تحذف التقارير فور انتهاء صلاحيتها إذا كانت هناك حاجة لمراجعة السجل؛ انتهاؤها يعني أنها لم تعد مصدراً للحالة الحالية.
- قيّد معدل التقارير لكل مستخدم ومكان.

### reviews
الحقول: _id، placeId، userId، rating، internetSpeed، quietness، electricityReliability، comment، moderationStatus، createdAt، updatedAt.

- جميع درجات التقييم أعداد صحيحة من 1 إلى 5.
- يمكن اعتماد فهرس فريد placeId + userId إذا كان المسموح تقييماً واحداً نشطاً لكل مستخدم في المكان.
- متوسط التقييم وعدده يحسبان من قاعدة البيانات، ولا يثق الخادم بقيم يرسلها العميل.

### favorites
الحقول: _id، userId، placeId، createdAt.
- فهرس فريد مركب userId + placeId لمنع التكرار.

### devices
الحقول: _id، userId، platform، pushToken، enabled، updatedAt.
- platform: android أو ios أو web.
- فهرس على userId وpushToken.
- تعامل مع انتهاء صلاحية رموز الإشعارات ولا تعرضها في API العام.

### notification_subscriptions
الحقول: _id، userId، location اختياري، radiusMeters، requiredServices، enabled، createdAt، updatedAt.
- requiredServices قائمة مثل internet وelectricity وcharging.
- لا تنشئ اشتراكاً جغرافياً دون موافقة صريحة.
- وفر تعطيل الاشتراك وحذفه، ولا تستخدم الموقع للتتبع المستمر.

### notifications
الحقول: _id، userId، type، placeId اختياري، title، body، readAt، createdAt.
- الأنواع: nearby_service_available أو place_update أو system.

### moderation_logs
الحقول: _id، actorId، targetType، targetId، action، reason، createdAt.
- targetType: place أو review أو status_report.
- action: approve أو reject أو hide أو restore.

## 3. أهم واجهات API

| الطريقة والمسار | الصلاحية | الغرض |
|---|---|---|
| POST /auth/register | عام | إنشاء حساب |
| POST /auth/login | عام | تسجيل الدخول |
| POST /auth/refresh | رمز تحديث صالح | إصدار رمز وصول جديد |
| POST /auth/logout | مستخدم | إنهاء الجلسة |
| GET /users/me | مستخدم | الملف الشخصي |
| PATCH /users/me | مستخدم | تعديل البيانات المسموحة |
| GET /places | عام | البحث الجغرافي والتصفية |
| GET /places/:placeId | عام | تفاصيل المكان |
| POST /places | مستخدم | اقتراح مكان بحالة pending |
| POST /places/:placeId/status-reports | مستخدم | إرسال تقرير حالة |
| GET /places/:placeId/status-reports | وفق السياسة | سجل تقارير مختصر |
| GET /places/:placeId/reviews | عام | تقييمات المكان |
| POST /places/:placeId/reviews | مستخدم | إضافة تقييم |
| PATCH /reviews/:reviewId | صاحب التقييم | تعديل التقييم |
| DELETE /reviews/:reviewId | صاحبه أو مشرف | حذف أو إخفاء التقييم |
| PUT /places/:placeId/favorite | مستخدم | إضافة للمفضلة بشكل idempotent |
| DELETE /places/:placeId/favorite | مستخدم | إزالة من المفضلة |
| GET /users/me/favorites | مستخدم | قائمة المفضلة |
| POST /devices | مستخدم | تسجيل جهاز للإشعارات |
| DELETE /devices/:deviceId | مستخدم | إلغاء تسجيل الجهاز |
| POST /notification-subscriptions | مستخدم | اشتراك تنبيه قريب |
| GET /notifications | مستخدم | قائمة الإشعارات |
| PATCH /notifications/:id/read | مستخدم | تحديد إشعار كمقروء |
| GET /admin/places/pending | مشرف أو مدير | أماكن تنتظر المراجعة |
| POST /admin/places/:id/approve | مشرف أو مدير | اعتماد مكان |
| POST /admin/places/:id/reject | مشرف أو مدير | رفض مع سبب |
| GET /admin/reports | مشرف أو مدير | البلاغات المعلقة |
| GET /health | عام محدود | فحص صحة الخدمة |

## 4. معاملات البحث الجغرافي

مثال استعلام:

GET /api/v1/places?longitude=34.45&latitude=31.50&radiusMeters=5000&service=internet&category=cafe&limit=20

المعاملات المحتملة:
- longitude وlatitude: مركز البحث.
- radiusMeters: النطاق، ضمن حد أقصى يفرضه الخادم.
- bounds: بديل للبحث داخل حدود نافذة الخريطة.
- category: نوع المكان.
- service: خدمة مطلوبة، ويمكن تكرارها وفق صيغة يثبتها الفريق.
- electricity وinternet: الحالة المطلوبة.
- limit وcursor: التصفح.

يجب توحيد الصيغة النهائية لهذه المعاملات وتوثيقها في OpenAPI أو وثيقة API. لا تظهر النتائج المعلقة أو المخفية في البحث العام.

## 5. نموذج استجابة المكان

مثال توضيحي، وليس بيانات حقيقية:

- id: PLACE_OBJECT_ID
- name: اسم المكان
- category: cafe
- location: GeoJSON Point coordinates [34.45, 31.50]
- distanceMeters: 850
- services: internet=true، electricity=true، charging=false، workspace=true
- liveStatus: electricity=available، internet=unknown، availableSeats=6، reportedAt=ISO_DATE، isStale=false، confirmations=2
- rating: average=4.3، count=18

الخادم هو من يحدد isStale وفق مدة الصلاحية. لا تترك للواجهة قرار تحويل حالة قديمة إلى متاحة.

## 6. الأحداث الفورية

اسم الحدث المقترح: place:status.updated

الحمولة تحتوي placeId وliveStatus (electricity، internet، availableSeats، reportedAt، isStale).

- لا تبث كل تحديث لكل العملاء؛ اشترك في المكان المفتوح أو نطاق الخريطة المناسب.
- أرسل أقل قدر من البيانات اللازمة.
- على العميل التعامل مع انقطاع الاتصال وإعادة الاتصال وتكرار الحدث.
- وفر polling خفيفاً كخيار احتياطي عند تعذر الاتصال الفوري.

## 7. منطق تنبيه المكان القريب

1. يستقبل الخادم تقريراً صالحاً ويعيد حساب الحالة.
2. يقارن الحالة السابقة بالجديدة؛ لا يرسل تنبيهاً لتقرير مكرر لا يغير الحالة.
3. يبحث عن اشتراكات مفعلة تطلب الخدمة التي أصبحت متاحة وتقع ضمن النطاق.
4. يمنع تكرار التنبيه للمكان والخدمة والمستخدم ضمن فترة تهدئة قابلة للضبط.
5. ينشئ إشعاراً داخلياً ثم يرسل Push إذا كان الجهاز مسجلاً والرمز صالحاً.
6. فشل مزود الإشعارات لا يلغي تحديث حالة المكان.

## 8. قواعد التحقق

- availableSeats عدد صحيح غير سالب أو null.
- درجات التقييم أعداد صحيحة من 1 إلى 5.
- الإحداثيات أرقام ضمن حدود خط العرض والطول.
- تحديد أطوال قصوى للنصوص ورفض الحقول غير المتوقعة.
- لا يقبل تقريراً لا يحتوي على أي حقل قابل للتحديث.
- لا تسمح للعميل بتحديد role أو moderation.status أو reputationScore.
- لا تعرض Stack Trace أو تفاصيل MongoDB للعميل.
- استخدم HTTP status codes بصورة متسقة ورسائل خطأ ثابتة.

## 9. فهارس مهمة كبداية

| المجموعة | الفهرس المقترح |
|---|---|
| users | فريد جزئي على email وphone عند وجودهما |
| places | location: 2dsphere |
| places | moderation.status + category |
| place_status_reports | placeId + reportedAt تنازلياً |
| place_status_reports | validUntil |
| reviews | placeId + userId إذا اعتمد تقييم واحد |
| favorites | userId + placeId فريد |
| devices | userId وpushToken |
| notification_subscriptions | userId وlocation: 2dsphere حسب الاستعلام |
| notifications | userId + createdAt تنازلياً |
| moderation_logs | targetType + targetId + createdAt |

قيسوا الاستعلامات الفعلية عبر explain() قبل إضافة فهارس كثيرة؛ كل فهرس يزيد كلفة الكتابة والتخزين.

## 10. تقسيم وحدات Backend

- config/: البيئة، MongoDB، ومزودو الخدمات.
- middleware/: auth، roles، validation، rate limit، errors.
- modules/auth/: routes، controller، service، validators.
- modules/users/
- modules/places/
- modules/status-reports/: حفظ التقرير وحساب الحالة الحالية.
- modules/reviews/
- modules/favorites/
- modules/notifications/: الاشتراكات والسجل وPush.
- modules/moderation/ وmodules/admin/.
- realtime/: أحداث Socket.IO والاشتراكات.
- providers/: الخرائط والإشعارات وتخزين الملفات.
- shared/: الأخطاء والثوابت والمساعدات.
- app.js لتركيب Express وserver.js لتشغيل HTTP وSocket.

داخل كل وحدة افصل routes عن controller وservice وvalidators، ويمكن إضافة repository عند الحاجة.

## 11. متغيرات البيئة

أسماء مقترحة داخل .env.example دون أي قيم سرية:

- NODE_ENV=development
- PORT=5000
- MONGODB_URI=
- JWT_ACCESS_SECRET=
- JWT_REFRESH_SECRET=
- CORS_ORIGINS=
- PUSH_PROVIDER_PROJECT_ID=
- PUSH_PROVIDER_CREDENTIALS=
- OBJECT_STORAGE_BUCKET=
- OBJECT_STORAGE_ACCESS_KEY=
- OBJECT_STORAGE_SECRET_KEY=

لا تضع أي قيمة سرية في GitHub. تُدار الأسرار من إعدادات بيئة التشغيل أو مدير أسرار مناسب.

## 12. اتفاق التكامل بين Frontend وBackend

قبل بدء الربط، ثبّتوا:
1. أسماء الحقول والحالات.
2. المسارات المحمية والأدوار المطلوبة.
3. Pagination وصيغة الأخطاء والتواريخ والإحداثيات.
4. سياسة انتهاء صلاحية الحالة وطريقة تمثيل isStale.
5. طريقة التحديث الفوري والبديل عند انقطاع Socket.
6. بيئة staging وبيانات اختبار.

**المبدأ:** عند تغيير عقد API، حدّثوا التوثيق والواجهة والاختبارات معاً، ولا تعتمدوا على تخمين أسماء الحقول.
