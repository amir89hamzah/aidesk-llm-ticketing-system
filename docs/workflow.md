# Workflow

## 1. General / Help flow

Purpose:

- Explain what AIDesk can do.
- Guide users on how to create, search, or modify tickets.
- Explain OTP behavior and email validation rules.

Main nodes:

- `LLM_5`
- Direct reply nodes

## 2. Create ticket flow

Purpose:

Create a new engineering support ticket from natural-language input.

High-level steps:

1. User asks to create a ticket.
2. Router detects `create`.
3. `LLM_1` extracts ticket fields.
4. JavaScript nodes merge new input with existing draft state.
5. Date normalization/validation runs.
6. `LLM_Checker2` checks required fields.
7. If fields are missing, AIDesk asks for the missing fields.
8. Flowise submits the completed draft to the OTP service, which checks the recipient and emails a code through the SMTP relay.
9. The user replies in the same chat. Flowise forwards the reply for verification.
10. After verifying the code, the service submits the saved draft to Google Apps Script. Flowise reports success when the service confirms the write.

Required fields:

- engineer_email
- system
- site
- pic
- problem_title
- action_description
- start_date
- end_date

## 3. Modify / update ticket flow

Purpose:

Modify an existing ticket while keeping control and traceability.

High-level steps:

1. User asks to modify/update an existing `case_id`.
2. Router detects `edit`.
3. `LLM_3` extracts the case ID, engineer email, and changes supplied in the current message.
4. `JS_AllInOne_Draft3` merges those values with the saved draft and sets its readiness flag. `JS_NVDates_Modify` normalizes dates.
5. `LLM_Checker3` summarizes the draft. `OTP_Router_3` uses the readiness value from JavaScript to route the request.
6. Once the draft is ready, Flowise sends it to the OTP service. The user receives a code by email and replies in the same chat.
7. After verification, the service submits the change to Google Apps Script. The previous row becomes `current = no`, and the new revision carries the same Case ID with `current = yes`.

For example, a user can send `Modify ticket CASE-20260110-001. Change site to Test Bench B.` and then reply with just their engineer email. The draft retains the Case ID and the requested site change across those messages.

Allowed modification fields:

- site
- pic
- problem_title
- action_description
- start_date
- end_date

## 4. Search ticket flow

Purpose:

Allow the user to search, view, summarize, or calculate information from tickets.

High-level steps:

1. User asks to search or view tickets.
2. Router detects `search`.
3. HTTP search request is sent to Google Apps Script.
4. Current/latest ticket rows are returned.
5. `LLM_4_SearchResponder` explains only the relevant result.

Search behavior:

- case ID has highest priority,
- person names may match `engineer_email` or `pic`,
- equipment names may match `system`, `problem_title`, or `action_description`,
- site names filter by `site`,
- if data is missing, the bot says so instead of guessing.

## 5. OTP verification flow

Purpose:

Protect create/modify actions from accidental or unauthorized commits.

Behavior:

- The service generates a six-digit code valid for five minutes and sends it to the eligible recipient.
- Flowise tracks the service request ID, scope, and status. When the user enters the code, Flowise forwards it in the context of the pending request and chat session.
- The service enforces expiry and locks the request after three incorrect attempts. A successful verification authorizes one write for the saved draft.
- The chat shows success only when the service returns a completed result for that request. If the write outcome is uncertain, it is reported separately.

OTP scopes:

- `create`
- `modify_update`
