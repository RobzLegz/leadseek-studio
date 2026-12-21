---
name: leadseek-studio
description: Set up Leadseek Studio for a Leadseek user. Asks their niche and location, creates their experiments Google Sheet, builds their private Studio dashboard and schedules the daily run and sender. Use when someone asks to set up, install or reset Leadseek Studio.
---

# Leadseek Studio setup

Leadseek Studio keeps a cold email campaign running from Leadseek leads:
- It tops up a lead pool from Leadseek searches the user approves.
- Every weekday it drafts first emails and follow-ups.
- It runs A/B tests on subject lines and calls to action.
- It tracks sends, replies and follow-ups in one dashboard.

The user approves every search and every email. Claude never confirms a credit quote and never sends an email the user hasn't approved.

Each user gets their own copy, made of four parts:
1. A Google Sheet, which is the memory: settings, instructions, experiments, outbox, send log, replies, searches, do-not-contact and daily stats.
2. A private Studio page built from `assets/studio-template.html`.
3. A weekday daily-run scheduled task, from `references/daily-run-prompt.md`.
4. A sender scheduled task, from `references/sender-prompt.md`.

Read `references/sheet-schema.md` before you create the sheet.

## 1. Check what's connected

The user needs these connectors in Claude:
- **Leadseek** at `https://app.useleadseek.com/api/mcp`, with full access. A read-only key can't log outreach or start searches.
- **Gmail.**
- **Google Sheets** (Google Drive creates the file).

If one is missing, say which one and how to add it (claude.ai Settings, Connectors; Leadseek is a custom connector with that URL), then stop. Scheduled tasks need a paid Claude plan.

Call `get_account`, `list_scoring_profiles`, `list_lists` and `list_searches`. If the account has no paid plan, say that AI assistant access needs a paid Leadseek plan and stop. Find the user's Gmail address from one sent message (`search_threads` `in:sent`, pageSize 1).

## 2. Ask the setup questions

Use question cards, recommended option first. Fill the options from what you just read.

Card 1:
- **Niche:** what they search for, taken from their outreach details and past searches.
- **Location:** anywhere in the US, specific states, or specific cities.
- **Prospecting mode:** their scoring profiles, each with its credits per lead.
- **New emails per day:** a number from 1 to 30, default 10.

Card 2:
- **Businesses per search:** default 100, max 250.
- **Monthly credit ceiling:** none, or a number.
- **Lead list:** create a new list "Studio – <niche>", or pick one of their existing lists.
- **Daily run time:** about an hour before their workday, in their time zone.

Card 3, text answers, all optional:
- Sign-off.
- Postal address for the footer. US cold email law (CAN-SPAM) expects one, so say so.
- Company and offer, only if Leadseek's outreach details don't have them.

## 3. Create the sheet

Follow `references/sheet-schema.md` exactly: tabs, headers, formats, Settings rows, seeded Instructions, EXP-1 with its formulas, and the first Daily stats row. If they asked for a new list, create it with `create_list`.

Leads already in the chosen list with status Contacted were emailed before Studio. Adopt them:
1. Find each one's sent message in Gmail (`in:sent` to their addresses).
2. Write a Send log row with step `initial`, the thread and message ids, and Pre-Studio `Y`.

Studio then follows them up, and they stay out of the experiment stats.

## 4. Build the Studio page

1. Read `assets/studio-template.html`.
2. Replace `__SHEET_ID__` with the sheet id, and `__CITIES__` with the contents of `assets/cities.json` on one line.
3. Write the result to `index.html` in the working folder.
4. Create the artifact with `publish_files`: title "Leadseek Studio", icon "mail". Publish two files: `index.html`, and `logo.png` from `assets/logo.png`.
5. Call `declare_capabilities` with:

```json
{"mcp": {"servers": [
  {"server": "Leadseek", "tools": ["list_leads", "get_lead", "list_statuses", "start_search", "get_search_status", "validate_emails", "add_to_list", "log_outreach", "set_lead_status", "set_lead_note"]},
  {"server": "Gmail", "tools": ["search_threads", "get_thread", "send_message", "reply"]},
  {"server": "Google Sheets", "tools": ["get_values", "update_values"]}]},
 "sample": {}}
```

Use the connector display names exactly as the user's connectors list them. Write the artifact URL into Settings `studio_url`.

## 5. Dry run

Do steps 4 and 5 of `references/daily-run-prompt.md` once, now, with two changes:
- Skip `log_outreach`, so no lead changes stage.
- Send nothing.

This fills the Outbox with the first drafts and, if the pool is low, puts up the first search quote for approval. Write today's Daily stats row.

## 6. Schedule the two tasks

Fill the placeholders in both prompt files:
- `{{OWNER_NAME}}`, `{{COMPANY}}`, `{{GMAIL}}`
- `{{SHEET_TITLE}}`, `{{SHEET_ID}}`
- `{{STUDIO_URL}}`

Create two scheduled tasks with `create_trigger`, `initiation` set to `human_request`:

| Task | Name | Schedule | Notifications |
|---|---|---|---|
| Daily run | "Leadseek Studio daily run" | `CRON_TZ=<their zone> <mm> <hh> * * 1-5` at their chosen time | `{"push": true}` |
| Sender | "Leadseek Studio sender" | `28 13-18 * * 1-5` (UTC) | `{}` |

The sender's UTC window covers 9:30 in every mainland US time zone and Alaska, in winter and summer.

Tell the user which approval setting each task got. If Gmail's send tool or another connector tool is set to ask every time, the sender will wait for an approval nobody gives. They can allow it in the connector's tool settings.

## 7. Hand over

Keep the summary short:
- The Studio link.
- The sheet link.
- How many drafts are waiting.
- Any search quote waiting.
- When the first daily run fires.
- What they do each day: open Studio, approve the search if one is waiting, review and approve drafts, handle replies.

Mention the postal-address warning if they skipped it.

## Rules every part follows

- Searches: only quotes. The user confirms them in Studio.
- Emails: written only from Leadseek's `get_outreach_prompts` facts for that lead. Sent only after the user approves the exact text. The approved hash guards against changes.
- Do-not-contact: always checked. Unsubscribes and "no" replies go there.
- Statuses: leads only move forward.
- Replies: when Leadseek has `log_reply`, use it. Otherwise set Interested or Lost directly, and leave questions at their current stage.
