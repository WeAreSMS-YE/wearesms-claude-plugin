---
name: sms-campaign
description: Plan, check and send a UK-compliant SMS campaign through WeAreSMS. Use when the person wants to text their customers or a list, run an offer or announcement by SMS, schedule a campaign, or asks "send a text to my VIP list".
---

# Send a compliant SMS campaign with WeAreSMS

Uses the `wearesms` MCP tools. Nothing is sent until the person has seen the preview and said yes.

## 1. Understand the campaign

Ask only for what is missing:
- **What it says**: the offer or news, any link, when it ends.
- **Who gets it**: a list or segment. `list_lists` and `list_segments` show what exists. For a new group, `list_segment_fields` then `count_segment` shows how many match before anything is saved.
- **When**: now, or a UK date and time.
- **Which sender**: `list_senders` shows approved sender names and numbers.

## 2. The words

The person writes the message by default. If they ask for help, use `draft_campaign_copy` (if it is available) with their brief, show the drafts with their length and credits, and let them pick or edit. Never swap their text for a draft without asking.

Keep to UK rules (PECR):
- Marketing texts only to people who agreed to receive them.
- Say who it is from, usually by starting with the business name.
- End marketing with an opt-out line, for example "Reply STOP to opt out".
- Send between 8am and 9pm UK time.
- No health or money claims ("cures", "guaranteed returns"), no public link shorteners (bit.ly and similar), no CAPITALS or "!!!".

Run `check_message` on the final text (with `kind` and `sendAt`) and show what it found. Fix anything marked high together with the person.

## 3. Cost

`get_credit_balance` shows credits left. One credit is one SMS part per person: up to 160 characters is one part; emoji or special characters make parts shorter. The preview gives the exact credits.

## 4. Preview, then send

1. `preview_campaign` with the name, lists or segments, text and `sendAt`. It shows the recipients, credits, warnings and anything that would stop it. Nothing is sent.
2. Show the person: who, how many, when, the exact text, the credits and every warning.
3. Only after a clear yes, call `send_campaign` with the `previewId`. If they want changes, preview again.
4. Afterwards, `get_campaign` and later `get_campaign_report` show how it went. A scheduled campaign can be moved with `reschedule_campaign` or stopped with `cancel_campaign`, which returns its credits.

If the send tools are missing, the connection is read-only: tell the person that sending needs the messaging permission when they connect WeAreSMS.
