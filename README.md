# Gmail Auto-Organizer Skill

An Antigravity agent skill for safely classifying large Gmail mailboxes into subject-based, bank-specific (`Bank/<Bank Name>`), certification, and company folders, cleaning up expired OTPs and no-action promotions older than 1 year, and optionally scheduling recurring cleanups.

## What It Does

- **Rate-limit safe bulk scanning**: Uses `gmail readonly search --json` ID pagination and `gmail mutate batch-modify` (chunks of 400) so tens of thousands of emails can be classified without triggering Gmail's `6,000` units/min quota error.
- **OTP cleanup**: Detects OTP / One-Time Password emails while excluding false positives (such as support tickets) and moves them to Trash.
- **Smart >1-year Promotion triage**:
  - Rescues bank emails into `Bank/<Bank Name>` folders.
  - Rescues actionable notices (credit scores, IPOs, CDSL/NSDL, mutual fund regulatory notices, bill receipts, security alerts) into `Finance & Investments` / `Account & Security`.
  - Trashes pure no-action marketing promotions older than 1 year.
- **Full Inbox classification**: Organizes emails into clear folders (`Bank/<Bank Name>`, `Finance & Investments`, `Career & Jobs`, `Orders & Shopping`, `Bills & Utilities`, `Travel & Hospitality`, `Social & Communities`, `Education & Learning`, `Account & Security`, `Certifications`, `Promotions & Marketing`, `Updates & Notifications`, `Personal & Correspondence`, plus optional employer folders).
- **Windows & cross-platform safe**: Includes exact quoting and `--` flag handling for Windows `.cmd` shims.

## Prerequisites

1. **Google Antigravity** (IDE, CLI, or Desktop App).
2. **Gmail Plugin** installed and signed in (check via `list_plugin_accounts`).

## Installation

### Option 1: Workspace Skill (Project-Specific)
Copy `.agents/skills/gmail-auto-organizer/` into your repository's `.agents/skills/` directory:

```bash
git clone https://github.com/paragbentiya/gmail-auto-organizer.git
cp -r gmail-auto-organizer/.agents/skills/gmail-auto-organizer /path/to/your-project/.agents/skills/
```

### Option 2: Global Skill (Available Across All Conversations)
Copy the skill folder into your global Antigravity skills directory:

- **macOS / Linux**:
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r gmail-auto-organizer/.agents/skills/gmail-auto-organizer ~/.gemini/config/skills/
  ```
- **Windows (PowerShell)**:
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills"
  Copy-Item -Recurse "gmail-auto-organizer\.agents\skills\gmail-auto-organizer" "$env:USERPROFILE\.gemini\config\skills\"
  ```

## Usage

Once installed, simply ask your Antigravity agent things like:
- *"Classify my Gmail inbox into subject folders and put bank emails into `Bank/<Bank Name>` folders."*
- *"Clean up promotional emails older than 1 year, keeping anything actionable."*
- *"Delete all OTP emails."*
- *"Create a Certifications folder and scan my whole mailbox for badges and certificates."*

## Optional: Bi-Monthly Scheduled Automation

A template is provided at [`examples/bimonthly-automation.template.json`](./examples/bimonthly-automation.template.json).

1. Replace `<IANA_TIMEZONE>` (e.g., `Asia/Kolkata`, `America/New_York`) and the `gmail` `SKILL.md` path for your OS.
2. Save it to `~/.gemini/config/sidecars/bimonthly-gmail-classifier/sidecar.json`.
3. Enable it in the Antigravity **Automations** dashboard and ensure `gmail` is allowed under **Settings → Command Allowlist** (unattended runs require pre-approved command grants and run locally while your PC is awake).

## License

MIT — see [LICENSE](./LICENSE).
