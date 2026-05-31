# Daily Email Triage

Perform a complete triage of my Gmail inbox. Follow every step below in order.

## Step 1 — Fetch unread emails

Use `mcp__8c31c01f-cfea-421a-8c36-e47df8df41a5__search_threads` with query `is:unread in:inbox` and pageSize 50 to get all unread inbox threads. If there are no unread emails, output "✅ Inbox zero — nothing to triage today." and stop.

## Step 2 — Categorize each thread

For every thread returned, fetch its full content with `mcp__8c31c01f-cfea-421a-8c36-e47df8df41a5__get_thread` (messageFormat FULL_CONTENT), then classify it into exactly one bucket:

| Category | Criteria |
|---|---|
| **Action Required** | Needs a reply, decision, approval, or task completion; contains a deadline; meeting invite requiring a response |
| **Important** | Needs attention but no immediate action (e.g. status updates you should know about, receipts for large purchases, account alerts) |
| **FYI** | Pure informational: newsletters, automated notifications, marketing, receipts under $50, social updates |

## Step 3 — Act automatically on FYI and Important threads

For each **FYI** thread: call `mcp__8c31c01f-cfea-421a-8c36-e47df8df41a5__unlabel_thread` with labelIds `["UNREAD"]` to mark it read. Do this silently in bulk.

For each **Important** thread: also call `unlabel_thread` with `["UNREAD"]` to mark it read, but record it for the summary.

For each **Action Required** thread: leave it unread (take no action on labels).

## Step 4 — Print the summary dashboard

Output the following dashboard using exactly this Markdown structure:

```
## 📬 Daily Email Triage — [TODAY'S DATE]

### Triage Summary
| Category | Count | Action |
|---|---|---|
| 🔴 Action Required | N | Left unread — needs your attention |
| 🟡 Important | N | Marked read — listed below |
| 🟢 FYI | N | Marked read — archived mentally |
| **Total processed** | N | |

---

### 🔴 Action Required  _(left unread)_

For each action-required email include:
- **[N]. Subject** — From: sender | Received: date
  - 📋 **What's needed:** one-sentence description of the required action
  - ⏰ **Due / urgency:** deadline if mentioned, otherwise "Not specified"
  - 💡 **Suggested next step:** draft reply / schedule meeting / approve X / etc.

---

### 🟡 Important  _(marked read)_

For each important email include:
- **[N]. Subject** — From: sender | Received: date
  - Context: one-sentence summary of why it matters

---

### ✅ Next Steps I Recommend

List 3–5 prioritized next steps based on what was found.
```

## Step 5 — Interactive handling of Action Required emails

After printing the dashboard, ask:

> **Which Action Required emails would you like to handle now?**
> Reply with the number(s) (e.g. "1, 3") or "all" — or "skip" to finish.

When the user replies with a selection, for each chosen email offer these options as a numbered menu:

1. **Draft a reply** — compose a suggested response and create a Gmail draft via `mcp__8c31c01f-cfea-421a-8c36-e47df8df41a5__create_draft`
2. **Create a calendar event** — if the email involves a meeting or deadline, use `mcp__78d3ef19-8f90-4c63-8ebe-d5b944494bd9__create_event`
3. **Mark done and read** — call `mcp__8c31c01f-cfea-421a-8c36-e47df8df41a5__unlabel_thread` with `["UNREAD"]` once the user confirms they've handled it
4. **Skip this email** — leave it for later

After handling each email ask "Done with this one — move to the next?" before proceeding.

When all selected emails are handled, print a final one-line summary:
> "Triage complete. X action items handled, Y still outstanding."
