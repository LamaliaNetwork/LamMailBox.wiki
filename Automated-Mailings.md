# Automated Mailings

Automated mailings send mail without manual input. Define them in `mailings.yml` to welcome new players or run scheduled rewards.

## When to Automate

| Use this type | When it shines |
|---------------|----------------|
| `FIRST_JOIN`  | One-time welcome kits, rule acknowledgements, onboarding surveys. Supports optional `delay-seconds` / `delay-minutes` and permission gates so only specific joins receive the mail. |
| `REPEATING`   | Daily rewards, weekly reminders, or seasonal broadcasts using cron (`m h dom mon dow`). Combine with `max-runs` for limited-time campaigns. |

Quick tip: keep each mailing focused. Use separate entries for “daily reward” and “weekend bonus” so you can pause or edit them independently (`enabled: false`).

## Configure Fast

```yaml
welcome-new-players:
  enabled: true
  type: FIRST_JOIN
  message: "&aWelcome aboard!"
  items:
    - "minecraft:cookie 16"
  schedule:
    delay-seconds: 10

daily-reward:
  enabled: true
  type: REPEATING
  receiver: "all"
  message: "&eYour daily reward is ready!"
  schedule:
    cron: "0 18 * * *"  # 18:00 daily
```

- **Receivers** accept the same targets as manual mail (`player1;player2`, `allonline`, `all`).
- **Payloads** reuse normal fields: `items`, `commands`, and `command-items`.
- **Cron helper**: `0 18 * * *` (daily 18:00), `30 9 * * 1` (Mondays 09:30), `0 0 1 * *` (first of month at midnight).

## Manage & Troubleshoot

- ` /lmb mailings ` shows status, next run, and error flags for every entry.
- Edit `mailings.yml`, then run `/lmbreload` to apply changes and clean stale status records.
- Storage of execution status lives in `mailing-status.yml` (YAML) or the SQLite database automatically.

| Symptom | Fix |
|---------|-----|
| Mailing never fires | Confirm `enabled: true`, verify cron syntax, and make sure the server time zone matches expectations. |
| Some players skip FIRST_JOIN mail | They may have joined before the mailing existed; run a manual `/lmb send` or delete their status entry to resend. |
| Commands didn’t run | Ensure commands live under `commands:` or inside a `command-items` bundle and include `%player%` where required. |

Need help sending one-off mail? Return to **[Sending Mail](Sending-Mail)**. To update notifications or storage, continue to **[Configuration](Configuration)**.
