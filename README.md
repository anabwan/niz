# Production Readiness Kit: bicycle and cycling-equipment shop

**Who this is for:** someone building an online shop and its management system who wants help getting it ready for real customers, without needing to be an expert in web delivery.

**What it does:** you chat with GitHub Copilot inside VS Code. The kit teaches Copilot what a safe, professional online shop needs (tests, security, payments, backups, going live) and lets it check your project for you.

**What it does not do:** it does not change how your site looks, and it does not deploy anything by itself. Copilot proposes changes and you approve them.

---

## Before you start (one time)

You need:
1. **VS Code** installed.
2. The **GitHub Copilot** and **GitHub Copilot Chat** extensions installed, and you signed in with an account that has Copilot.
3. Your project in a folder (ideally a Git repository).

---

## Step 1. Put the kit into your project

1. Copy **everything** from the kit folder into the **root folder of your project** (the top folder, next to your main project files).
2. Make sure the hidden folder `.github` was copied too.
   - Windows: in File Explorer choose **View > Show > Hidden items**, then select all (Ctrl+A) and copy.
3. Open your project folder in VS Code (**File > Open Folder**).

Check: in the VS Code file list on the left you should see `.github`, `docs`, `MASTER_PROMPT.md` and this `README.md`.

> Tip: if you use Git, first create a new branch (for example `production-readiness`) so you can review or undo everything easily.

---

## Step 2. Open the chat in Agent mode

1. Open the chat: press **Ctrl+Alt+I** (or click the chat icon at the top of VS Code).
2. In the chat box, find the mode dropdown and select **Agent**. Agent mode lets Copilot read all your files, which is required.

---

## Step 3. Run the first command

In the chat box type:

```
/00-adapt-kit-to-project
```

Press Enter.

What happens:
- Copilot reads your whole project (website, management system, API, database).
- It may ask you a few short questions. Answer simply, or write "I don't know" and it will leave a note to fill in later.
- It adjusts the kit files in `.github` and `docs` to match your technology. It does not change your application code.
- It writes two reports in `docs/reports`: `00-project-map.md` (what it found) and `00-kit-adaptation.md` (what it changed).

When VS Code shows **Keep** and **Undo** buttons, review the change and press **Keep** to accept or **Undo** to reject.

If Copilot asks permission to run a command, it is normally fine for reading or testing. Say **No** to anything that touches your live shop, live database or live payments.

---

## Step 4. Run the checks, one at a time

Type each command in the chat. Each one creates a report in `docs/reports`.

| Order | Command | What you get |
|-------|---------|--------------|
| 1 | `/02-production-readiness-audit` | The main report: what is missing before real customers, ranked by importance. |
| 2 | `/05-security-review` | Security problems and the top 5 to fix first. |
| 3 | `/06-db-review` | Database health: structure, backups, stock correctness. |
| 4 | `/04-api-contract-review` | Whether the website and management system talk to each other safely. |
| 5 | `/03-create-test-plan` | A list of tests you need and, with your approval, the tests themselves. |
| 6 | `/07-go-live-plan` | A step-by-step plan for launch day, including how to go back if something breaks. |

Prefer one big step? Open `MASTER_PROMPT.md`, copy the text inside the box, and paste it in the chat.

---

## Step 5. Read the reports

Open the files in `docs/reports`. In each finding, look at:
- **Severity**: `P0` means fix before launch (can lose money, data, or break the law). `P1` is high priority. `P2` and `P3` can wait.
- **Evidence**: the file and line where the problem is.
- **Fix**: what to do. You can ask Copilot: "Fix finding P0-3" and approve the change.

Work through all `P0` items first, then `P1`.
Track progress with the checklist in `docs/production-readiness-checklist.md`.

---

## Step 6. One-time GitHub setup (only if your code is on GitHub)

The files in `.github/workflows` are automatic checks that run on GitHub when you push code. To make them work safely:
1. On GitHub open your repository, then **Settings > Environments**, and create two: `staging` and `production`.
2. In `production`, enable **Required reviewers** and add yourself. This means nothing goes live without your approval.
3. Put passwords and keys only in **Settings > Secrets and variables**, never in the code or in the chat.

---

## Words you will see

| Word | Meaning |
|------|---------|
| Storefront | The public website customers use. |
| Back-office | Your management system (inventory, orders, payments, customers). |
| API | The way the website and the management system talk to each other. |
| Database (DB) | Where all data is stored. |
| Staging | A private copy of the shop for testing before going live. |
| Production | The real, live shop. |
| Workflow / CI | Automatic checks that run on GitHub every time code changes. |
| Migration | A controlled change to the database structure. |
| Webhook | A message the payment company sends your system, for example "this payment succeeded". |
| Idempotency | Doing the same request twice has the same effect as once (no double orders or double charges). |
| Rollback | Going back to the previous working version. |
| Smoke test | A quick check right after launch that the main things work. |

---

## Rules of thumb

- Never paste passwords, API keys or customer data into the chat.
- Never test against the live shop, live database, or live payment account.
- Never store card numbers. Always use the payment company's own payment page.
- Test restoring a backup at least once. A backup you never restored may not work.
- Prices, discounts, VAT and totals must be calculated on the server, never trusted from the browser.

---

## If something does not work

| Problem | What to try |
|---------|-------------|
| Typing `/` shows no commands | Make sure `.github` is in the root of the folder you opened in VS Code, then run **Developer: Reload Window** (Ctrl+Shift+P). |
| Copilot does not read my files | Switch the chat mode to **Agent**. |
| Copilot says it cannot find something | Tell it where the code is, for example "the website is in the `web` folder". |
| The answer seems wrong | Ask: "Show me the file and line that proves this". Findings must point to real code. |
| I do not understand a term | Ask: "Explain this in simple words" and paste the sentence. |

---

## What is inside the kit

| Path | Purpose |
|------|---------|
| `MASTER_PROMPT.md` | One large prompt that does a full audit. |
| `.github/prompts/` | The `/` commands described above. |
| `.github/agents/` | Specialists you can pick in the chat: `qa-engineer`, `security-reviewer`, `devops-release`, `api-architect`. |
| `.github/skills/` | Knowledge Copilot loads when needed. |
| `.github/copilot-instructions.md` | Standing rules Copilot follows in every chat in this project. |
| `.github/workflows/` | Automatic checks and the controlled production deploy. |
| `.github/dependabot.yml` | Automatic reminders to update libraries. |
| `docs/` | Checklist, test strategy, launch-day runbook, and your generated reports. |

## Legal note (Israel)

Before launch the shop needs a privacy policy, terms of sale, a cancellation policy, cookie consent, tax invoices and an accessibility statement. The kit lists them in `docs/production-readiness-checklist.md` but it is **not legal advice**. Confirm with an accountant and a lawyer.
