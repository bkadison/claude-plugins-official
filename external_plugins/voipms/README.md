# VoIP.ms

[VoIP.ms](https://voip.ms) is a Canadian VoIP provider offering SIP trunking, DID numbers, SMS messaging, call recording, voicemail, and more across 15,000+ rate centres in the US and Canada.

This plugin connects Claude Code to the VoIP.ms REST API, letting you manage your VoIP.ms account, send SMS, view call records, and interact with your phone numbers directly from your terminal.

## Setup

### 1. Enable the VoIP.ms API

1. Log in to the [VoIP.ms portal](https://voip.ms/m/api.php)
2. Enable API access
3. Set a dedicated **API Password** (this is separate from your login password)
4. Optionally restrict access to specific IP addresses, or enter `0.0.0.0` to allow any IP

### 2. Set Environment Variables

Add the following to your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
export VOIPMS_USERNAME="your-voipms-email@example.com"
export VOIPMS_API_PASSWORD="your-api-password"
```

Then reload your shell:
```bash
source ~/.zshrc   # or ~/.bashrc
```

## Available Commands

| Command | Description |
|---------|-------------|
| `/check-balance` | Check current account balance |
| `/list-dids` | List all DID phone numbers on the account |
| `/send-sms <from_did> <to_number> <message>` | Send an SMS message |
| `/get-cdr [date_from] [date_to]` | Retrieve call detail records |

## Skills

The `voipms-api` skill gives Claude deep knowledge of the VoIP.ms REST API, enabling you to ask natural language questions like:

- "What's my VoIP.ms account balance?"
- "Show me all my DID numbers"
- "Send an SMS to +15141234567 from my 514 number saying 'Hello!'"
- "Show me all missed calls from last week"
- "List my voicemail messages for mailbox 100"
- "Search for available phone numbers in area code 647"
- "Show me my call recordings from yesterday"

## API Reference

The full VoIP.ms API documentation with 100+ available methods is at:
**https://voip.ms/m/apidocs.php**

### Key API Categories

- **Account** - Balance, IP info
- **DIDs** - Purchase, cancel, configure phone numbers
- **SMS** - Send and receive text messages
- **CDR** - Call history and reporting
- **Voicemail** - Manage voicemail boxes and messages
- **Call Recordings** - Access recorded calls
- **Sub-accounts** - Manage SIP sub-accounts
- **Ring Groups** - Configure call routing groups
- **IVR** - Interactive voice response menus

## Security Notes

- Never commit your `VOIPMS_USERNAME` or `VOIPMS_API_PASSWORD` to source control
- Use IP restriction on your VoIP.ms API settings when possible
- The API password is separate from your VoIP.ms login password — rotate it independently if compromised

## Support

- VoIP.ms documentation: https://wiki.voip.ms
- API documentation: https://voip.ms/m/apidocs.php
- VoIP.ms support: https://voip.ms/support
