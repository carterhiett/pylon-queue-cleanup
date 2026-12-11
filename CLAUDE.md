# Pylon Queue Cleanup

This repo is a Claude Code skill that automates Pylon support queue cleanup.

## Skills

- `/pylon-queue-setup` — Onboarding: configures the user's Pylon ID and schedule time
- `/pylon-queue-cleanup` — Runs the queue cleanup against configured queues

## Requirements

- The user must have the **Pylon** connector enabled in their Claude Code / Co-work session
- A `.pylon-cleanup-config.json` file must exist (created by the setup skill)

## How It Works

The cleanup skill scans four queues (On Customer, On Hold, On Hold Engineering, On Hold Feature Request) for the configured user and closes tickets that are:
- Clearly resolved per the thread conversation
- Stale with no activity for 2.5+ days
- Parked waiting on dealer approval with no follow-up
- Not snoozed by the user

It uses thread context to make intelligent close/keep decisions and always leaves an internal note explaining why a ticket was closed.
