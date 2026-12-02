# customs-admin — Claude plugin for Customs Clearance admins

> **خاص / Private.** This repository is for the Customs Clearance admin team only. Do not fork
> it publicly or share it outside the team.

[العربية](#العربية) · [English](#english)

---

## العربية

إضافة (plugin) لـ Claude Code تربط Claude بخادم MCP الخاص بالإدارة في منصة التخليص الجمركي،
وتضيف مهارة `customs-admin-ops` لمهام الإدارة اليومية: مؤشرات الأداء، مقدمو الخدمة بانتظار
الموافقة، الطلبات المتعثرة، طابور الدعم، المحتوى والإشعارات، وقراءة المدفوعات والمحافظ.

- **خادم MCP:** `https://api-prod.customssa.com/mcp/admin`
- **مَن يستخدمها:** حسابات الإدارة فقط (`MODERATOR` و `SUPER_ADMIN`).
- **الصلاحيات:** كل أداة تعمل بصلاحيات المشرف نفسه ونطاق دولته فقط — لا أكثر.
- **كل أداة تؤدي نوعًا واحدًا من العمل:** قراءة أو إنشاء أو تعديل، ولا تحذف أي أداة عادية شيئًا.
- **الإجراءات الحساسة على خطوتين:** أداة طلب حسب نوع الإجراء (`admin_request_delete` للحذف،
  و`admin_request_update` للحظر وقبول العروض وساعات العمل، و`admin_request_broadcast` للإشعارات
  الجماعية) تعرض معاينة ورقم تأكيد (`confirmationId`)، ثم `admin_confirm_action` ينفّذ بعد موافقتك
  الصريحة. المهارة تمنع Claude
  من التنفيذ دون موافقتك، وتمنع تنفيذ عدة إجراءات حساسة دفعة واحدة.
- **المال للقراءة فقط، دون استثناء:** المدفوعات والاسترداد والسحب والمحافظ وضريبة القيمة المضافة
  تُقرأ فقط. لا يستطيع Claude الدفع أو الاسترداد أو قبول/رفض السحب أو تعديل المحفظة أو إلغاء
  دفعة أو تغيير الضريبة. الطلب المدفوع لا يُلغى ولا يُرفض عبر Claude. نفّذ كل ذلك من لوحة التحكم.
- **كل استدعاء مُسجَّل** في سجل التدقيق ويظهر في لوحة التحكم.

> الأمان لا يعتمد على خصوصية هذا المستودع: الخادم يتحقق من نوع الحساب والصلاحيات ونطاق الدولة
> في كل استدعاء.

### ١. الوصول إلى المستودع الخاص

1. اطلب من مالك المستودع إضافة حسابك على GitHub إلى المستودع `customs-admin-claude-plugin`.
2. Claude Code لا يطلب كلمة مرور، بل يستخدم بيانات `git` المحفوظة على جهازك. خزّنها مرة واحدة:

   ```bash
   gh auth login
   ```

   ```bash
   gh auth setup-git
   ```

   أو استخدم مفتاح SSH محمّلاً في `ssh-agent` (دون عبارة مرور، و`github.com` موجود في
   `known_hosts`). إن لم يكن لديك مفتاح SSH لـ GitHub فاضبط `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.
3. تحقق من الوصول:

   ```bash
   git ls-remote https://github.com/eslam-faisal-ef/customs-admin-claude-plugin.git
   ```

4. التحديث التلقائي معطّل افتراضياً لهذا السوق. فعّله من `/plugin` ← **Marketplaces** ←
   `customs-admin` ← auto-update، أو حدّث يدوياً بـ `/plugin marketplace update customs-admin`.
   ضبط `GITHUB_TOKEN` وحده لا يكفي للتحديث في الخلفية؛ يلزم credential helper مثل `gh`.

### ٢. التثبيت في Claude Code

داخل Claude Code نفّذ:

```text
/plugin marketplace add eslam-faisal-ef/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

في الجلسة، يفتح أمر التثبيت لوحة `/plugin` على صفحة الإضافة؛ أكّد التثبيت منها. من الطرفية:

```bash
claude plugin marketplace add eslam-faisal-ef/customs-admin-claude-plugin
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

### ٦. بيئة التطوير (dev)

الإضافة تشير إلى بيئة الإنتاج. للاختبار على بيئة التطوير أضف خادماً منفصلاً:

```bash
claude mcp add --transport http customs-admin-dev https://api-dev.customssa.com/mcp/admin
```

ثم `/mcp` ← `customs-admin-dev` ← Authenticate (تتم الموافقة في لوحة تحكم التطوير). في
claude.ai أضف موصلاً مخصصاً منفصلاً بالرابط `https://api-dev.customssa.com/mcp/admin`. لا
تعدّل `.mcp.json` في المستودع لتشير إلى dev.

---

## English

A Claude Code plugin that connects Claude to the Customs Clearance **admin MCP server** and adds
the `customs-admin-ops` skill for daily operations: KPIs, pending provider approvals, stuck
orders, the support queue, content and notifications, and read-only payments and wallets.

- **MCP server:** `https://api-prod.customssa.com/mcp/admin`
- **Who:** admin accounts only (`MODERATOR`, `SUPER_ADMIN`).
- **Permissions:** every tool runs with the signed-in admin's own privileges and country scope —
  never more.
- **Each tool does one kind of thing:** it reads, creates or updates; no plain tool deletes.
- **Sensitive actions are two-step:** a request tool per kind (`admin_request_delete` for
  deletions, `admin_request_update` for blocks, offer acceptance and working hours,
  `admin_request_broadcast` for notifications to many users) returns a preview and a
  `confirmationId`; `admin_confirm_action` executes it after your explicit approval. The skill
  forbids Claude from confirming without your approval and from batching sensitive actions.
- **Money is read-only, no exceptions:** payments, refunds, withdrawals, wallets and VAT can
  only be read. Claude cannot pay, refund, approve or reject a withdrawal, adjust a wallet,
  cancel a payment or change VAT, and cannot cancel or reject a paid order. Do all of that in
  the dashboard.
- **Every call is audited** and visible in the dashboard.

> Security does not depend on this repo being private: the server checks account type,
> privileges and country scope on every call.

### 1. Private-repo access

1. Ask the repo owner to add your GitHub account to `customs-admin-claude-plugin`.
2. Claude Code never prompts for a password; it uses the git credentials already stored on
   your machine. Store them once:

   ```bash
   gh auth login
   ```

   ```bash
   gh auth setup-git
   ```

   Or use an SSH key loaded in `ssh-agent` (no passphrase prompt, `github.com` in
   `known_hosts`). No GitHub SSH key? Set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.
3. Check access:

   ```bash
   git ls-remote https://github.com/eslam-faisal-ef/customs-admin-claude-plugin.git
   ```

4. Auto-update is off by default for this marketplace. Turn it on in `/plugin` →
   **Marketplaces** → `customs-admin` → auto-update, or update manually with
   `/plugin marketplace update customs-admin`. Setting `GITHUB_TOKEN` alone does not
   authenticate the background check; it needs a credential helper such as `gh`'s.

### 2. Install in Claude Code

Inside Claude Code:

```text
/plugin marketplace add eslam-faisal-ef/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

In a session, the install command opens the `/plugin` panel on the plugin's page; confirm the
install there. From a shell:

```bash
claude plugin marketplace add eslam-faisal-ef/customs-admin-claude-plugin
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

### 6. Dev environment

The plugin points at production. To test against dev, add a separate server:

```bash
claude mcp add --transport http customs-admin-dev https://api-dev.customssa.com/mcp/admin
```

Then `/mcp` → `customs-admin-dev` → Authenticate (consent happens on the dev dashboard). On
claude.ai, add a separate custom connector with `https://api-dev.customssa.com/mcp/admin`. Do
not change the repo's `.mcp.json` to point at dev.

---

## Maintainers

Validate before every push (Claude Code ≥ 2.1.281):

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
│   ├── README.md                          # short pointer to this file
│   └── skills/customs-admin-ops/SKILL.md
└── README.md
```

## What this plugin runs, sends and fetches / ماذا تشغّل الإضافة وماذا ترسل

- **Who can use it:** only Customs Clearance staff (MODERATOR / SUPER_ADMIN). Anyone can install it, but sign-in is refused for non-staff accounts.
- **Runs:** nothing locally. No scripts, hooks or binaries; only a skill (Markdown) and one remote MCP server entry.
- **Connects to:** `https://api-prod.customssa.com/mcp/admin` only. Sign-in is OAuth 2.1 on the admin dashboard; the plugin never sees your password.
- **Sends:** the tool arguments Claude chooses (ids, filters, the text of a reply you asked it to send).
- **Receives:** dashboard data limited to your own privileges and countries; contact details are masked; money is read-only.
- **Stores:** nothing in the plugin. Claude Code keeps the OAuth token (15-minute access) in your system credential store. The server logs every call in the dashboard's AI activity page (180 days). A super admin can revoke any admin's access.

- **من يستخدمها:** موظفو التخليص الجمركي فقط (مشرف / مشرف عام). يمكن لأي شخص تثبيتها، لكن تسجيل الدخول مرفوض لغير الموظفين.
- **التشغيل:** لا شيء على جهازك؛ مهارة (Markdown) وخادم MCP بعيد واحد فقط.
- **الاتصال:** فقط بـ `https://api-prod.customssa.com/mcp/admin` عبر OAuth 2.1 على لوحة التحكم، ولا ترى الإضافة كلمة مرورك.
- **ما يُرسَل:** مدخلات الأدوات التي يختارها Claude (أرقام، فلاتر، نص رد طلبت إرساله).
- **ما يُستقبَل:** بيانات لوحة التحكم ضمن صلاحياتك ودولك فقط؛ بيانات التواصل مخفية جزئيًا؛ المدفوعات للقراءة فقط.
- **ما يُحفَظ:** لا شيء داخل الإضافة. كل عملية تُسجَّل في صفحة نشاط الذكاء الاصطناعي في لوحة التحكم لمدة 180 يومًا، ويمكن للمشرف العام إلغاء وصول أي مشرف.

## License

MIT — see [LICENSE](LICENSE).
