---
name: daily-summary
description: A short daily WeAreSMS round-up of credits, recent campaigns and their results, replies waiting and opt-outs. Use when the person asks how their texts are doing, for a daily or weekly SMS summary, or "what happened in WeAreSMS today?".
---

# Daily WeAreSMS summary

Read-only: uses the `wearesms` MCP tools and changes nothing.

## Gather

1. `get_credit_balance`: credits left, used and bought.
2. `get_account_summary` with `days: 1` (or 7 for a weekly summary): campaigns, messages sent, replies, reply rate, opt-outs, credits used.
3. `list_campaigns`: campaigns sent or scheduled in the period. For each one sent, `get_campaign_report`.
4. `list_conversations`: conversations waiting for a reply.

## Write it up

Keep it to one short screen, plain words, figures exact as the tools gave them:

- **Credits**: left now, used in the period. If they will run out soon at this rate, say roughly when.
- **Campaigns**: each one with sent, replies, reply rate and opt-outs; anything scheduled next, with its UK time.
- **Inbox**: how many people are waiting for a reply, oldest first, with one line each.
- **Watch out for**: opt-outs higher than usual, a campaign with failed sends, or low credits.

End with at most two suggested next steps (for example "reply to the 3 people waiting", using the reply-to-leads skill). Don't send anything from this summary.
