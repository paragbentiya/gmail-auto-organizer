---
name: gmail-auto-organizer
description: >-
  Safely audit, clean up, and classify Gmail messages into subject-based folders
  (Bank/<Bank Name>, Finance & Investments, Career & Jobs, Orders & Shopping,
  Bills & Utilities, Travel & Hospitality, Social & Communities, Education &
  Learning, Account & Security, Certifications, and custom company folders),
  remove expired OTPs and no-action promotions older than 1 year, and optionally
  configure a recurring Antigravity automation. Use when the user asks to
  organize Gmail, classify emails into folders, clean old promotions, delete OTP
  emails, or automate periodic inbox sorting.
---

# Gmail Auto-Organizer

Classify large Gmail mailboxes cleanly and safely using the `gmail` plugin CLI—without hitting Gmail API rate limits or accidentally deleting important correspondence.

## Prerequisites

1. **Verify Gmail plugin sign-in** with `list_plugin_accounts` (confirm `plugin gmail` is connected). If not signed in, follow the `gmail` skill authentication flow.
2. **Read the `gmail` skill** (`~/.gemini/config/plugins/gmail/skills/gmail/SKILL.md`) and confirm `gmail` CLI works (`gmail readonly labels --json`).
3. **Always confirm destructive actions first** unless the user has already explicitly authorized trashing OTPs or no-action promotions.

## Critical Guardrails & Platform Rules

- **Rate-limit safety (6,000 quota units/min)**:
  - Never launch parallel `gmail readonly search` header fetches over hundreds of messages—fetching headers costs ~5 units/message and parallel batches will trigger `403 RATE_LIMIT_EXCEEDED`.
  - Always use `--json` with `gmail readonly search` when you only need message IDs (`messages.list` costs 5 units for up to 500 IDs).
  - Run `gmail mutate batch-modify` in chunks of up to **400 IDs** per call (`--add-labels` / `--remove-labels`).
- **500-result query cap**:
  - `gmail readonly search` returns at most 500 messages per call.
  - When draining Inbox (`in:inbox ...`) while removing `INBOX`, loop `--max 400 --json` until the query returns 0 results (each moved batch disappears from `in:inbox`, so the next call fetches the next 400 automatically).
  - For read-only inspection over >500 messages, slice by date windows (`after:YYYY/MM/DD before:YYYY/MM/DD`).
- **Windows CLI quoting rules**:
  - Never embed double quotes (`"`) inside a Gmail search query passed to `.cmd` shims—use parentheses instead, e.g., `subject:(Axis Bank)` instead of `"Axis Bank"`.
  - Place `--` before any query starting with `-` (e.g., `gmail readonly search --max 400 --json -- "-in:trash -in:spam ..."`).

## Workflow

### Step 1: Audit Mailbox Size & Existing Labels

1. List existing labels:
   ```bash
   gmail readonly labels --json
   ```
2. Check Inbox and category totals (`INBOX`, `CATEGORY_PERSONAL`, `CATEGORY_UPDATES`, `CATEGORY_PROMOTIONS`, `CATEGORY_SOCIAL`, `SENT`):
   ```bash
   gmail readonly get-label INBOX --json
   ```
3. Sample 100–200 headers from `category:updates`, `category:personal`, `category:promotions`, and `category:social` sequentially to discover the user's top banks, brokerages, employers, and subscriptions before creating folders.

### Step 2: Clean Up Expired OTPs (If Requested)

1. Search for OTP / One-Time Password emails:
   ```bash
   gmail readonly search "subject:OTP OR subject:(One Time Password)" --max 400
   ```
   *(Slice by year if >400 matches.)*
2. **Exclude false positives**: Inspect subjects and exclude non-OTP messages such as support tickets (`Ticket Received`, `Ticket Closed`) or security notices that merely mention OTP.
3. Trash verified OTPs in batches:
   ```bash
   gmail mutate batch-modify "ID1,ID2,..." --add-labels "TRASH" --remove-labels "INBOX"
   ```

### Step 3: Clean Up Old Promotions (`category:promotions older_than:1y`)

