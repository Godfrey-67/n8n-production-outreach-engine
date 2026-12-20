# n8n Production Outreach Engine

A self-hosted, 3-workflow n8n outreach engine that discovers local leads via SerpApi Google Maps, enriches websites for verified contact emails, drips plain-text outreach under a strict daily cap, tracks replies inside Gmail threads, and sends automated follow-up bumps and Telegram health digests.

> **60-Second Walkthrough:** Coming soon

## Architecture

```mermaid
flowchart LR
    subgraph Sheets["Google Sheets (Lead Tracker)"]
        TC["Target Cities"]
        S1["Sheet1"]
    end

    subgraph W1["01 · City Queue Scraper"]
        WF1["Lead Finder & Case Study Outreach\n(Every 3 days)"]
    end

    subgraph W2["02 · Smart Drip Sender"]
        WF2["Smart Drip Sender\n(Every 25 min, Mon–Fri)"]
    end

    subgraph W3["03 · Reply Watcher & Bump"]
        WF3["Lead Tracker Gmail Sync\n(Every 30 min)"]
    end

    SERP["SerpApi\n(Google Maps)"]
    WEB["Lead Websites\n(Homepage + Fallback)"]
    GM["Gmail\n(OAuth2)"]
    TG["Telegram Bot\n(Alerts & Digests)"]

    TC -->|"Next Pending city"| WF1
    WF1 -->|"Search venues"| SERP
    WF1 -->|"Scrape email & form signals"| WEB
    S1 -->|"Read existing leads (dedupe)"| WF1
    WF1 -->|"Append Queued rows"| S1
    WF1 -->|"Mark city Done"| TC
    WF1 -->|"Queue summary / empty alert"| TG

    S1 -->|"Read Queued rows"| WF2
    WF2 -->|"Send plain-text email (max 15/day)"| GM
    WF2 -->|"Save Sent Date & Thread ID"| S1
    WF2 -->|"Daily health digest"| TG

    S1 -->|"Read Drafted/Sent rows"| WF3
    WF3 -->|"Scan Sent & Inbox replies"| GM
    WF3 -->|"thread.get -> thread.reply (4-day bump)"| GM
    WF3 -->|"Mark Replied / Follow-Up Sent"| S1
    WF3 -->|"Instant reply alert"| TG
```

## Workflows

| File | Original Name | Schedule | Purpose |
| --- | --- | --- | --- |
| [`workflows/01-city-queue-scraper.json`](workflows/01-city-queue-scraper.json) | Lead Finder & Case Study Outreach | Every 3 days at 10:00 | Pulls the next `Pending` city from `Target Cities`, queries SerpApi Google Maps, filters for independent venues (40–300 reviews, rating >= 4.3, no aggregators), scrapes homepage + contact fallback page for the cleanest email, deduplicates, builds plain-text copy, and queues rows in `Sheet1`. |
| [`workflows/02-smart-drip-sender.json`](workflows/02-smart-drip-sender.json) | Smart Drip Sender | Every 25 min, Mon–Fri (15:00–21:59) + Digest at 22:15 | Enforces a 15 emails/day deliverability cap, sends one plain-text outreach email per run via Gmail, records `Sent Date` and `Thread ID`, and delivers a weekday Telegram digest. |
| [`workflows/03-reply-watcher-and-bump.json`](workflows/03-reply-watcher-and-bump.json) | Lead Tracker Gmail Sync | Every 30 min | Matches recent Gmail sent messages and inbox replies against `Sheet1`, fires instant Telegram reply alerts, and sends a single plain-text 4-day follow-up bump inside the original thread during business hours. |

## Production Reliability

| Safeguard | Implementation |
| --- | --- |
| **HTTP 503 / transient auto-retries** | `SerpApi Google Maps` node runs with `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 5000` (5s backoff). Website fetches use `onError: continueRegularOutput` with a 10s timeout so dead sites never stall a run. |
| **Cross-run + in-batch email deduplication** | `Check Duplicates` loads all existing `Sheet1` emails and websites once per run. `Clean, Filter & Build Copy` deduplicates both against `Sheet1` and within the current batch, merging duplicate-email venues into a single outreach draft. |
| **15/day deliverability cap** | `Drip Gatekeeper` counts rows whose `Sent Date` equals today in the configured timezone and exits cleanly once `>= 15` emails have been sent. Sends are strictly plain-text (`emailType: "text"`), spaced every 25 minutes. |
| **Native Gmail `thread.get` → `thread.reply` follow-ups** | `Select Follow-Up Bump` picks at most 1 unreplied lead aged >= 4 days, fetches the latest `messageId` via `Get Thread` (`thread.get`), and replies directly in-thread via `Send Follow-Up Bump` (`thread.reply` with `replyToRecipientsOnly: true`). |
| **Daily Telegram health digests** | A dedicated weekday trigger (`15 22 * * 1-5`) summarizes `Sent today / 15`, remaining queue depth, and total replies—plus alerts immediately when the `Target Cities` or `Sheet1` queue runs dry. |

## Quick Setup

### 1. Create the Google Sheet Tabs & Headers

Create a Google Sheet with two tabs and the exact headers below:

**`Target Cities`**

| Column | Notes |
| --- | --- |
| `City` | Target city (e.g., `Austin, TX`) |
| `Niche` | Search query niche (defaults to `wedding venue` if blank) |
| `Status` | Set to `Pending` to queue; updated to `Done` after scraping |
| `Leads Queued` | Populated automatically after each run |
| `Last Run` | Populated automatically (`yyyy-MM-dd`) |

**`Sheet1`**

| Column | Notes |
| --- | --- |
| `Business Name` | Cleaned business name |
| `Niche` | Niche from `Target Cities` |
| `City` | City from `Target Cities` |
| `Website` | Venue website URL |
| `Email` | Best extracted contact email |
| `Status` | `Queued`, `Drafted`, `Sent`, or `Replied` |
| `Drafted Pitch` | Plain-text email body |
| `Subject` | Email subject line |
| `Sent Date` | Populated automatically (`yyyy-MM-dd`) |
| `Thread ID` | Gmail `threadId` saved after sending |
| `Follow-Up Sent` | `No` initially; updated to `Yes` after the 4-day bump |

### 2. Import Order

Import the JSON files into n8n in order:

1. `workflows/01-city-queue-scraper.json`
2. `workflows/02-smart-drip-sender.json`
3. `workflows/03-reply-watcher-and-bump.json`

### 3. Replace Placeholders & Bind Credentials

Before activating, replace every placeholder below and reconnect your n8n credentials:

| Placeholder | Where to Update |
| --- | --- |
| `YOUR_GOOGLE_SHEET_ID` | All Google Sheets nodes across all 3 workflows |
| `YOUR_SERPAPI_API_KEY` | `Pick Next Pending City` Code node in `01-city-queue-scraper.json` (recommended: move to an n8n Credential or env var in production) |
| `YOUR_TELEGRAM_CHAT_ID` | All Telegram nodes across all 3 workflows |
| `Your Name` | Email sign-off in `Clean, Filter & Build Copy` (`01`) and `Select Follow-Up Bump` (`03`) |
| `YOUR_CREDENTIAL_ID` | Re-select your **Google Service Account**, **Gmail OAuth2**, and **Telegram Bot** credentials in n8n after import |

Update the workflow timezone in **Settings** (currently `Africa/Lagos`) and cron windows if you target a different region.

---

Built for agency founders who want reliable, self-hosted outreach without fragile SaaS glue.
Need a Zapier-to-n8n migration or custom workflow build? Reach out via [Email](mailto:your-email@example.com) or [LinkedIn / X](https://your-profile-link.example.com).
