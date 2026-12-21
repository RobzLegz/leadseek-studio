# Leadseek Studio sheet

One Google Sheet per user. Studio, the daily run and the sender all read and write it. Create it with Google Drive `create_file` (mimeType `application/vnd.google-apps.spreadsheet`), then one Sheets `update_spreadsheet` call: rename Sheet1 (sheetId 0) to Settings, set the spreadsheet timeZone to the user's zone and locale en_US, and add sheets 1 to 8 with these titles. Freeze row 1 on every tab. Header row: bold Arial, white on #0A0F16. Columns that hold ids (lead id, thread id, message id, outbox id, search id, mode id) get the TEXT number format; Send log B and O and Daily stats A get yyyy-mm-dd; Experiments O:P get 0.0%.

Write every row with `update_values` (it parses dates and formulas), never `append_values`. Prefix values like 0,3,6 or 09:30 or numeric-looking ids with an apostrophe.

## 0 Settings (A Key, B Value, C What it controls)

Rows in this order (Studio finds them by key, so order only matters for humans):

| Key | Value |
|---|---|
| niche | Google Maps search term, e.g. HVAC contractor |
| country | United States |
| states | comma-separated states, blank for any |
| cities | comma-separated cities, blank for any |
| min_city_population | 50000 |
| mode_id | scoring profile id ('-prefixed) |
| mode_name | scoring profile name |
| credits_per_lead | from list_scoring_profiles |
| search_size | businesses per search |
| credit_ceiling_monthly | blank for none |
| list_id | Leadseek list id ('-prefixed) |
| list_name | Leadseek list name |
| new_emails_per_day | default 10 |
| daily_send_cap | 30 |
| pool_refill_multiplier | 2 |
| min_score | 65 |
| email_statuses_ok | valid,role_based |
| followup_days | '0,3,6 |
| followup_count | 2 |
| lost_after_days | 3 |
| send_local_time | '09:30 |
| user_timezone | IANA zone |
| daily_run_local_time | e.g. '08:40 |
| sender_name, signoff, company, offer, postal_address | from setup (optional) |
| optout_line | Not relevant? Reply 'no' and I won't email again. |
| gmail_address | the connected Gmail address |
| tone, length, language | friendly, short, English |
| skip_dates | '-prefixed comma list: US federal holidays for this year and next, plus 24 Dec and 31 Dec |
| studio_url | filled after the page is created |
| last_daily_run, last_reply_check | blank |

## 1 Instructions
Added | Instruction | Source | Active (Y/N)

Seed rows (Source "Cold email playbook", Active Y):
- Subject lines are 2 to 4 words, lowercase, specific to the business, and sound like a person wrote them. No caps, no emojis, no fake Re:.
- One finding per email. Save other findings for the follow-ups.
- Never quote a raw score ("your site scores 23"). Describe what a customer experiences instead.
- No links in the first email.
- Follow-up 1 adds a second finding in one sentence. Follow-up 2 offers proof or a mockup and closes politely.

## 2 Experiments
Id | Variable | Version A | Version B | Hypothesis | Start | End | Status | A prospects | B prospects | A replies | B replies | A positive | B positive | A reply rate | B reply rate | Winner | Notes

Row r formulas (I to P):
- I: =COUNTIFS('Send log'!$H:$H,$Ar,'Send log'!$I:$I,"A",'Send log'!$J:$J,"initial",'Send log'!$R:$R,"N")
- J: same with "B"
- K, L: add ,'Send log'!$N:$N,"Y"
- M, N: add ,'Send log'!$P:$P,"positive"
- O: =IF(Ir=0,0,Kr/Ir)   P: =IF(Jr=0,0,Lr/Jr)

Seed EXP-1, Variable CTA, Status live: Version A = the user's current ask (from Leadseek outreach details, or "Offer to help with their website"), Version B = "Want me to send a 2-minute video of what I'd change?" (adapt the noun to their offer), Hypothesis "A small yes/no ask gets more replies than a general offer".

## 3 Outbox
Outbox id | Created (UTC) | Lead id | Business | Email | City | State | Lead time zone | Step | Experiment | Version | Subject | Body | Status | Send at (UTC) | Approved at (UTC) | Approved hash | Thread id | Reply-to message id | Finding used | Sent at (UTC) | Error

Status: draft, approved, sent, discarded, failed, cancelled. Approved hash = SHA-256 hex of email + "\n" + subject + "\n" + body. For follow-ups the daily run puts the due date (YYYY-MM-DD) in Send at; Studio replaces it with the exact UTC time on approval.

## 4 Send log
Sent at (UTC) | Sent date | Lead id | Business | Email | City | State | Experiment | Version | Step | Subject | Thread id | Message id | Replied | Reply date | Reply class | Bounced | Pre-Studio | Outbox id

Step: initial, fu1, fu2..., reply. Replied, Reply date, Reply class (positive, question, negative, other, bounce) and Bounced live on the lead's initial row. Leads emailed before Studio are imported with Pre-Studio = Y.

## 5 Replies
Message id | Received (UTC) | Lead id | Business | Email | Thread id | Snippet | Class | Suggestions (JSON) | Status | Handled at (UTC) | Stage change

## 6 Searches
Ref | Proposed (UTC) | Niche | City | State | Mode id | Size | Quote (credits) | Status | Search id | Approved at (UTC) | Found | Qualified | Added | Notes

Status: proposed, running, added.

## 7 Do-not-contact
Email or domain | Business | Reason | Date | Lead id

## 8 Daily stats
Date | New sent | Follow-ups sent | Replies | Positive | Bounces | Pool size | Leads added | Drafts created

Row r: B =COUNTIFS('Send log'!$B:$B,$Ar,'Send log'!$J:$J,"initial"), C same with "fu*", D =COUNTIFS('Send log'!$O:$O,$Ar,'Send log'!$N:$N,"Y"), E same with $P:$P,"positive", F same with $Q:$Q,"Y". G to I are typed by the daily run.
