---
name: reply-to-leads
description: Work through WeAreSMS inbox replies, sort out which need an answer, and draft and send replies one at a time with the person's approval. Use when the person asks to check SMS replies, answer leads or customers who texted back, or clear the inbox.
---

# Reply to leads in the WeAreSMS inbox

Uses the `wearesms` MCP tools. Every reply is previewed and sent only after the person says yes.

## 1. See who is waiting

`list_conversations` lists recent conversations. Start with the newest that are waiting for a reply. For each, `read_conversation` gives the messages in order; `get_contact` gives who it is.

Sort them for the person in a short list:
- **Needs a reply**: a question, interest, a booking or order request.
- **No reply needed**: "thanks", "ok", an emoji.
- **Opted out**: STOP and similar. WeAreSMS has already opted them out; never text them again. `get_opt_out_status` confirms it.
- **Needs a human**: complaints, refunds, anything legal, medical or about money. Flag these to the person; don't draft an answer.

## 2. Draft each reply

- Short and plain, in the business's voice, answering only what they asked.
- Use only facts the person gave you or the conversation shows. Never invent prices, stock, dates or promises; ask the person instead.
- No new marketing in a reply to a question.

## 3. Preview, then send

For each reply, one at a time:
1. `preview_reply` with the conversation and text. It shows the final text, sender and credits. Nothing is sent.
2. Show the person the conversation's last message and your reply.
3. Only after a clear yes, `send_reply` with the `previewId`. If they change it, preview again.

Finish with a one-line summary: how many answered, skipped, opted out, and flagged for a human.

If `preview_reply` or `send_reply` is missing, the connection is read-only: give the person the drafts to send themselves from the WeAreSMS inbox.
