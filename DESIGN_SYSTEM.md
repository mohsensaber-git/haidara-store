# Architecture Document — متجر حيدرة (Haidara Store)

> المرجع الهندسي الرسمي للمشروع قبل أي تعديل أو تطوير مستقبلي.

## 1. التقنيات المستخدمة (Tech Stack)
- **الواجهة (Frontend):** HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript (ES6+)
- **التصميم والخطوط:** IBM Plex Sans Arabic + Inter + CSS Variables (`Light / Dark Mode`)
- **الأيقونات والرسوم البيانية:** Lucide Icons + FontAwesome 6.5.1 + Chart.js 4.4.1
- **قاعدة البيانات (Backend / Storage):** Firebase Realtime Database (REST API `JSON`) + `localStorage` للكاش والعمل السريع
- **الأمان:** تشفير كلمات المرور بـ `SHA-256` + Rate Limiting لمنع التخمين + جلسات بصلاحية 30 يوماً

## 2. هيكل البيانات (Data Schema)
كل البيانات محفوظة في كائن `state` واحد متزامن مع `Firebase`:

```json
{
  "settings": { "boxCost": 35, "noonPct": 30, "catalog": [] },
  "users": [{ "id", "name", "email", "passwordHash", "role", "status", "assignedWarehouse" }],
  "watches": [{ "id", "code", "model", "shipment", "cost", "sellPrice", "packaging", "status", "warehouse", "partnerId", "notes", "createdAt", "soldAt", "salePrice", "saleFee" }],
  "expenses": [{ "id", "title", "amount", "createdAt" }],
  "invoices": [{ "id", "number", "amount", "qty", "brand", "shipment", "codes", "from", "to", "date", "notes", "createdBy", "createdAt" }],
  "auditLog": [{ "id", "user", "role", "action", "details", "ts" }],
  "errorLog": [{ "id", "user", "msg", "src", "ts" }]
}
```

## 3. الأدوار والصلاحيات (RBAC)
- **owner (المالك):** تحكم كامل في كل التبويبات، الإعدادات، قبول/حذف المستخدمين، تحديد مخزن كل مشغل، وسجل الحركات (`auditLog`).
- **partner (الشريك):** يرى منتجاته فقط، لوحة التحكم، الحسابات والأرباح، التقرير الشهري الصافي، والفواتير.
- **operator (المشغل / المخزن):** يرى المخزن المحدد له فقط (`مخزن محمود` / `مخزن محسن` / `all`) بدون أسعار التكلفة أو الأرباح، ويضيف فواتير التسليم.

## 4. قواعد الأمان والتعديل (Constraints)
1. **يُمنع** تعديل أو مسح بيانات `users` أو `watches` الحالية في أي تحديث كود.
2. **أي عملية حذف** يجب أن تمر عبر نافذة التأكيد `openConfirmModal()` (`Human-in-the-loop`).
3. **أي تعديل كبير** يجب أن يُختبر في `tests.html` قبل الرفع.