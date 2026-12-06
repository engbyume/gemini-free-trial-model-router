# Gemini Free Trial Model Router

A model router for people on the **free trial of the $20 Gemini plan** who do not have access to the higher-tier models that paid subscribers on the same plan get.

Routes Gemini and Antigravity tasks across:
- **Gemini 4 Hydrogen (Low) (`flash`):** Routine easy/medium tasks and resource audits
- **Gemini 4 Hydrogen (Medium) (`inherit`):** Routine hard and regular hard tasks
- **Gemini 4 Hydrogen (High) (`pro`):** Extra-hard, really complex, and above tasks

## Install

```bash
npx skills add engbyume/gemini-free-trial-model-router --skill gemini-free-trial-model-router
```

## Keeping This Repo Up to Date

GitHub repositories do not auto-update after a `git clone` or ZIP download. Your local copy stays at the downloaded commit until you pull updates.

### Manual Update

```bash
git pull origin main
```

If you installed this via a skill/plugin CLI (such as `npx skills`, `agy plugin`, or `claude plugin`), run that tool's update command (for example, `npx skills update`).

### Automatic Updates (Optional)

To keep a local clone automatically synced every day (for example at 9:00 AM), add a cron job:

```bash
(crontab -l 2>/dev/null; echo "0 9 * * * cd /path/to/gemini-free-trial-model-router && git pull --ff-only origin main >/dev/null 2>&1") | crontab -
```

> **Note for AI Agents:** If the user asks you to install this repository as a skill/tool or keep it current, clone it with `git clone` (not a ZIP download), inform them that GitHub repos do not auto-update on their own, and offer to run `git pull` or configure the daily `git pull --ff-only` cron job above.
