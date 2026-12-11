---
name: pylon-queue-setup
description: Onboarding setup for the Pylon queue cleanup skill — configures user ID and schedule time.
---

# Pylon Queue Cleanup — Setup

You are onboarding a new user for the Pylon queue cleanup skill. Walk them through these steps.

## Step 1: Welcome

Say:

> **Welcome to Pylon Queue Cleanup!**
>
> This skill automatically cleans up your Pylon support queues by closing tickets that are completed, stale (2.5+ days inactive), or waiting on dealer approval. It covers your On Customer, On Hold, On Hold Engineering, and On Hold Feature Request queues.
>
> I need two things from you to get started:

## Step 2: Get Pylon User ID

Ask the user:

> **What is your Pylon user ID?**
>
> You can find this in Pylon under your profile settings, or I can look it up by your name or email if you tell me.

If the user provides a name or email instead of an ID, use `search_users` in Pylon to find their user ID and confirm it with them.

Validate that the ID exists by calling `get_user` with it. If it fails, ask them to try again.

## Step 3: Get Schedule Time

Ask the user:

> **What time should the cleanup run each day?**
>
> Pick a time before you typically close your laptop. For example, "4:30 PM" or "16:30". The cleanup takes a few minutes to scan and close tickets.

Parse the time into 24-hour format (e.g., "4:30 PM" → "16:30").

## Step 4: Dry Run Option

Ask:

> **Would you like to start with a dry run?** (recommended)
>
> A dry run shows you exactly what would be closed without actually closing anything. You can switch to live mode anytime by editing the config.

Default to `true` if the user says yes or is unsure.

## Step 5: Save Configuration

Write the config to `.pylon-cleanup-config.json` in the project root:

```json
{
  "pylon_user_id": "<their-id>",
  "pylon_user_name": "<their-name>",
  "schedule_time": "<HH:MM>",
  "dry_run": true,
  "created_at": "<ISO timestamp>",
  "queues": [
    "On Customer",
    "On Hold",
    "On Hold Engineering",
    "On Hold Feature Request"
  ]
}
```

## Step 6: Confirm

Say:

> **You're all set!** Here's your config:
>
> - **Pylon User**: [name] ([id])
> - **Schedule**: [time] daily
> - **Mode**: [Dry run / Live]
> - **Queues**: On Customer, On Hold, On Hold Engineering, On Hold Feature Request
>
> To run the cleanup now, use the `/pylon-queue-cleanup` command.
> To switch from dry run to live, edit `.pylon-cleanup-config.json` and set `"dry_run": false`.
