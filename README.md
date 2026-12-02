# Gmail Auto-Organizer

An Antigravity skill that helps you declutter and organize your Gmail mailbox—sorting emails into clean folders by topic, sender, or organization, removing expired OTPs and old promotional clutter, and optionally running on a schedule.

## What It Does

- **Organize by Topic**: Groups emails into clean folders (labels) such as Finance, Shopping, Bills, Travel, Jobs, Social, Education, Security, and Updates.
- **Per-Bank & Custom Folders**: Automatically detects your banks and creates dedicated folders per bank (e.g., `Bank/<Bank Name>`), plus any custom folders you ask for (such as employers, clients, projects, or certificates).
- **Safe Clutter Cleanup**: Finds expired OTP / verification-code emails and old promotions (> 1 year) that require no action, keeps anything important or actionable, and moves only verified clutter to Trash (recoverable for 30 days).
- **Large Mailbox Ready**: Safely processes mailboxes with tens of thousands of emails in batches without hitting Gmail rate limits.
- **Optional Scheduling**: Includes a template if you want Antigravity to repeat the cleanup automatically (e.g., monthly or every 2 months).

---

## How to Install

### Prerequisites
1. **Google Antigravity** (Desktop App, IDE, or CLI).
2. The **Gmail** plugin installed and connected in Antigravity (**Plugins Manager → Gmail → Sign in**).

### Option A: Install Globally (Recommended — works in all chats)

Clone the repository and copy the skill folder into your global Antigravity skills directory:

- **macOS / Linux**:
  ```bash
  git clone https://github.com/paragbentiya/gmail-auto-organizer.git
  mkdir -p ~/.gemini/config/skills
  cp -r gmail-auto-organizer/.agents/skills/gmail-auto-organizer ~/.gemini/config/skills/
  ```

- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/paragbentiya/gmail-auto-organizer.git
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse "gmail-auto-organizer\.agents\skills\gmail-auto-organizer" "$env:USERPROFILE\.gemini\config\skills\"
  ```

### Option B: Install for a Single Project Workspace

Copy `.agents/skills/gmail-auto-organizer` into the `.agents/skills/` folder at the root of your project:

```bash
git clone https://github.com/paragbentiya/gmail-auto-organizer.git
mkdir -p /path/to/your-project/.agents/skills
cp -r gmail-auto-organizer/.agents/skills/gmail-auto-organizer /path/to/your-project/.agents/skills/
```

*(If you don't use Git, click **Code → Download ZIP** on GitHub, extract it, and copy the `.agents/skills/gmail-auto-organizer` folder into one of the two locations above.)*

---

## Verify It's Working

1. Start a new Antigravity chat (or reload your workspace).
2. Ask the agent:
   > *"Audit my Gmail inbox and show me how you would classify my emails using gmail-auto-organizer (don't move or delete anything yet)."*
3. If installed properly, the agent will read the skill, check your connected Gmail account, list your existing labels, and present a safe summary of your mailbox before making any changes.

---

## Example Prompts

- *"Organize my entire Gmail inbox into topic folders and separate bank emails by bank name."*
- *"Check promotions older than 1 year—delete marketing clutter with no action needed, and move important or bank emails to folders."*
- *"Delete all expired OTP emails."*
- *"Create folders for [Company Name] and [Certifications] and scan my whole mailbox for them."*

---

## Optional: Scheduled Cleanup

If you want this to run automatically on a schedule (weekly, monthly, or every 2 months):

1. Copy [`examples/bimonthly-automation.template.json`](./examples/bimonthly-automation.template.json) to `~/.gemini/config/sidecars/gmail-auto-organizer/sidecar.json`.
2. Update `<IANA_TIMEZONE>` (e.g., `America/New_York`, `Europe/London`, `Asia/Kolkata`), the cron schedule, and the path to your installed `gmail` plugin's `SKILL.md`.
3. Enable the automation in Antigravity's **Automations** dashboard and allow `gmail` commands in **Settings → Command Allowlist** (unattended runs require pre-approved commands and run locally while your computer is awake).

## License

MIT — see [LICENSE](./LICENSE).
