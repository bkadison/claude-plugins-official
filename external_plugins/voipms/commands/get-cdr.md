---
description: Retrieve call detail records (CDR) for a date range from VoIP.ms
argument-hint: [date_from] [date_to]
---

# Get VoIP.ms Call Detail Records

Retrieve call history and CDR data from the VoIP.ms account:

1. Check that `VOIPMS_USERNAME` and `VOIPMS_API_PASSWORD` environment variables are set. If either is missing, stop and instruct the user to configure them.

2. Determine date range:
   - If `date_from` is provided, use it (format: `YYYY-MM-DD`)
   - If `date_to` is provided, use it (format: `YYYY-MM-DD`)
   - If neither is provided, default to the last 7 days

3. Call the VoIP.ms REST API:
   ```
   GET https://voip.ms/api/v1/rest.php?api_username={VOIPMS_USERNAME}&api_password={VOIPMS_API_PASSWORD}&method=getCDR&date_from={date_from}&date_to={date_to}&timezone=America/Toronto&answered=1&noanswer=1&busy=1&failed=1
   ```

4. Display results grouped by day with a summary table showing:
   - Date/Time
   - Direction (inbound/outbound)
   - Caller ID / Source number
   - Destination number
   - Duration
   - Disposition (answered, no answer, busy, failed)
   - Cost (if available)

5. At the end, show a summary:
   - Total calls
   - Total duration
   - Answered vs missed breakdown
   - Total cost for the period

6. If the result is empty, inform the user there are no calls in the selected period.
