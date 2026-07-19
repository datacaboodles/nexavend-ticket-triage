# NexaVend Ticket Triage

An AI-powered automation that classifies incoming support tickets by category and urgency, logs every ticket for tracking, and sends real-time email alerts for urgent cases — built for NexaVend, a vending machine servicing company.

## Why this exists

Support teams waste time manually reading and prioritizing every incoming ticket. This workflow automatically classifies each ticket the moment it arrives, so urgent issues (like a broken machine) get flagged immediately instead of sitting in a queue behind routine requests (like a restock).

## How it works

```
Webhook → Edit Fields → Groq LLM Classifier → Google Sheets Log → If (urgent?) → Gmail Alert
```

1. **Webhook** — receives a new ticket as JSON (`ticket_id`, `customer_name`, `ticket_text`)
2. **Edit Fields** — normalizes the incoming data into a consistent shape
3. **Groq LLM Chain** (Llama 3.3 70B) — classifies the ticket into a category (`mechanical_fault`, `payment_issue`, `restocking_request`, `general_inquiry`) and urgency (`urgent` / `normal`)
4. **Google Sheets** — logs every ticket with its classification for record-keeping
5. **If node** — checks whether the ticket was classified urgent
6. **Gmail** — sends an immediate email alert, but only for urgent tickets

## Example

**Input:**
```json
{
  "ticket_id": "T-004",
  "customer_name": "Neha Gupta",
  "ticket_text": "Vending machine at Dwarka sector 12 completely stopped working, screen is blank, urgent fix needed"
}
```

**AI classification output:**
```json
{"category": "mechanical_fault", "urgency": "urgent"}
```

Result: logged to sheet, urgent email alert fired automatically.

## Tech stack

- **n8n** — workflow orchestration
- **Groq API** (Llama 3.3 70B Versatile) — ticket classification
- **Google Sheets API** — ticket logging
- **Gmail API** — urgent ticket alerting

## Setup

This repo contains the exported workflow JSON with placeholder values for all account-specific fields (webhook path, credential IDs, sheet ID, alert email). To run this yourself:

1. Import `NexaVend_Ticket_Triage.json` into your own n8n instance
2. Replace the placeholder fields with your own Groq API key, Google Sheets document, and Gmail account
3. Activate the workflow and send a test POST request to the webhook URL

## Notes on scaling

This was built and tested as a portfolio/demo project at low volume. For production use at high ticket volume (e.g. 100k+/day), the natural next steps would be:

- Move from Google Sheets to a real database (e.g. Postgres) for logging, since Sheets has row/write-rate limits
- Run n8n in queue/worker mode instead of single-instance execution
- Add authentication to the webhook endpoint instead of leaving it open
- Batch or rate-limit Groq API calls to stay within provider rate limits
- Add retry/dead-letter handling for failed classifications
