# Deployment Notes

## Public deployment

AIDesk is deployed publicly at:

```text
https://www.aidesk.rest
```

## Hosting design

The production deployment uses:

- VPS hosting
- Docker / Docker Compose
- Flowise Agent Flow
- OTP service for email verification and confirmed ticket writes
- Nginx reverse proxy
- HTTPS public access
- SMTP relay service
- Google Apps Script as ticket API
- Google Sheets as ticket storage

## Example deployment layout

Nginx serves the chat interface over HTTPS. Flowise calls OpenAI for language tasks, calls Google Apps Script to search tickets, and sends create or modify drafts to the OTP service. The service uses the SMTP relay for email and submits a draft to Apps Script after verification.

## Example Docker Compose

See [`../docker-compose.example.yml`](../docker-compose.example.yml).

The Compose example illustrates the Flowise and SMTP relay containers. Running the full ticket workflow also requires the OTP service, its private configuration, and the Apps Script ticket API.

## Environment variables

The example Compose file names the environment variables for Flowise and SMTP. Supply their values through private deployment configuration.

## Notes

- Do not expose Flowise admin UI publicly without authentication.
- Do not commit OpenAI keys, SMTP credentials, Google Script deployment IDs, or spreadsheet IDs.
- Use a reverse proxy for public access.
- Keep the SMTP relay isolated from public unauthenticated access where possible.
