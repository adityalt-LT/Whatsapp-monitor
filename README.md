# WhatsApp Monitor

Local WhatsApp Web monitor for logging group messages into SQLite.

This uses `whatsapp-web.js`, which automates WhatsApp Web through Puppeteer. It is not an official WhatsApp API and can be fragile. Use a dedicated number, keep the number low-risk, and avoid sending automated replies until the logging path is stable.

## Step 1: Group Message Logging

Install dependencies:

```bash
npm install
```

Create local config:

```bash
cp .env.example .env
```

Start the monitor:

```bash
npm run monitor
```

Scan the QR code from the terminal using the dedicated WhatsApp number. After the session is linked, inbound group messages are stored in:

```text
./data/whatsapp-monitor.sqlite
```

Inspect recent rows if `sqlite3` is installed:

```bash
npm run db:inspect
```

Generate a local digest from the last four hours:

```bash
npm run digest
```

Generate a digest for an explicit time window:

```bash
npm run digest -- --since "2026-04-29T10:00:00.000Z" --until "2026-04-29T14:00:00.000Z"
```

Analyze a digest with OpenAI:

```bash
npm run analyze -- --hours 24
```

This first prefilters likely open query threads from the local message log, then asks OpenAI to produce a concise Slack-ready digest. Threads with later resolution signals like `done`, `fixed`, `fine now`, `resolved`, `working now`, or clear instruction replies are dropped before analysis.

This requires `OPENAI_API_KEY` in `.env`. OpenAI API usage is billed by OpenAI unless your account has credits.

Test Slack delivery:

```bash
npm run slack:test
```

Send the OpenAI open-query digest to Slack:

```bash
npm run slack:digest -- --hours 24
```

Slack delivery uses structured Block Kit formatting for readability. Terminal output from `npm run analyze` remains plain text.

Preview the scheduler without posting to Slack:

```bash
npm run scheduler:dry-run
```

Start the foreground scheduler:

```bash
npm run scheduler
```

Scheduled digest windows use IST:

| Send time | Message window |
| --- | --- |
| 10:00 AM | Previous day 6:00 PM to today 10:00 AM |
| 2:00 PM | Today 10:00 AM to today 2:00 PM |
| 6:00 PM | Today 2:00 PM to today 6:00 PM |

## Environment

| Variable | Purpose |
| --- | --- |
| `DATABASE_PATH` | SQLite file path |
| `WHATSAPP_SESSION_NAME` | Local session name for WhatsApp Web auth |
| `WHATSAPP_HEADLESS` | `true` for background Chromium, `false` to show browser |
| `WHATSAPP_BROWSER_TIMEOUT_MS` | Browser launch timeout in milliseconds |
| `LOG_OWN_MESSAGES` | `true` to log messages sent by the monitored number |
| `WHATSAPP_GROUP_ALLOWLIST` | Optional comma-separated group names or group IDs |
| `OPENAI_API_KEY` | Required for AI digest analysis |
| `OPENAI_MODEL` | Model used by `npm run analyze` |
| `CONTACT_ALIASES` | Optional JSON map from WhatsApp sender IDs to readable names |
| `SLACK_BOT_TOKEN` | Slack bot token with `chat:write` |
| `SLACK_CHANNEL_ID` | Slack channel ID where digests should be posted |

If WhatsApp Web records a sender as an ID like `105106439717108@lid`, add a local alias:

```bash
CONTACT_ALIASES={"105106439717108@lid":"Jollof Cafe"}
```

## Browser Startup Timeout

If Puppeteer fails with `Timed out after 30000 ms while waiting for the WS endpoint URL`, Chrome/Chromium did not finish starting quickly enough or was blocked by macOS. Set this in `.env` and retry:

```bash
WHATSAPP_BROWSER_TIMEOUT_MS=120000
WHATSAPP_HEADLESS=false
```

Visible mode is useful for the first login because it exposes macOS prompts, Chrome crashes, or WhatsApp Web loading problems that are hidden in headless mode.

## Next Milestones

1. Confirm WhatsApp login and group-message logging.
2. Confirm local digest windows from SQLite.
3. Add OpenAI analysis for digest quality.
4. Add Slack delivery at 10:00, 14:00, and 18:00.
5. Add Google Sheets export if SQLite should not be the only log view.
