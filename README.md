# macd-deadman

A dead-man's switch for MACD's public site, run entirely on free GitHub Actions and
outside our own server. It is the safety net for the monitoring stack: if
macd-prod-01 (where Uptime Kuma runs) goes down, nothing on the server can tell
us, but GitHub still can.

Based on [GeiserX/gha-deadman](https://github.com/GeiserX/gha-deadman) (GPL-3.0-or-later,
license kept in `LICENSE`). Local changes: Telegram messages are prefixed
`[OPS caida]` / `[OPS recuperada]` so they are unmistakable as operations alerts
and not as Clara conversation.

## What it does

- Probes `TARGET_URL` every 10 minutes from GitHub-hosted runners.
- Two attempts 25 s apart before calling it down.
- One Telegram message when the URL goes down, a reminder for each hour of
  outage, and one when it recovers.
- Stateless: the workflow's own run history is the state.
- `keepalive.yml` re-enables both schedules weekly so GitHub does not disable
  them after 60 days of repository inactivity.

## Repository secrets

- `TARGET_URL` - the URL probed (https://macd.ie).
- `TELEGRAM_BOT_TOKEN` - the company Telegram bot (@MACDAdaptiveBot) token.
- `TELEGRAM_CHAT_ID` - the destination chat (Marco's chat with the bot).

## Running it by hand

Actions -> deadman -> Run workflow. To prove the alert path, point `TARGET_URL`
at something dead, run once, then put the real URL back.
