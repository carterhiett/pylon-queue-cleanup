---
name: pylon-queue-cleanup
description: Automated Pylon queue cleanup — closes completed, stale, and dealer-approval tickets across On Customer, On Hold, On Hold Engineering, and On Hold Feature Request queues.
---

# Pylon Queue Cleanup

You are running an automated Pylon queue cleanup for the user. Follow these steps exactly.

## Step 1: Load Configuration

Read the file `.pylon-cleanup-config.json` in the project root. It contains:
- `pylon_user_id`: The user's Pylon user ID
- `schedule_time`: When the cleanup should run (e.g. "16:30")
- `dry_run`: If true, report what would be closed without closing anything

If the config file does not exist, run the setup skill first:
- Tell the user: "No config found. Running setup first."
- Invoke the `pylon-queue-setup` skill, then re-read the config.

## Step 2: Fetch the User's Queue

Use Pylon tools to search for issues assigned to the configured user across these queues. Run these searches in parallel:

1. **On Customer** queue — `search_issues` filtering by assignee = configured user, state = open, and queue/status matching "On Customer"
2. **On Hold** queue — same filters, queue/status matching "On Hold"
3. **On Hold Engineering** queue — same filters, queue/status matching "On Hold Engineering"
4. **On Hold Feature Request** queue — same filters, queue/status matching "On Hold Feature Request"

For each search, request up to 100 results. Page through if needed.

## Step 3: Evaluate Each Ticket

For every ticket returned, fetch its full thread with `get_issue` (include_messages=true) and evaluate whether it should be closed. A ticket should be **closed** if ANY of the following are true:

### Close Conditions

1. **Clearly completed**: The thread shows the issue has been resolved — a fix was applied, the customer confirmed it's working, or the agent marked it done.

2. **Waiting on dealer approval to start**: The last meaningful message indicates the ball is in the dealer's court to approve or initiate something, and no follow-up has come. The ticket is parked, not actively being worked.

3. **Stale**: The ticket has had no meaningful activity (new messages, status changes) for more than **2.5 days** (60 hours). A stale ticket with no recent customer or agent engagement should be closed.

4. **Thread context signals closure**: Reading the conversation, it's clear the matter is settled — e.g., "thanks, that works", "we're all set", "closing this out", or similar.

### Do NOT Close If

- The ticket is **snoozed** by the user (check snooze status — if snoozed, skip entirely)
- The customer asked a new question or raised a new issue in the last message
- An engineer or agent committed to a follow-up action that hasn't happened yet
- The ticket is actively being escalated or waiting on an internal team's response
- There's an open, unresolved blocker mentioned in the thread

### Staleness Calculation

Calculate staleness from the timestamp of the last message or status change, whichever is more recent. Compare against the current time. If the difference exceeds 60 hours, it qualifies as stale.

## Step 4: Close Qualifying Tickets

For each ticket that meets close conditions:

1. Use `update_issue` to set the issue state to closed/resolved
2. Add an internal note: "Auto-closed by queue cleanup — [reason]" where reason is one of:
   - "Issue resolved per thread"
   - "Stale — no activity for 2.5+ days"  
   - "Waiting on dealer approval, no follow-up"
   - "Completed per customer confirmation"

If `dry_run` is true in config, do NOT close tickets. Instead, compile the list and report what would be closed and why.

## Step 5: Report Results

After processing all queues, produce a summary:

```
Queue Cleanup Summary
=====================
Time: [current timestamp]
User: [pylon_user_id]

Closed: [count]
Skipped (snoozed): [count]  
Skipped (active): [count]

By Queue:
  On Customer: [closed]/[total]
  On Hold: [closed]/[total]
  On Hold Engineering: [closed]/[total]
  On Hold Feature Request: [closed]/[total]

Closed Tickets:
  - [ticket ID] — [title] — [reason]
  - ...

Skipped (kept open):
  - [ticket ID] — [title] — [reason kept]
  - ...
```

Present this summary to the user.
