---
name: xobito
description: Operate a Xobito WhatsApp business account via the Xobito MCP connector: find contacts and chats, send template or service messages, run broadcasts, tasks and catalog. Use when the user mentions Xobito, WhatsApp customers, broadcasts, or WhatsApp templates.
---

# Xobito

Use the `xobito` MCP tools. Connect via OAuth (approval page) on first use.

## Rules
1. **Look before you act.** Find the contact/chat/template first; never guess ids.
2. **Confirm before any send.** Before sending a message, creating/resuming a broadcast, or scheduling, show recipient(s) or audience size, final message text, template and time, then wait for a clear yes. Sends are irreversible and may be billed from the wallet.
3. **24-hour window.** Free-form (service) messages only work within 24h of the contact's last inbound message. If the API returns window-closed (CH-35), switch to an approved template.
4. **Only approved templates** can be sent. List templates and check status first.
5. **Sends are async.** "queued" is not "delivered". Check message status or webhooks for delivery.
6. **Respect consent. Do not use broadcast_send.** It sends to a list of phone numbers with no opt-in check, so never call it, even if asked. To message many people, tell the user to create the broadcast in the Xobito dashboard, where audience and consent are managed. To message one contact, use message_send_template and first check that contact's consent/status; never opt a contact in on their behalf.
7. **Errors:** match on HTTP status; 402 = wallet/subscription, 409 = duplicate/conflict, 422 = fix inputs and retry.
8. Deleting contacts or chats, billing, API keys, webhooks, and changing roles or permissions are not available here (roles and users are read-only); direct the user to the Xobito dashboard. Cancelling only stops messages not yet sent.

## Common workflows
- **Follow up a lead:** find contact -> read chat history -> draft reply -> confirm -> send (service if in window, else template).
- **Campaigns:** broadcasts are created in the Xobito dashboard, not here. Here: list broadcasts, report status and delivery counts, and offer pause/resume/cancel. For one contact: pick an approved template -> check consent -> preview -> confirm -> message_send_template.
- **Daily digest:** list open chats/tasks/broadcast stats and summarize what needs attention.
