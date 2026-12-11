# Pylon Queue Cleanup

Automated Pylon support queue cleanup skill for Claude Code, Cursor, and GPT.

Scans your **On Customer**, **On Hold**, **On Hold Engineering**, and **On Hold Feature Request** queues and closes tickets that are resolved, stale (2.5+ days), or waiting on dealer approval — using thread context to make smart close/keep decisions.

## What It Does

- **Closes completed tickets** — thread shows the issue is resolved or customer confirmed
- **Closes stale tickets** — no meaningful activity for 2.5+ days
- **Closes dealer-approval tickets** — parked waiting on dealer with no follow-up
- **Skips snoozed tickets** — respects your snooze settings
- **Reads thread context** — checks conversation to decide close vs. keep
- **Leaves notes** — adds an internal note explaining why each ticket was closed
- **Dry run mode** — preview what would be closed before going live

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/maboroshi-inc/pylon-queue-cleanup.git
```

### 2. Install in your agent

**Claude Code (Co-work):**
```bash
cd pylon-queue-cleanup
claude
# Then run: /pylon-queue-setup
```

Or add it as a Co-work plugin — open Claude Code, go to `/cowork`, and point it at this repo.

**Cursor:**
1. Clone this repo into your workspace
2. The `.claude/skills/` folder is auto-detected
3. Use `@pylon-queue-setup` to configure, then `@pylon-queue-cleanup` to run

**GPT / Custom GPTs:**
1. Copy the contents of `.claude/skills/pylon-queue-cleanup.md` into your GPT's instructions
2. Ensure your GPT has access to the Pylon API
3. Create a `.pylon-cleanup-config.json` with your settings (see Setup below)

### 3. Run setup

The first time you run the cleanup, it will walk you through onboarding:

1. **Your Pylon user ID** — found in your Pylon profile, or the skill can look it up by name/email
2. **Schedule time** — when to run daily (pick a time before you close your laptop)
3. **Dry run preference** — start with dry run (recommended) to preview before going live

This creates a `.pylon-cleanup-config.json` in the project root.

### 4. Run the cleanup

```
/pylon-queue-cleanup
```

Or schedule it to run daily at your configured time.

## Configuration

The setup skill creates `.pylon-cleanup-config.json`:

```json
{
  "pylon_user_id": "your-pylon-id",
  "pylon_user_name": "Your Name",
  "schedule_time": "16:30",
  "dry_run": true,
  "queues": [
    "On Customer",
    "On Hold",
    "On Hold Engineering",
    "On Hold Feature Request"
  ]
}
```

| Field | Description |
|-------|-------------|
| `pylon_user_id` | Your Pylon user ID |
| `schedule_time` | Daily run time in 24h format |
| `dry_run` | `true` = preview only, `false` = close tickets |
| `queues` | Which queues to scan (edit to add/remove) |

## Closing Logic

A ticket is closed if **any** of these are true:
- Thread shows the issue is resolved (fix applied, customer confirmed)
- Last message indicates dealer needs to approve/start something, no follow-up
- No meaningful activity for 2.5+ days (60 hours)
- Thread context clearly signals closure ("thanks, that works", "all set", etc.)

A ticket is **kept open** if:
- It's snoozed by you
- Customer asked a new question in the last message
- An agent committed to a follow-up that hasn't happened
- It's actively being escalated
- There's an unresolved blocker in the thread

## Requirements

- **Pylon connector** must be enabled in your Claude Code / Co-work session
- Pylon account with access to the target queues

## Switching from Dry Run to Live

Edit `.pylon-cleanup-config.json` and set:
```json
"dry_run": false
```

Or just tell the skill: "switch to live mode."
