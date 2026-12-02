# customs-admin

**العربية:** إضافة Claude Code لمشرفي منصة التخليص الجمركي فقط (`MODERATOR` و `SUPER_ADMIN`). تربط
Claude بخادم MCP الإداري `https://api-prod.customssa.com/mcp/admin` وتضيف مهارة
`customs-admin-ops`. تكافؤ كامل مع لوحة التحكم (٣٨ أداة) عدا رفع الملفات وإنشاء حسابات الإدارة.
كل أداة تعمل بصلاحيات المشرف ونطاق دولته، وضمن الأذونات التي تمنحها لكل منطقة عند الربط
(`admin.<المنطقة>:read|write` و`admin:sensitive`؛ المناطق: analytics وusers وorders وoffers
وpayments وwallet وcatalog وcontent وnotifications وsupport وreviews وsettings وlogs وstaff).
الإجراءات الحساسة، **ومنها المال** (الاسترداد والسحب وتعديل المحفظة وحذف قيودها والتسوية والضريبة
وإعدادات الدولة)، تمر دائمًا بخطوتين: معاينة تشمل المبلغ والعملة والشخص، ثم موافقتك الصريحة، ثم
تأكيد. إجراء مالي واحد في كل مرة، ولا يُعاد أي إجراء مالي فشل تلقائيًا: تحقق من لوحة التحكم
أولًا. العمليات الجماعية تنفّذ بالضبط ما عُرض وتُرفض إن تغيّر شيء. قد تتضمن الردود بيانات
العملاء كاملة (هاتف، بريد، هوية، بيانات بنكية)، فهي حساسة ولا تُنسخ إلى الإشعارات. التصدير CSV
حتى ٢٥٦ كيلوبايت. كل استدعاء مُسجَّل في «نشاط الذكاء الاصطناعي». بعد التثبيت نفّذ `/mcp` ←
`customs-admin` ← Authenticate وامنح الأذونات في لوحة التحكم. إن ظهر `missing scope X` فأعد الربط
وامنح `X`.

**English:** Claude Code plugin for Customs Clearance admins only (`MODERATOR`, `SUPER_ADMIN`). It
connects Claude to the admin MCP server `https://api-prod.customssa.com/mcp/admin` and adds the
`customs-admin-ops` skill. Full dashboard parity (38 tools), except file uploads and admin account
creation. Every tool is bounded by the admin's own privileges and country scope, and by the
permissions you grant per area at connect time (`admin.<area>:read|write` plus `admin:sensitive`;
areas: analytics, users, orders, offers, payments, wallet, catalog, content, notifications,
support, reviews, settings, logs, staff). Sensitive actions, **money included** (refunds,
withdrawals, wallet adjustments and ledger deletions, reconcile, VAT and country settings), are
always two-step: a preview with amount, currency and person, your explicit yes, then confirm. One
money action at a time; a failed money action is never retried automatically, so check the
dashboard first. Bulk confirmations run exactly the previewed set and are refused if anything
changed. Responses can include full customer data (phone, email, national ID, bank details):
treat it as sensitive; it is never copied into notifications. Exports return CSV up to 256 KB.
Every call is recorded in the dashboard's AI activity log. After installing, run `/mcp` →
`customs-admin` → Authenticate and grant the permissions on the dashboard consent page. If a tool
answers `missing scope X`, reconnect and grant `X`.

Install (Claude Code):

```text
/plugin marketplace add waffrah/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

Full install guide (claude.ai connector, permissions table, token lifetime, revoking access, data
disclosure): see the repository root `README.md`.
