# Service Configuration Guide

How to set up external services for your agent team.

## Gmail / Google Workspace

Uses the `gog` CLI (Google CLI tool).

### Setup

```bash
# Install
npm install -g gog-cli

# Authenticate
gog auth login
# Follow browser prompts

# Test
gog mail list --max 5
```

### Config Location
`~/.config/gogcli/`

### Capabilities
- Read/search/send email
- Calendar access
- Drive access
- Contacts
- Sheets/Docs

---

## iCloud (CalDAV + IMAP)

For Apple calendar and email.

### Setup

1. Generate an app-specific password at [appleid.apple.com](https://appleid.apple.com)
2. Create config file:

```json
// ~/.config/icloud/config.json
{
  "appleId": "your@email.com",
  "appSpecificPassword": "xxxx-xxxx-xxxx-xxxx",
  "caldav": {
    "server": "caldav.icloud.com",
    "principal": "/YOUR_PRINCIPAL_ID/principal/"
  },
  "imap": {
    "server": "imap.mail.me.com",
    "port": 993,
    "username": "your@icloud.com"
  },
  "smtp": {
    "server": "smtp.mail.me.com",
    "port": 587
  }
}
```

### Finding Your Principal ID
Use a CalDAV client or check iCloud settings.

---

## ElevenLabs (TTS + Phone Calls)

For text-to-speech and conversational AI phone calls.

### Setup

1. Sign up at [elevenlabs.io](https://elevenlabs.io)
2. Get API key from settings
3. Create config:

```json
// ~/.config/elevenlabs/config.json
{
  "apiKey": "your-api-key"
}
```

### Phone Calls
Requires:
- ElevenLabs Creator plan ($22/mo) or higher
- Twilio integration configured in ElevenLabs dashboard
- A conversational AI agent created

---

## Twilio (Phone Number)

For SMS and phone call integration with ElevenLabs.

### Setup

1. Sign up at [twilio.com](https://twilio.com)
2. Get a phone number
3. Create config:

```json
// ~/.config/twilio/config.json
{
  "accountSid": "ACxxxxxxxxx",
  "authToken": "your-auth-token",
  "phoneNumber": "+1234567890"
}
```

### Link to ElevenLabs
In ElevenLabs dashboard: Conversational AI → Phone → Connect Twilio

---

## GitHub

Uses the official `gh` CLI.

### Setup

```bash
# Install
brew install gh  # or apt install gh

# Authenticate
gh auth login
# Choose GitHub.com, HTTPS, and authenticate via browser

# Test
gh repo list
```

---

## Brave Search

For web search capabilities.

### Setup

1. Get API key from [brave.com/search/api](https://brave.com/search/api/)
2. Configure in OpenClaw config or environment

---

## Tips

### Environment Variables

For security, use environment variables instead of hardcoding keys:

```bash
export ANTHROPIC_API_KEY="sk-..."
export ELEVENLABS_API_KEY="..."
```

### Testing Services

Before relying on a service, test it manually:

```bash
# Gmail
gog mail list --max 1

# GitHub
gh api user

# iCloud calendar
curl -u "user:app-password" https://caldav.icloud.com/
```

### Rate Limits

Be aware of rate limits:
- Brave Search: 1 req/sec on free tier
- ElevenLabs: Character/minute limits by plan
- Gmail: 250 sends/day for personal accounts
