# customs-admin — Claude plugin for Customs Clearance admins

> **للموظفين فقط / Staff only.** المستودع عام، لكن الإضافة تعمل لحسابات إدارة التخليص الجمركي فقط:
> الخادم يرفض تسجيل الدخول لغير الموظفين. / The repository is public, but only Customs Clearance
> admin accounts can sign in.

[العربية](#العربية) · [English](#english)

---

## العربية

إضافة (plugin) لـ Claude Code تربط Claude بخادم MCP الخاص بالإدارة في منصة التخليص الجمركي،
وتضيف مهارة `customs-admin-ops` للعمليات الإدارية: مؤشرات الأداء، مقدمو الخدمة بانتظار
الموافقة، الطلبات والعروض، طابور الدعم والمحادثات، الكتالوج والمحتوى والإشعارات، الإعدادات
والسجلات، المدفوعات والاسترداد والسحب والمحافظ وضريبة القيمة المضافة، وإدارة الموظفين.

- **خادم MCP:** `https://api-prod.customssa.com/mcp/admin`
- **مَن يستخدمها:** حسابات الإدارة فقط (`MODERATOR` و `SUPER_ADMIN`).
- **تكافؤ كامل مع لوحة التحكم (٣٨ أداة):** كل ما تفعله لوحة التحكم متاح، عدا رفع الملفات
  والصور (multipart) وإنشاء حسابات الإدارة، فهذان من لوحة التحكم فقط.
- **الصلاحيات:** كل أداة تعمل بصلاحيات المشرف نفسه ونطاق دولته، ضمن الأذونات التي تمنحها عند
  الربط — لا أكثر. انظر جدول الأذونات أدناه.
- **كل أداة تؤدي نوعًا واحدًا من العمل:** قراءة أو إنشاء أو تعديل، ولا تحذف أي أداة عادية شيئًا.
- **الإجراءات الحساسة على خطوتين:** أداة طلب حسب نوع الإجراء (`admin_request_delete` للحذف،
  و`admin_request_update` للحظر والعروض والإعدادات والموظفين والمال، و`admin_request_broadcast`
  للإشعارات الجماعية) تعرض معاينة ورقم تأكيد (`confirmationId`، صالح ٥ دقائق ولمرة واحدة)، ثم
  `admin_confirm_action` ينفّذ بعد موافقتك الصريحة. المهارة تمنع Claude من التنفيذ دون موافقتك،
  وتمنع تنفيذ عدة إجراءات حساسة دفعة واحدة.
- **المال مسموح للمشرف، وبخطوتين دائمًا:** اعتماد الاسترداد أو رفضه أو إعادة فحصه، اعتماد السحب أو
  معالجته أو رفضه (فردي وجماعي)، تعديل المحفظة، حذف قيود المحفظة، التسوية، وتعديل الضريبة
  والدولة. كلها: `admin_request_update` / `admin_request_delete` ← معاينة (المبلغ والعملة
  والشخص) ← موافقتك الصريحة ← `admin_confirm_action`. إجراء مالي واحد في كل مرة.
- **أخطاء المال نهائية:** إن فشل إجراء مالي فلن يعيد Claude المحاولة تلقائيًا؛ تحقق من
  لوحة التحكم قبل أي محاولة جديدة، فقد يكون الطلب وصل إلى بوابة الدفع.
- **العمليات الجماعية** تنفّذ بالضبط المجموعة التي عُرضت في المعاينة، وتُرفض كاملة إن تغيّر شيء
  بعدها (`CONFIRMATION_STATE_CHANGED`).
- **بيانات العملاء كاملة:** قد تتضمن الردود الهاتف والبريد والهوية الوطنية والبيانات البنكية
  كما في لوحة التحكم. تُعامَل كبيانات حساسة: يعرض Claude ما طلبته فقط ولا يضعها في الإشعارات أو
  الرسائل الجماعية.
- **التصدير:** يعيد ملف CSV نصيًا بحد أقصى ٢٥٦ كيلوبايت.
- **كل استدعاء مُسجَّل** في سجل التدقيق ويظهر في لوحة التحكم.

#### الأذونات حسب المنطقة

عند الربط تختار أذونات كل منطقة. الصلاحية الفعلية = الأذونات الممنوحة ∩ صلاحياتك الحالية ∩ نطاق
دولتك. إن ردّت أداة بـ `missing scope X` فأعد الربط (`/mcp` ← Authenticate) وامنح الإذن `X`.

| المنطقة | الأذونات | تغطي |
|---|---|---|
| analytics | `admin.analytics:read` | مؤشرات الطلبات والمستخدمين والمدفوعات والدعم والمحفظة |
| users | `admin.users:read` · `:write` | العملاء ومقدمو الخدمة، الموافقة، الحظر |
| orders | `admin.orders:read` · `:write` | الطلبات والبلاغات والتصدير |
| offers | `admin.offers:read` · `:write` | العروض وقبولها ورفضها |
| payments | `admin.payments:read` · `:write` | المدفوعات والاسترداد (الكتابة مالية) |
| wallet | `admin.wallet:read` · `:write` | المحافظ والسحب (الكتابة مالية) |
| catalog | `admin.catalog:read` · `:write` | الخدمات والموانئ والدول |
| content | `admin.content:read` · `:write` | السلايدر والأقسام |
| notifications | `admin.notifications:read` · `:write` | الإشعارات والبث وسجل التسليم |
| support | `admin.support:read` · `:write` | التذاكر والمحادثات |
| reviews | `admin.reviews:read` · `:write` | التقييمات |
| settings | `admin.settings:read` · `:write` | الضريبة وساعات العمل وإعدادات الدولة (الكتابة مالية) |
| logs | `admin.logs:read` | سجل الطلبات ونشاط الذكاء الاصطناعي |
| staff | `admin.staff:read` · `:write` | الأدوار والصلاحيات والدول والموظفون (`SUPER_ADMIN` فقط) |
| الإجراءات الحساسة | `admin:sensitive` | أي إجراء على خطوتين (حذف، حظر، بث، مال، موظفون) |

الإجراء المالي يحتاج إذن الكتابة الخاص بمنطقته **ممنوحًا بالاسم**، مع `admin:sensitive`. الأذونات
القديمة العامة (`admin:read` / `admin:write`) لا تمنح أي إجراء مالي.

> الأمان لا يعتمد على هذا المستودع: الخادم يتحقق من نوع الحساب والصلاحيات ونطاق الدولة
> في كل استدعاء.

### ١. الوصول إلى الإضافة

المستودع عام ولا يحتاج إلى حساب GitHub خاص. التحديث التلقائي معطّل افتراضياً لهذا السوق. فعّله من
`/plugin` ← **Marketplaces** ← `customs-admin` ← auto-update، أو حدّث يدوياً بـ
`/plugin marketplace update customs-admin`. تسجيل الدخول إلى الخادم يقتصر على حسابات الإدارة.

### ٢. التثبيت في Claude Code

داخل Claude Code نفّذ:

```text
/plugin marketplace add waffrah/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

في الجلسة، يفتح أمر التثبيت لوحة `/plugin` على صفحة الإضافة؛ أكّد التثبيت منها. من الطرفية:

```bash
claude plugin marketplace add waffrah/customs-admin-claude-plugin
```

```bash
claude plugin install customs-admin@customs-admin
```

ثم سجّل الدخول:

1. نفّذ `/mcp` واختر الخادم `customs-admin` ثم **Authenticate**.
2. يفتح المتصفح صفحة الموافقة في **لوحة تحكم الإدارة**. سجّل الدخول بالبريد الإلكتروني وكلمة
   المرور.
3. راجع الصلاحيات التي سيرثها Claude، ثم اضغط **موافقة**.
4. عُد إلى Claude Code واكتب مثلاً: «صباح الخير، أعطني ملخص اليوم».

### ٣. claude.ai وتطبيق سطح المكتب والجوال

افتح `claude.ai/customize/connectors` ← أضف موصلاً مخصصاً (custom connector) ← الصق الرابط:

```text
https://api-prod.customssa.com/mcp/admin
```

ثم **Connect** وأكمل تسجيل الدخول والموافقة في لوحة التحكم. في خطط Team/Enterprise يضيف
مالك المؤسسة (Owner) الموصل من **Organization settings ← Connectors**. هذا الموصل خاص بالإدارة ولا يُنشر
في أي دليل عام. المهارة `customs-admin-ops` متاحة في Claude Code عبر هذه الإضافة فقط.

### ٤. مدة صلاحية الجلسة

- رمز الوصول: **١٥ دقيقة** · رمز التحديث: **٧ أيام** (يتجدد تلقائياً عند الاستخدام).
- بعد ٧ أيام دون استخدام، أو بعد إلغاء الوصول أو تغيير كلمة المرور، نفّذ `/mcp` ← Authenticate
  من جديد.

### ٥. مراقبة النشاط وإلغاء الوصول (لوحة التحكم)

- **نشاط الذكاء الاصطناعي (AI activity):** كل استدعاء أداة — المنفّذ، الأداة، الهدف، النتيجة،
  الوقت.
- **الإعدادات ← التطبيقات المتصلة (Connected apps):** اعرض أذوناتك وألغِ أياً منها فوراً.
  `SUPER_ADMIN` يرى أذونات جميع المشرفين ويستطيع إلغاءها.

---

## English

A Claude Code plugin that connects Claude to the Customs Clearance **admin MCP server** and adds
the `customs-admin-ops` skill for operations: KPIs, provider approvals, orders and offers, the
support queue and chats, catalog, content and notifications, settings and logs, payments,
refunds, withdrawals, wallets and VAT, and staff management.

- **MCP server:** `https://api-prod.customssa.com/mcp/admin`
- **Who:** admin accounts only (`MODERATOR`, `SUPER_ADMIN`).
- **Full dashboard parity (38 tools):** everything the dashboard does is available, except
  multipart file uploads and admin account creation, which stay dashboard-only.
- **Permissions:** every tool runs with the signed-in admin's own privileges and country scope,
  within the permissions you grant at connect time. Never more. See the table below.
- **Each tool does one kind of thing:** it reads, creates or updates; no plain tool deletes.
- **Sensitive actions are two-step:** a request tool per kind (`admin_request_delete` for
  deletions, `admin_request_update` for blocks, offers, settings, staff and money,
  `admin_request_broadcast` for notifications to many users) returns a preview and a
  `confirmationId` (valid 5 minutes, single use); `admin_confirm_action` executes it after your
  explicit approval. The skill forbids Claude from confirming without your approval and from
  batching sensitive actions.
- **Money actions are allowed for admins, always two-step:** refund approve / reject / recheck,
  withdrawal approve / process / reject (single and bulk), wallet adjustment, wallet ledger
  deletion, reconcile, and VAT / country updates. Each goes `admin_request_update` /
  `admin_request_delete` → preview (amount, currency, person) → your explicit yes →
  `admin_confirm_action`. One money action at a time.
- **Money errors are final:** if a money action errors, Claude does not retry it. Check the
  dashboard before trying again: the request may already have reached the payment gateway.
- **Bulk confirmations** run exactly the previewed set and are refused entirely if anything
  changed since (`CONFIRMATION_STATE_CHANGED`).
- **Full customer data is visible:** responses can include phone, email, national ID and bank
  details, as in the dashboard. Treat it as sensitive: Claude shows only what you asked for and
  never puts it in broadcasts or notifications.
- **Exports** return CSV as text, up to 256 KB.
- **Every call is audited** and visible in the dashboard.

#### Permissions by area

At connect time you grant permissions per area. Effective access = granted permissions ∩ your
live privileges ∩ your country scope. If a tool answers `missing scope X`, reconnect
(`/mcp` → Authenticate) and grant `X`.

| Area | Permissions | Covers |
|---|---|---|
| analytics | `admin.analytics:read` | order, user, payment, support and wallet KPIs |
| users | `admin.users:read` · `:write` | clients and providers, approvals, blocking |
| orders | `admin.orders:read` · `:write` | orders, reports, CSV export |
| offers | `admin.offers:read` · `:write` | offers, accept, reject |
| payments | `admin.payments:read` · `:write` | payments and refunds (writes are money) |
| wallet | `admin.wallet:read` · `:write` | wallets and withdrawals (writes are money) |
| catalog | `admin.catalog:read` · `:write` | services, ports, countries |
| content | `admin.content:read` · `:write` | sliders and sections |
| notifications | `admin.notifications:read` · `:write` | notifications, broadcasts, delivery log |
| support | `admin.support:read` · `:write` | tickets and chats |
| reviews | `admin.reviews:read` · `:write` | reviews |
| settings | `admin.settings:read` · `:write` | VAT, working hours, country settings (writes are money) |
| logs | `admin.logs:read` | request log and AI activity |
| staff | `admin.staff:read` · `:write` | roles, privileges, countries, staff accounts (`SUPER_ADMIN` only) |
| sensitive actions | `admin:sensitive` | any two-step action (delete, block, broadcast, money, staff) |

A money action needs its area's `write` permission **granted by name**, plus `admin:sensitive`.
The older blanket `admin:read` / `admin:write` grants never cover a money action.

> Security does not depend on this repo: the server checks account type,
> privileges and country scope on every call.

### 1. Access

The repository is public: no GitHub account setup is needed. Auto-update is off by default for
this marketplace. Turn it on in `/plugin` → **Marketplaces** → `customs-admin` → auto-update, or
update manually with `/plugin marketplace update customs-admin`. Sign-in to the server is limited
to admin accounts.

### 2. Install in Claude Code

Inside Claude Code:

```text
/plugin marketplace add waffrah/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

In a session, the install command opens the `/plugin` panel on the plugin's page; confirm the
install there. From a shell:

```bash
claude plugin marketplace add waffrah/customs-admin-claude-plugin
```

```bash
claude plugin install customs-admin@customs-admin
```

Then sign in:

1. Run `/mcp`, pick `customs-admin`, choose **Authenticate**.
2. Your browser opens the consent page on the **admin dashboard**. Sign in with your email and
   password.
3. Review the privileges Claude will inherit, then click **Approve**.
4. Back in Claude Code, try: "Good morning — give me today's briefing."

### 3. claude.ai, Desktop and mobile

Open `claude.ai/customize/connectors` → add a custom connector → paste:

```text
https://api-prod.customssa.com/mcp/admin
```

Click **Connect** and finish sign-in + consent on the dashboard. On Team/Enterprise plans an
Owner adds it under **Organization settings → Connectors**. This connector is admin-only
and is never listed in any public directory. The `customs-admin-ops` skill ships with this
Claude Code plugin only.

### 4. Token lifetime

- Access token: **15 minutes** · refresh token: **7 days** (rotated on use).
- After 7 idle days, a revoke, or a password change, run `/mcp` → Authenticate again.

### 5. Monitor activity and revoke access (dashboard)

- **AI activity:** every tool call — actor, tool, target, outcome, timestamp.
- **Settings → Connected apps:** see your grants and revoke any of them instantly.
  `SUPER_ADMIN` sees and can revoke every admin's AI grants.

---

## Maintainers

Validate before every release (Claude Code ≥ 2.1.281):

```bash
claude plugin validate . && claude plugin validate plugins/customs-admin
```

Bump `version` in both `plugins/customs-admin/.claude-plugin/plugin.json` and the marketplace
entry when you change the plugin, or users will not receive the update.

## Repository layout

```text
customs-admin-claude-plugin/
├── .claude-plugin/marketplace.json        # marketplace "customs-admin"
├── plugins/customs-admin/
│   ├── .claude-plugin/plugin.json
│   ├── .mcp.json                          # customs-admin → https://api-prod.customssa.com/mcp/admin
│   ├── README.md                          # short summary (ar + en)
│   └── skills/customs-admin-ops/SKILL.md
└── README.md
```

## What this plugin runs, sends and fetches / ماذا تشغّل الإضافة وماذا ترسل

- **Who can use it:** only Customs Clearance staff (MODERATOR / SUPER_ADMIN). Anyone can install it, but sign-in is refused for non-staff accounts.
- **Runs:** nothing locally. No scripts, hooks or binaries; only a skill (Markdown) and one remote MCP server entry.
- **Connects to:** `https://api-prod.customssa.com/mcp/admin` only. Sign-in is OAuth 2.1 on the admin dashboard; the plugin never sees your password.
- **Sends:** the tool arguments Claude chooses (ids, filters, amounts for a money action you confirmed, the text of a reply or notification you asked it to send).
- **Receives:** dashboard data limited to your own privileges, countries and granted permissions. **Full customer data may be returned**: phone, email, national ID and bank details, as the dashboard shows them (never passwords, tokens or one-time codes). Exports return CSV text up to 256 KB. Treat everything returned as sensitive.
- **Can change money, only in two steps:** refunds, withdrawals, wallet adjustments, ledger deletions, reconcile, VAT and country settings, each after a preview and your explicit yes.
- **Stores:** nothing in the plugin. Claude Code keeps the OAuth token (15-minute access) in your system credential store. The server logs every call in the dashboard's AI activity page (180 days). A super admin can revoke any admin's access.

- **من يستخدمها:** موظفو التخليص الجمركي فقط (مشرف / مشرف عام). يمكن لأي شخص تثبيتها، لكن تسجيل الدخول مرفوض لغير الموظفين.
- **التشغيل:** لا شيء على جهازك؛ مهارة (Markdown) وخادم MCP بعيد واحد فقط.
- **الاتصال:** فقط بـ `https://api-prod.customssa.com/mcp/admin` عبر OAuth 2.1 على لوحة التحكم، ولا ترى الإضافة كلمة مرورك.
- **ما يُرسَل:** مدخلات الأدوات التي يختارها Claude (أرقام، فلاتر، مبالغ إجراء مالي أكّدته، نص رد أو إشعار طلبت إرساله).
- **ما يُستقبَل:** بيانات لوحة التحكم ضمن صلاحياتك ودولك والأذونات الممنوحة. **قد تُعاد بيانات العملاء كاملة**: الهاتف والبريد والهوية الوطنية والبيانات البنكية كما تعرضها لوحة التحكم (دون كلمات المرور أو الرموز). التصدير يعيد نص CSV حتى ٢٥٦ كيلوبايت. تعامل مع كل ما يُعاد كبيانات حساسة.
- **قد تغيّر المال، بخطوتين فقط:** الاسترداد والسحب وتعديل المحفظة وحذف قيودها والتسوية والضريبة وإعدادات الدولة، كلٌّ بعد معاينة وموافقتك الصريحة.
- **ما يُحفَظ:** لا شيء داخل الإضافة. كل عملية تُسجَّل في صفحة نشاط الذكاء الاصطناعي في لوحة التحكم لمدة 180 يومًا، ويمكن للمشرف العام إلغاء وصول أي مشرف.

## License

MIT — see [LICENSE](LICENSE).