1. Inspect `category:promotions older_than:1y` using date slices (`after:` / `before:`) so every slice is `< 500` messages.
2. Group by sender and subject, then route into 3 buckets:
   - **Bank-Related (`Bank/<Bank Name>`)**: Direct emails from banks (cards, savings accounts, advisories, statements)—never include mutual fund/AMC marketing under a bank folder unless it is the bank itself.
   - **Actionable / Necessary**:
     - `Finance & Investments`: Credit reports/scores, IPO allotments, CDSL/NSDL/depository notices, mutual fund TER/statutory notices, bill due alerts, recharge receipts.
     - `Account & Security`: MFA changes, policy/terms updates, account security alerts, active enquiries/OTPs you want kept.
     - `Career & Jobs`: Direct recruiter/employer talent outreach (exclude stale >1y mass job-board digests).
   - **No-Action Promotions → `TRASH`**: Marketing blasts, expired sales/discounts, webinar ads, social/forum digests, and stale mass job alerts. Remove `INBOX` and `CATEGORY_PROMOTIONS` when moving/trashing.

### Step 4: Create Subject & Company Folders

Create missing labels with `gmail mutate create-label "<Name>"` (use `/` only when you want nested sub-labels like `Bank/<Bank Name>`; use `-` or `&` for flat multi-company labels like `Company A - Company B` so Gmail does not nest them):

- **Bank subfolders**: `Bank` + `Bank/<Bank Name>` for each bank present in the mailbox.
- **Core subject folders**:
  - `Finance & Investments`
  - `Career & Jobs`
  - `Orders & Shopping`
  - `Bills & Utilities`
  - `Travel & Hospitality`
  - `Social & Communities`
  - `Education & Learning`
  - `Account & Security`
  - `Promotions & Marketing` *(recent <1y promos)*
  - `Updates & Notifications` *(catch-all for remaining `CATEGORY_UPDATES`)*
  - `Personal & Correspondence` *(catch-all for remaining `CATEGORY_PERSONAL`)*
- **Optional specialized folders** (if requested):
  - `Certifications`: Earned certificates, exam registrations/reminders, Credly/Accredible badges, vendor certifications—exclude course-marketing ads ("Get Certified") and insurance policy certificates.
  - **Employer / Client folders** (e.g., `<Company>`): Scan `-in:trash -in:spam` for actual HR, onboarding, payroll, benefits, insurance TPA, and exit emails, explicitly filtering out generic LinkedIn/job-board digests (`-from:linkedin.com -from:naukri.com -from:indeed.com -from:glassdoor.com -from:foundit.in -from:quora.com`).

### Step 5: Drain & Classify Inbox Sequentially

Process `in:inbox` in a clear priority order so specific senders are routed before broad category fallbacks:

1. **Bank domains** → `Bank/<Bank Name>` (remove `INBOX,CATEGORY_PROMOTIONS`)
2. **Employer / Certification domains** → dedicated folders (remove `INBOX,CATEGORY_PROMOTIONS`)
3. **Finance, Bills, Career, Orders, Travel, Education, Security domains** → respective labels (remove `INBOX,CATEGORY_PROMOTIONS`)
4. **Remaining category sweeps**:
   - `in:inbox category:social` → `Social & Communities`
   - `in:inbox category:promotions` → `Promotions & Marketing`
   - `in:inbox category:updates` → `Updates & Notifications`
   - `in:inbox` → `Personal & Correspondence`

For each rule, loop `gmail readonly search "<query>" --max 400 --json` and `gmail mutate batch-modify` until 0 matches remain.

### Step 6: Verify & Report

1. Verify `gmail readonly search "in:inbox" --max 5 --json` returns `0` (or only intentionally kept items).
2. Query `gmail readonly get-label <ID> --json` for each folder and report a summary table with exact message counts.

## Optional: Recurring Automation (`/automation`)

To schedule periodic runs (e.g., bi-monthly on the 15th at 9:00 AM local time), see [bimonthly-automation.template.json](../../examples/bimonthly-automation.template.json) and follow the built-in `automation` skill:
- Always prefix cron with `CRON_TZ=<IANA_TIMEZONE>` (e.g., `CRON_TZ=Asia/Kolkata 0 9 15 */2 *`).
- Never enable the sidecar programmatically—direct the user to enable it in the Automations dashboard.
- Note that scheduled sidecars run locally on the user's machine (so the PC must be awake) and auto-deny commands not allowlisted in **Settings → Command Allowlist / Tool Execution Policy**.
