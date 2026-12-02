---
name: gmail-auto-organizer
description: >-
  Audit, clean up, and classify Gmail mailboxes into customizable topic, bank,
  and custom folders using the Gmail plugin CLI. Supports safely trashing
  expired OTPs and no-action old promotions, sorting bank emails into per-bank
  folders, and organizing large inboxes in rate-safe batches. Use when the user
  asks to organize Gmail, classify emails into folders, clean old promotions,
  delete OTP emails, or automate periodic inbox sorting.
---

# Gmail Auto-Organizer

Safely audit, clean up, and organize a Gmail mailbox of any size using the `gmail` plugin CLI.

## Prerequisites

1. Check `list_plugin_accounts` to confirm the `gmail` plugin is connected. If not signed in, follow the `gmail` skill's authentication steps.
2. Read the installed `gmail` plugin skill (`~/.gemini/config/plugins/gmail/skills/gmail/SKILL.md`) and verify `gmail readonly labels --json` succeeds.
3. **Confirm before destructive changes**: Unless the user explicitly asks to delete/move right away, present a quick classification summary before trashing or moving emails.

## CLI Safety & Rate-Limit Rules

- **Avoid parallel header fetches**: `gmail readonly search` (without `--json`) fetches message metadata per message and can hit Gmail's per-minute quota if run concurrently over large batches. Run large scans sequentially or use `--json` (which only fetches message IDs).
- **Handle the 500-message query cap**:
  - When draining `in:inbox` while removing `INBOX`, loop `gmail readonly search "<query>" --max 400 --json` and `gmail mutate batch-modify` until 0 results remain.
  - For read-only scans over >500 messages, slice by date (`after:YYYY/MM/DD before:YYYY/MM/DD`).
- **Batch modifications**: Pass up to 400 comma-separated IDs per `gmail mutate batch-modify` call.
- **Windows shell rules**:
  - Never put double quotes (`"`) inside inline Gmail search queries on Windows `.cmd` shims—use parentheses instead (e.g., `subject:(Bank Name)`).
  - Always place `--` before any query starting with `-` (e.g., `gmail readonly search --max 400 --json -- "-in:trash -in:spam ..."`).

## Workflow

### 1. Audit the Mailbox First

1. Inspect existing labels and Inbox counts:
   ```bash
   gmail readonly labels --json
   gmail readonly get-label INBOX --json
   ```
2. Sample 100–200 recent messages across `category:updates`, `category:personal`, `category:promotions`, and `category:social` to identify the user's specific banks, employers, subscriptions, and top senders.

### 2. Clean Up Expired OTPs (When Requested)

1. Search for OTP / verification-code emails (`subject:OTP OR subject:(One Time Password)`), slicing by year if >400 matches.
2. Inspect subjects and **exclude false positives** (such as customer support tickets or security advisories that are not one-time codes).
3. Move verified OTPs to Trash (`--add-labels "TRASH" --remove-labels "INBOX"`).

### 3. Triage Old Promotions (`category:promotions older_than:1y`)

1. Fetch headers across `category:promotions older_than:1y` using date slices (<500 per slice) and group by sender and subject.
2. Classify each sender/subject into:
   - **Bank-related** → Move to `Bank/<Bank Name>` (excluding mutual-fund or third-party promo blasts unless directly from the bank).
   - **Actionable / Necessary** → Keep and move to appropriate folders (e.g., credit reports, tax/regulatory notices, account/MFA alerts, billing receipts, direct recruiter outreach).
   - **No-action marketing** → Move to Trash (removing `INBOX` and `CATEGORY_PROMOTIONS`).

### 4. Create Folders (Labels)

Create only the labels needed for the user's mailbox with `gmail mutate create-label`:
- **Per-bank folders**: `Bank` + `Bank/<Bank Name>` for each bank discovered.
- **General topic folders** (adapt to the user's needs):
  - `Finance & Investments`
  - `Career & Jobs`
  - `Orders & Shopping`
  - `Bills & Utilities`
  - `Travel & Hospitality`
  - `Social & Communities`
  - `Education & Learning`
  - `Account & Security`
  - `Promotions & Marketing`
  - `Updates & Notifications`
  - `Personal & Correspondence`
- **Custom user-requested folders** (e.g., `Certifications`, `<Employer/Client Name>`, `<Project>`): Use `-` or `&` instead of `/` when combining names into one flat folder; only use `/` when nesting sub-labels. Scan `-in:trash -in:spam` and filter out generic job-board/newsletter digests so only genuine emails match.

### 5. Classify & Move Emails

Run `in:inbox` rules in order from most specific to broadest (banks and custom folders first, then topic domains, then remaining Gmail category sweeps like `category:social`, `category:promotions`, `category:updates`, and remaining `in:inbox` → `Personal & Correspondence`), removing `INBOX` (and `CATEGORY_PROMOTIONS` for non-promo folders) via `gmail mutate batch-modify`.

### 6. Verify & Report

1. Confirm remaining `in:inbox` count with `gmail readonly search "in:inbox" --max 5 --json`.
2. Check each folder's count with `gmail readonly get-label <LABEL_ID> --json` and present a clear summary table.
