# Architecture

AIDesk uses a Flowise Agent Flow for conversation and draft management. A separate OTP service handles verification and submits confirmed ticket writes to Google Apps Script.

## Components

| Component | Role |
|---|---|
| User / Engineer | Provides ticket request, search query, update request, or OTP |
| AIDesk Chat UI | Public chat interface hosted at `www.aidesk.rest` |
| Flowise Agent Flow | Main workflow engine |
| OpenAI GPT-4o | Router, search responder, help assistant |
| OpenAI GPT-4o mini | Field extraction and validation tasks |
| OTP service | Generates and checks emailed codes, tracks pending requests, and submits verified ticket writes |
| Google Apps Script | Reads current tickets for Flowise search and writes verified drafts from the OTP service |
| Google Sheets | Ticket storage |
| SMTP relay | Sends OTP and notification emails |
| VPS | Hosting environment |
| Nginx | Reverse proxy and HTTPS entry point |

## Main routes

AIDesk begins by routing user input into one of these intents:

| Intent | Purpose |
|---|---|
| `general` | Help/user guide |
| `create` | Create a new support ticket |
| `edit` | Modify/update an existing ticket |
| `search` | Search or explain existing tickets |
| `otp_verify` | Verify OTP code |

## Data flow

1. User sends message to AIDesk.
2. LLM router classifies the message.
3. Flowise condition router sends the message to the relevant branch.
4. The create and modify branches merge fields from each message into the saved draft. On Modify, a follow-up containing only an email can complete a draft that already has a Case ID and changes.
5. Once the draft is ready, Flowise sends it to the OTP service. The service checks the recipient, issues a request ID, and delivers a code through the SMTP relay.
6. The user replies with the code. Flowise forwards it with the request ID and chat session to the OTP service.
7. The service checks the pending request, verifies the code, and submits the saved draft to Google Apps Script for writing to Google Sheets.
8. Flowise reports the result. A confirmed Modify write creates a new current revision under the same Case ID.

## Design principle

AIDesk is designed as a controlled AI workflow, not a free-form chatbot. The LLM is used for:

- routing,
- field extraction,
- validation support,
- search response summarization,
- user guidance.

Critical actions are guarded by deterministic logic such as:

- JSON extraction,
- field validation,
- OTP expiry,
- attempt limit,
- routing conditions,
- HTTP response handling.
