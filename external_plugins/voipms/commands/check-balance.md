---
description: Check VoIP.ms account balance using credentials from environment variables
---

# Check VoIP.ms Balance

Retrieve and display the current VoIP.ms account balance:

1. Check that `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` environment variables are set. If either is missing, inform the user and direct them to the setup instructions in the README.

2. Call the VoIP.ms REST API:
   ```
   GET https://voip.ms/api/v1/rest.php?api_username={VOIPMS_USERNAME}&api_password={VOIPMS_API_PASSWORD}&method=getBalance
   ```

3. Parse the JSON response:
   - If `status` is not `success`, display the error code and explain what it means (e.g., `invalid_credentials` means the API password is wrong or API is not enabled)
   - If successful, display:
     - Current balance (pre-tax)
     - Balance after tax (if different)
     - Format the amounts clearly with currency (USD)

4. If the balance is low (below $5), proactively mention that the user may want to top up their account at https://voip.ms to avoid service interruption.
