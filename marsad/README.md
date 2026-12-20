# مَرصد — روابط وأخبار يشاركها الناس

منصة عربية أصلية (واحدة من 30 منصة) — **Eng Amer Karim · AK125**.
الصفحة الحية: https://sp-marsad-ak.vercel.app/

## التشغيل
ملف واحد static، مفيش build:
```bash
python3 -m http.server 8080     # وبعدين افتح http://localhost:8080
```
أو ارفع `index.html` على أي هوست static (Vercel / GitHub Pages).

## متغيرات البيئة / الإعداد
مفيش متغيرات بيئة — الإعداد جوّه `index.html` في أول الـ`<script>`:
```js
const API = "https://unvlvlwsoxzueycbmqfa.supabase.co/rest/v1";   // عنوان Supabase REST
const KEY = "sb_publishable_QNr1PuyRoZLBF580v5--_g_a-wVki-z";   // المفتاح العام (publishable)
```
المفتاح ده public بطبيعته؛ الحماية الحقيقية في سياسات RLS على السيرفر (شوف «الصلاحيات» تحت).

## هيكل الملفات
```
marsad/
├── index.html    # الصفحة كاملة: CSS + JS + صفحة التوثيق
├── README.md     # الملف ده
└── CHANGELOG.md  # سجل التغييرات
```

## الدوال الأساسية (جوه index.html)
| الدالة | وظيفتها |
|---|---|
| `rpc(fn, body)` | نداء دوال السيرفر `sp_signup` / `sp_login` |
| `sel(q)` | قراءة من جدول عبر PostgREST |
| `ins(t, row)` | إضافة صف |
| `del(q)` | حذف صف (لايك/متابعة) |
| `passFor(handle, pw)` | SHA-256 للمنصة+الاسم+كلمة السر قبل الإرسال |
| `createPost(body)` | نشر مع تحقق وحدود ومعدل |
| `toggleLike(id)` / `addComment(id, body)` / `toggleFollow(handle)` | التفاعل |
| `sendMessage(body)` | رسايل الغرف (منصات المحادثة) |
| `render()` / `docsView()` | عرض الواجهة / صفحة التوثيق |
| `__selfTest()` / `__edgeTest()` | اختبارات داخل المتصفح |

## نموذج البيانات
جداول مشتركة في Supabase، مفصولة بعمود `platform = 'marsad'`:
`sp_users`, `sp_secrets` (بصمات كلمات السر — مقفول), `sp_posts`, `sp_likes`, `sp_comments`, `sp_follows`, `sp_messages`.

## الصلاحيات والحدود
- قراءة عامة للمحتوى، وإدخال للمستخدم المجهول (anon). `sp_secrets` بدون أي policy.
- اسم المستخدم 3-20 (a-z 0-9 _)، كلمة السر 4-64، بوست 500 حرف، تعليق 300، رسالة 1000.
- معدل: بوست كل 5 ثواني، و20 بوست/ساعة لكل مستخدم.

## تغييرات
شوف [CHANGELOG.md](CHANGELOG.md).
