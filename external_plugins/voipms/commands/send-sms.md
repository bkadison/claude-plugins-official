---
description: Send an SMS message via VoIP.ms
argument-hint: <from_did> <to_number> <message>
---

# Send SMS via VoIP.ms

Send an SMS message through the VoIP.ms API:

1. Check that `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` environment variables are set. If either is missing, stop and instruct the user to configure them.

2. Parse arguments:
   - `from_did` - The 10-digit VoIP.ms DID number to send from (e.g., `5141234567`)
   - `to_number` - Destination phone number with country code (e.g., `15141234567` for a US/Canada number)
   - `message` - The SMS message text (max 160 characters for a single SMS segment)

3. If any arguments are missing, ask the user to provide:
   - Which DID to send from (suggest running `/list-dids` to see available numbers)
   - The destination number
   - The message content

4. Warn the user if the message exceeds 160 characters (it will be sent as multiple segments, which may incur additional charges).

5. Call the VoIP.ms REST API:
   ```
   GET https://voip.ms/api/v1/rest.php?api_username={VOIPMS_USERNAME}&api_password={VOIPMS_API_PASSWORD}&method=sendSMS&did={from_did}&dst={to_number}&message={url_encoded_message}
   ```

6. Report the result:
   - On success: confirm the message was sent, show the `sms` ID returned
   - On error: explain the error code and how to resolve it
     - `did_not_available` - The DID is not SMS-enabled or doesn't belong to the account
     - `invalid_dst` - Destination number format is incorrect (must include country code)
     - `message_too_long` - Message exceeds limits
