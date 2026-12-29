# n8n Missed-Call & Web-Form AI Lead Qualification + Calendar Booking

Production-ready, importable **n8n v1** workflow blueprint built for US / UK / EU / AU service businesses and automation agencies (HVAC, clinics, home services, B2B consultancies).

## Architecture

```mermaid
flowchart LR
    A["Webhook Trigger<br/>(Missed Call / Web Form)"] --> B["Normalize & Dedupe Key<br/>(Phone / Email / Hour)"]
    B --> C["AI Lead Qualifier<br/>(Strict JSON Output + 3x Retry)"]
    C --> D["Validate & Safe Fallback"]
    D -->|Qualified| E["Fetch Next Slots<br/>(Cal.com v2 API)"]
    E --> F["Compose 1-Click Booking SMS"]
    D -->|Needs Clarification| G["Send Instant SMS Follow-up<br/>(Twilio + 3x Retry)"]
    F --> G
    G --> H["Upsert Lead to CRM<br/>(HubSpot / GHL / Airtable)"]
    H --> I["Respond 200 OK"]
    E1["Global Error Trigger"] --> E2["Dead-Letter Ops Alert<br/>(Slack / Email Webhook)"]
```

## Production Reliability Patterns Included

- **Idempotent Lead Keys**: Normalizes E.164 phone numbers, strips whitespace, and builds a deterministic `dedupe_key` (`source:phone_or_email:YYYY-MM-DDTHH`) so duplicate webhook retries never double-text a prospect.
- **Strict Structured LLM Output + Graceful Fallback**: Forces `response_format: { type: "json_object" }` with 3× automatic retries and a safe JS parser fallback so a malformed AI response never breaks customer follow-up.
- **Real-Time Slot Availability**: Pulls live open slots from Cal.com v2 API before sending the booking link so the prospect sees immediate openings in their own timezone.
- **Dead-Letter Error Trigger**: Captures any unhandled node error and forwards workflow name, failing node, and exact error payload to an ops alert webhook.

## Quick Import

1. Open your self-hosted or Cloud **n8n** instance → **Workflows** → **Import from File**.
2. Select [`workflows/missed-call-form-ai-qualifier-booking.json`](workflows/missed-call-form-ai-qualifier-booking.json).
3. Configure credentials & environment variables:
   - `openAiApi` credential (or swap the HTTP Request endpoint for Anthropic / OpenRouter / Gemini)
   - `TWILIO_ACCOUNT_SID`, `TWILIO_FROM_NUMBER` + HTTP Basic Auth (`Account SID` / `Auth Token`)
   - `CAL_API_KEY`, `CAL_EVENT_TYPE_ID`, `CAL_BOOKING_URL`
   - `CRM_WEBHOOK_URL` (HubSpot / GoHighLevel / Airtable / Pipedrive)
   - `ALERT_WEBHOOK_URL` (Slack / Discord / Ops webhook)

## Need White-Label n8n / AI Automation Engineering?

Built by **PackCrop Dev** ([packcrop.com](https://packcrop.com) · [GitHub](https://github.com/sikuaiwuBoy)).  
Available for milestone-based white-label n8n builds, webhook/API integrations, and self-hosted automation pipelines (`support@packcrop.com` or [Fiverr](https://www.fiverr.com/s/zAzkgAK)).
