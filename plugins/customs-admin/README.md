# customs-admin

**العربية:** إضافة Claude Code لمشرفي منصة التخليص الجمركي فقط (`MODERATOR` و `SUPER_ADMIN`). تربط
Claude بخادم MCP الإداري `https://api-prod.customssa.com/mcp/admin` وتضيف مهارة
`customs-admin-ops` للمهام اليومية. كل أداة تعمل بصلاحيات المشرف ونطاق دولته فقط، والإجراءات
الحساسة تمر بمعاينة ثم تأكيد صريح، والمال (المدفوعات والاسترداد والسحب والمحافظ والضريبة) للقراءة فقط، وكل استدعاء مُسجَّل في سجل «نشاط الذكاء الاصطناعي» في لوحة
التحكم. بعد التثبيت نفّذ `/mcp` ← `customs-admin` ← Authenticate وأكمل الموافقة في لوحة التحكم.

**English:** Claude Code plugin for Customs Clearance admins only (`MODERATOR`, `SUPER_ADMIN`). It
connects Claude to the admin MCP server `https://api-prod.customssa.com/mcp/admin` and adds the
`customs-admin-ops` daily-operations skill. Every tool is bounded by the admin's own privileges
and country scope, sensitive actions need a preview plus explicit confirmation, money (payments, refunds,
withdrawals, wallets, VAT) is read-only, and every call is
recorded in the dashboard's AI activity log. After installing, run `/mcp` → `customs-admin` →
Authenticate and approve on the dashboard consent page.

Install (Claude Code, needs read access to the private repo):

```text
/plugin marketplace add eslam-faisal-ef/customs-admin-claude-plugin
/plugin install customs-admin@customs-admin
```

Full install guide (private-repo access, claude.ai connector, token lifetime, revoking access, dev
override): see the repository root `README.md`.
