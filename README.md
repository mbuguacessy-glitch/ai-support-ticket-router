# Intelligent Support Ticket Router

## What this does
Automatically reads, classifies, and routes every incoming support email
within 10 seconds of arrival. Urgent issues go to Slack immediately.
Standard tickets are queued in Airtable. Common questions are
auto-responded to with no human involvement.

## The problem it solves
Mixed support inboxes bury urgent issues under routine ones.
Manual triage takes time and is inconsistent. Customers wait hours
for responses. This pipeline routes every email correctly in under
10 seconds — any time of day or night.

## Measurable result
- Time to first triage: from hours → under 10 seconds
- Auto-resolved tickets (FAQs): approximately 30% — zero human effort
- Routing accuracy during testing: [your accuracy %]
- All tickets logged in Airtable with full audit trail

## Tools used
- n8n Cloud (workflow automation and routing)
- Claude API — claude-sonnet-4-5 (email triage and classification)
- Gmail (email trigger and auto-reply)
- Airtable (ticket logging and audit trail)
- Slack (urgent alerts and standard queue notifications)

## How it works
1. New email arrives in support inbox — n8n detects within 1 minute
2. Claude reads the email and returns: category, urgency, routing
   decision, sentiment, summary, and suggested reply — as JSON
3. Switch node routes to one of three paths:
   - Urgent: immediate Slack alert to #support-urgent
   - Standard: Airtable record + Slack notification with suggested reply
   - Auto-respond: Claude's reply sent directly via Gmail + Airtable log
4. All tickets logged in Airtable regardless of path taken

## Error handling
If routing fails, an immediate Slack alert AND email are sent
to the team with explicit instructions to check the support inbox
manually. Failed tickets are logged in Airtable with status
"routing-failed" so nothing is ever lost.

## Human-in-the-loop design
Complex complaints and account issues always go to a human.
Auto-respond is limited to clearly answerable FAQ questions only.
All auto-sent replies are BCC'd and logged for audit purposes.

<img width="1354" height="557" alt="Intelligent Support Ticket Router" src="https://github.com/user-attachments/assets/64d0f4a4-2cef-4020-87d0-8a92bd9857f3" />
<img width="1346" height="542" alt="support_tickets" src="https://github.com/user-attachments/assets/db8a6334-92e1-480a-92e2-5031fde5934e" />


Complex complaints and account issues always go to a human.
Auto-respond is limited to clearly answerable FAQ questions only.
All auto-sent replies are BCC'd and logged for audit purposes.
