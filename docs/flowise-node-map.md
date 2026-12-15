# Flowise Node Map

The active flow has **59 nodes** and **55 edges**. The inventory includes three sticky notes and preserves duplicate labels from the canvas.

## Node inventory

| Label | Type | Model | Category |
|---|---|---|---|
| `Start` | Start | - | Agent Flows |
| `LLM_0` | LLM | gpt-4o | Agent Flows |
| `JSON_intent` | Tool | - | Agent Flows |
| `Router_1` | Condition | - | Agent Flows |
| `LLM_1` | LLM | gpt-4o-mini | Agent Flows |
| `Sticky Note` | StickyNote | - | Agent Flows |
| `LLM_3` | LLM | gpt-4o-mini | Agent Flows |
| `LLM_4_SearchResponder` | LLM | gpt-4o-mini | Agent Flows |
| `LLM_5` | LLM | gpt-4o-mini | Agent Flows |
| `LLM_Checker2` | LLM | gpt-4o-mini | Agent Flows |
| `Router` | Condition | - | Agent Flows |
| `Sticky Note (1)` | StickyNote | - | Agent Flows |
| `JS_GenerateOTP` | CustomFunction | - | Agent Flows |
| `JSON_otp_code` | Tool | - | Agent Flows |
| `AskOTP` | DirectReply | - | Agent Flows |
| `AskMoreInfo` | DirectReply | - | Agent Flows |
| `JS_Read_VerifyOTP` | CustomFunction | - | Agent Flows |
| `OTP_Result` | Condition | - | Agent Flows |
| `Reply_OTP_Verify` | DirectReply | - | Agent Flows |
| `JSON_otp_attempts` | Tool | - | Agent Flows |
| `JSON_otp_status_message` | Tool | - | Agent Flows |
| `JSON_otp_last_entered` | Tool | - | Agent Flows |
| `JSON_otp_verified` | Tool | - | Agent Flows |
| `JSON_otp_status` | Tool | - | Agent Flows |
| `JSON_otp_code` | Tool | - | Agent Flows |
| `JSON_otp_expires_at` | Tool | - | Agent Flows |
| `OTP_intent` | Condition | - | Agent Flows |
| `Error_Intent` | DirectReply | - | Agent Flows |
| `JS_OTP_Scope` | CustomFunction | - | Agent Flows |
| `Create_Success` | DirectReply | - | Agent Flows |
| `JS_Cleanup1` | CustomFunction | - | Agent Flows |
| `JS_AllInOne_Draft3` | CustomFunction | - | Agent Flows |
| `LLM_Checker3` | LLM | gpt-4o | Agent Flows |
| `OTP_Router_3` | Condition | - | Agent Flows |
| `JS_OTP_Scope_3` | CustomFunction | - | Agent Flows |
| `Reply_Verify_3` | DirectReply | - | Agent Flows |
| `JSON_otp_code (1)` | Tool | - | Agent Flows |
| `JSON_otp_expires_at (7)` | Tool | - | Agent Flows |
| `AskOTP_3` | DirectReply | - | Agent Flows |
| `JS_GenerateOTP_3` | CustomFunction | - | Agent Flows |
| `JS_Cleanup2` | CustomFunction | - | Agent Flows |
| `Modify_Success` | DirectReply | - | Agent Flows |
| `HTTP_Search` | HTTP | - | Agent Flows |
| `Create_SendOTP` | HTTP | - | Agent Flows |
| `Modify_SendOTP` | HTTP | - | Agent Flows |
| `sanitize_create_sendOTP` | CustomFunction | - | Agent Flows |
| `JS_JSONSafeForHttp` | CustomFunction | - | Agent Flows |
| `Sticky Note` | StickyNote | - | Agent Flows |
| `JS_AllInOne_CreateDraft` | CustomFunction | - | Agent Flows |
| `JS_NormalizeValidateDates_Create` | CustomFunction | - | Agent Flows |
| `JS_NVDates_Modify` | CustomFunction | - | Agent Flows |
| `JS_Read_CreateOTP` | CustomFunction | - | Agent Flows |
| `Create_OTP_Sent` | Condition | - | Agent Flows |
| `Create_OTP_Status` | DirectReply | - | Agent Flows |
| `JS_Read_ModifyOTP` | CustomFunction | - | Agent Flows |
| `Modify_OTP_Sent` | Condition | - | Agent Flows |
| `Modify_OTP_Status` | DirectReply | - | Agent Flows |
| `HTTP_VerifyOTP` | HTTP | - | Agent Flows |
| `JS_Prepare_VerifyOTP` | CustomFunction | - | Agent Flows |

## Main logical groups

### Routing

`Start` persists flow state across messages in the same conversation. `LLM_0` classifies the current message, `JSON_intent` extracts the intent, and `Router_1` selects general help, create, modify, search, or OTP verification. For an email-only follow-up, the routing prompt uses the previous intent to choose between create and modify.

### Create ticket

- `LLM_1` extracts ticket fields. `JS_AllInOne_CreateDraft` merges them into the draft, and `JS_NormalizeValidateDates_Create` checks and normalizes the dates.
- `Router` checks the `LLM_Checker2` response for `TICKET_COMPLETE`. An incomplete draft goes to `AskMoreInfo`.
- The complete branch passes through `JS_OTP_Scope`, `JS_GenerateOTP` and the JSON extractors to `sanitize_create_sendOTP`. `Create_SendOTP` submits the draft to the OTP service.
- `JS_Read_CreateOTP` records the request ID and delivery status. `Create_OTP_Sent` routes a confirmed pending request to `AskOTP` and other outcomes to `Create_OTP_Status`.

### Modify / update ticket

- `LLM_3` extracts the case ID, engineer email, and requested changes from the current message. `JS_AllInOne_Draft3` retains the previous case ID and email when the extractor omits them, merges changes, and sets the readiness token. This allows a follow-up to supply a single missing field.
- `JS_NVDates_Modify` normalizes changes involving dates. `LLM_Checker3` prepares the user-facing summary. `OTP_Router_3` reads `draft3_ready_token` from flow state and routes an incomplete draft to `Reply_Verify_3`.
- The ready branch passes through `JS_OTP_Scope_3`, `JS_GenerateOTP_3` and the JSON extractors to `JS_JSONSafeForHttp`. `Modify_SendOTP` submits the change request to the OTP service.
- `JS_Read_ModifyOTP` records the request ID and delivery status. `Modify_OTP_Sent` routes a confirmed pending request to `AskOTP_3` and other outcomes to `Modify_OTP_Status`.

### OTP verification and ticket write

The OTP service generates and emails the code. The legacy nodes named `JS_GenerateOTP` and `JS_GenerateOTP_3` return empty code fields. Flowise retains the request ID so that verification can refer to the same ticket operation.

- On the next verification message, `JS_Prepare_VerifyOTP` extracts the submitted code. `HTTP_VerifyOTP` calls the service with the session, request ID, and candidate code.
- `JS_Read_VerifyOTP` checks for a completed ticket write with a matching request ID, recognized scope, and returned case ID. JSON extractors update the verification state. `OTP_Result` sends unsuccessful or unconfirmed outcomes to `Reply_OTP_Verify`.
- On success, `OTP_intent` routes create through `JS_Cleanup1` to `Create_Success`, or modify through `JS_Cleanup2` to `Modify_Success`. The fallback branch goes to `Error_Intent`.

### Search and user guide

`HTTP_Search` retrieves ticket data and `LLM_4_SearchResponder` explains the result. The general branch uses `LLM_5` to answer questions about using the chatbot.
