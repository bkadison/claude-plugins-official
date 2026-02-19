---
name: voipms-api
description: Expert knowledge for interacting with the VoIP.ms REST API. Use when the user wants to manage DID numbers, send SMS messages, check account balances, retrieve call records, manage sub-accounts, or perform any VoIP.ms account operation.
---

# VoIP.ms REST API Integration

## Authentication

All VoIP.ms API requests require two credentials:

- **Username**: The email address associated with the VoIP.ms account
- **API Password**: A dedicated API password set in the VoIP.ms portal (different from the account login password)

Retrieve credentials from environment variables:
```
VOIPMS_USERNAME   - VoIP.ms account email
VOIPMS_API_PASSWORD - API password from https://voip.ms/m/api.php
```

## Base URL and Request Format

All API calls use a single REST endpoint with query parameters:

```
https://voip.ms/api/v1/rest.php
```

Every request must include:
- `api_username` - Account email
- `api_password` - API password
- `method` - The API function to call

Responses are JSON with a `status` field (`success` or error code) and function-specific data fields.

### Example curl request
```bash
curl "https://voip.ms/api/v1/rest.php?api_username=${VOIPMS_USERNAME}&api_password=${VOIPMS_API_PASSWORD}&method=getBalance"
```

## Key API Methods by Category

### Account
- `getBalance` - Get current account balance (`balance`, `balance_post_tax`)
- `getIP` - Get the server IP address for SIP registration

### DID Numbers
- `getDIDsInfo` - List all DID numbers on account; filter by `did` param
- `getDIDCountries` - List countries where DIDs are available
- `getDIDStates` - List states/provinces for a country
- `getDIDCities` - List cities for a state
- `searchDIDsByAreaCode` - Search available DIDs by area code (`query` param)
- `orderDID` - Purchase a DID number (`did`, `routing`, `pop`, `dialtime`, `cnam`, `billing_type`)
- `cancelDID` - Cancel a DID number (`did`)
- `setDIDInfo` - Update DID settings (`did`, plus optional routing/voicemail/POP params)

### SMS / Messaging
- `sendSMS` - Send an SMS message (`did`, `dst`, `message`)
- `getSMS` - Retrieve SMS messages (`did`, `from`, `to`, optional `contact`, `type`, `all`)
- `deleteSMS` - Delete an SMS message (`id`)
- `getSMSShortCode` - Get SMS short code information

### Sub-accounts
- `getSubAccounts` - List all sub-accounts (`account` optional filter)
- `createSubAccount` - Create a new sub-account
- `delSubAccount` - Delete a sub-account (`id`)

### CDR (Call Detail Records)
- `getCDR` - Retrieve call records (`date_from`, `date_to`, `timezone`, `answered`, `noanswer`, `busy`, `failed`)
- `getCDRFiltered` - Filtered CDR results

### Voicemail
- `getVoicemails` - List voicemail boxes
- `getVoicemailMessages` - List messages in a voicemail box (`mailbox`)
- `getVoicemailMessageFile` - Download a voicemail message audio file
- `deleteVoicemailMessage` - Delete a voicemail message (`mailbox`, `folder`, `message_num`)

### Call Recordings
- `getCallRecordings` - List call recordings (`date_from`, `date_to`, `timezone`)
- `getCallRecording` - Get details and download URL for a specific recording (`uniqueid`)
- `deleteCallRecording` - Delete a call recording (`uniqueid`)

### Ring Groups & IVR
- `getRingGroups` - List ring groups
- `createRingGroup` - Create a ring group
- `getRingGroup` - Get ring group details (`ringgroup`)
- `setRingGroup` - Update a ring group

### Caller ID (CNAM)
- `getCNAM` - Get CNAM lookups
- `subscribeCNAM` - Subscribe to CNAM for a DID

## Best Practices

1. **Security**: Never hardcode credentials. Always use `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` environment variables.

2. **Error handling**: Always check the `status` field in responses. A `success` status means the call succeeded. Any other value is an error code with details in the `status` field.

3. **Date formats**: The VoIP.ms API uses `YYYY-MM-DD` format for dates.

4. **Timezone**: When retrieving CDRs or recordings, always specify the timezone (e.g., `America/Toronto`).

5. **DID format**: DID numbers are 10-digit US/Canada numbers without country code (e.g., `5141234567`).

6. **SMS `dst`**: The destination phone number for SMS must include the country code (e.g., `15141234567`).

7. **Rate limits**: Be mindful of API rate limits; avoid hammering the API in tight loops.

## Response Handling

Success response structure:
```json
{
  "status": "success",
  "<data_key>": { ... }
}
```

Error response structure:
```json
{
  "status": "error_code_here"
}
```

Common error codes:
- `invalid_credentials` - Wrong username or API password
- `ip_not_allowed` - Request IP is not in the allowed IP list
- `api_not_enabled` - API access not enabled on the account
- `did_not_available` - Requested DID cannot be found or purchased
- `invalid_did` - DID format is incorrect

## Setup Reminder

If the API returns `invalid_credentials` or `api_not_enabled`, direct the user to:
1. Log into VoIP.ms portal at https://voip.ms/m/api.php
2. Enable the API
3. Set an API password (separate from login password)
4. Optionally restrict to specific IPs (or allow `0.0.0.0` for any IP)
5. Export `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` in their shell
