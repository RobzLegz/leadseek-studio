# Leadseek Studio

<img width="1724" height="912" alt="image" src="https://github.com/user-attachments/assets/93173ecd-0994-49bd-ac0c-31f84276d69a" />

Leadseek Studio is a Claude skill that runs a cold email campaign from your Leadseek leads. Each morning it drafts the day's first emails and follow-ups. It also tests one change at a time to find what gets replies. You approve every search and every email; Claude never spends credits or sends a message without your OK.

What you get after setup:

- **A Studio page in Claude.** It has an outbox of drafts to approve, a chat view of every conversation, reply suggestions, your stats, and the live A/B test.
- **A Google Sheet in your Drive.** It holds your settings, the writing instructions Claude follows, the send log, experiments and a do-not-contact list.
- **Two scheduled tasks.**
  - A weekday morning run drafts emails, checks replies and lines up new searches when your lead pool runs low.
  - A sender task delivers approved emails at 9:30 in each lead's time zone.

## What you need

- A paid Leadseek plan, with AI assistant access.
- A paid Claude plan that includes scheduled tasks.
- Three connectors in Claude (claude.ai, Settings, Connectors):
  - **Leadseek.** Add it as a custom connector with the URL <a href="https://app.useleadseek.com/api/mcp">https://app.useleadseek.com/api/mcp</a> and give it full access. A read-only key can't log outreach or start searches.
  - **Gmail.** Emails go out from this inbox.
  - **Google Sheets** (and Google Drive).

## Install

1. Download [`dist/leadseek-studio.skill`](dist/leadseek-studio.skill).
2. Add it to Claude as a skill. If your organization allows uploading skills, upload it in Claude's skill settings.
3. In a new chat, ask Claude to "set up Leadseek Studio".

Claude checks your connectors, then asks a few questions:

- your niche
- where to search
- your Leadseek mode
- how many emails a day
- your search size and credit limit
- which Leadseek list to use
- when the daily run should happen
- your sign-off and postal address (optional)

Then it builds your sheet, your Studio page and both scheduled tasks, and does a first dry run so drafts are waiting for you.

## Daily use

1. Open Studio.
2. If a search is waiting, check the quote and approve it, or pick another city.
3. Read the drafts in the Outbox, edit or rewrite any, and approve them. They go out at 9:30 in each lead's time zone. Send now is also there.
4. Answer replies in Chats. For simple questions, Claude suggests three replies.

## How it stays safe

- **Credits:** searches only run after you approve the credit quote.
- **Sending:**
  - Only emails you approved are sent, word for word. A hash of the approved text is checked before sending.
  - Sending stops on weekends, US federal holidays, 24 Dec and 31 Dec.
  - The default daily cap is 30 emails.
- **Writing:** emails cite only facts Leadseek verified for that lead.
- **Opting out:** every email ends with an opt-out line. A "no" moves the lead to Lost and adds them to the do-not-contact list.
- **Your data:** each user gets their own copy, inside their own Claude account and Google Drive. Nothing is shared.

US cold email law (CAN-SPAM) expects a postal address in commercial email. Studio warns you until you add one. This isn't legal advice: check the rules where you are and where your leads are.

## Repo layout

| Path | What it is |
|---|---|
| `skill/SKILL.md` | The setup steps Claude follows |
| `skill/assets/studio-template.html` | The Studio page, with `__SHEET_ID__` and `__CITIES__` placeholders |
| `skill/assets/cities.json` | US cities of 50k+ people, with time zones, for search picks |
| `skill/assets/logo.png` | Studio logo |
| `skill/references/sheet-schema.md` | Tabs, columns and formulas of the Google Sheet |
| `skill/references/daily-run-prompt.md` | The weekday morning task |
| `skill/references/sender-prompt.md` | The sender task |
| `dist/leadseek-studio.skill` | The packaged skill to install |

To rebuild the package after changing the skill:

```sh
cd skill && zip -r ../dist/leadseek-studio.skill . -x '.*' && cd ..
```

## Version

0.1, December 2026. Tested end to end on one account so far.
