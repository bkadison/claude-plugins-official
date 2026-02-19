---
description: List all DID numbers on the VoIP.ms account with their configuration
argument-hint: [did_filter]
---

# List VoIP.ms DID Numbers

Retrieve and display all DID (Direct Inward Dialing) phone numbers on the account:

1. Check that `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` environment variables are set. If either is missing, stop and instruct the user to configure them.

2. Call the VoIP.ms REST API:
   ```
   GET https://voip.ms/api/v1/rest.php?api_username={VOIPMS_USERNAME}&api_password={VOIPMS_API_PASSWORD}&method=getDIDsInfo
   ```
   If a `did_filter` argument was provided, append `&did={did_filter}` to filter to a specific number.

3. Parse and display results in a clear table format with columns:
   - **DID** - The phone number (formatted as +1-XXX-XXX-XXXX for US/Canada)
   - **Description** - Account label or note for the DID
   - **Routing** - Where calls are routed (sub-account, ring group, IVR, etc.)
   - **SMS Enabled** - Whether the DID can send/receive SMS
   - **Status** - Active or suspended

4. If the account has no DIDs, inform the user and suggest they can purchase a DID from the VoIP.ms portal or by asking Claude to search for available numbers in a specific area code.

5. On error, explain the error code:
   - `invalid_credentials` - Check environment variables
   - `ip_not_allowed` - The current IP is not in the VoIP.ms API allowed IP list
