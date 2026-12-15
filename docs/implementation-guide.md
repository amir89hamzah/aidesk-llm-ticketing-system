# Implementation Guide

This guide explains how someone can rebuild the same concept without using the production secrets.

## 1. Prepare storage

Create a Google Sheet with columns similar to:

```text
case_id
created_at
updated_at
engineer_email
site
system
pic
problem_title
action_description
start_date
end_date
current
version
status
```

Recommended design:

- Keep only latest row as `current = yes`, or
- Store revision rows and mark latest version as current.

## 2. Create Google Apps Script endpoint

Build a simple HTTP endpoint that supports actions such as:

- `create_ticket`
- `modify_ticket`
- `search_ticket`

Expected behavior:

- Create: generate/accept a case ID and append ticket row.
- Modify: add new latest revision or update latest row depending on design.
- Search: return rows as JSON.
- Return structured success/error response.

Example response shape:

```json
{
  "success": true,
  "case_id": "CASE-20260110-001",
  "message_user": "Ticket created successfully."
}
```

## 3. Create SMTP relay

The OTP service uses the SMTP relay to deliver messages for these events.

- OTP email,
- create success email,
- modify success email.

Example API shape:

```json
{
  "to": "engineer@example.com",
  "subject": "Your AIDesk OTP",
  "text": "Your OTP is 123456. It will expire in 5 minutes."
}
```

## 4. Build Flowise Agent Flow

Core Flowise branches:

1. Router
2. Create ticket
3. Modify ticket
4. Search ticket
5. OTP verification
6. Help/general guide

Use LLM nodes for:

- intent classification,
- field extraction,
- user-facing search response,
- help assistant.

Use JavaScript nodes for:

- merging state,
- validating dates,
- retaining the case ID and change list when a Modify follow-up supplies only an email,
- interpreting the OTP service response,
- preparing JSON-safe payloads.

Use HTTP nodes for:

- ticket searches through Google Apps Script,
- issuing and verifying OTP requests through the OTP service.

## 5. Add OTP control

For each create or modify operation, send the chat session, operation and collected draft to the OTP service. The service retains the draft and delivers the generated code by email. Flowise keeps the returned request ID and status in flow state. The sample shows the issue request for a ticket update. [Example request](../samples/otp-payload.example.json)

When the engineer replies with the code, send the session, request ID and submitted code to the verification service. The service enforces the five-minute expiry and attempt limit and submits the associated draft to Apps Script on successful verification. Flowise checks the returned request ID, completion status and case ID before reporting success. If the write outcome is uncertain, check the ticket before trying again.

## 6. Deploy

Suggested deployment:

1. Run Flowise in Docker.
2. Put Nginx in front of Flowise.
3. Point domain to VPS.
4. Configure HTTPS.
5. Keep `.env` out of Git.
6. Test create, search, modify, OTP expired, OTP wrong, and OTP locked cases.

## 7. Test cases

Minimum test set:

- Create ticket with all fields.
- Create ticket with missing fields.
- Create ticket with invalid email.
- OTP correct.
- OTP wrong once.
- OTP wrong three times.
- OTP expired.
- Search by case ID.
- Search by site/system/PIC.
- Modify a test ticket by sending its case ID and site change first, then supplying only the engineer email. Verify the OTP request uses the same case and change. After verification, check that the previous row is marked `current = no` and the updated row is marked `current = yes`.
- Modify ticket with missing case ID.
