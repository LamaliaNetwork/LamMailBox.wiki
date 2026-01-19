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

### Scenario library

```yaml
# Starter kit with optional permission gate
starter-kit:
  enabled: true
  type: FIRST_JOIN
  required-permission: "group.member"
  message: "&aStarter kit unlocked!"
  items:
    - "minecraft:stone_sword"
  commands:
    - "lp user %player% parent add starter"

# Weekend promo that expires automatically
weekend-promo:
  enabled: true
  type: REPEATING
  receiver: "all"
  message: "&6Weekend boost active!"
  schedule:
    cron: "0 12 * * 5"   # Fridays at 12:00 server time
    max-runs: 1           # Fire once per definition
  expire-days: 3          # Remove after weekend

# Online snapshot for live events
event-online:
  enabled: true
  type: REPEATING
  receiver: "allonline"
  message: "&bMini-game starting now!"
  schedule:
    cron: "*/30 18-21 * * *"  # Every 30 mins between 18:00-21:59

# Command bundle preview (shows GUI icon before claim)
monthly-reward:
  enabled: true
  type: REPEATING
  receiver: "all"
  message: "&dMonthly perks available!"
  command-items:
    - material: CHEST
      name: "&6Perk Bundle"
      lore:
        - "&7Click to redeem commands"
      commands:
        - "give %player% minecraft:diamond 2"
        - "xp add %player% 10 levels"
  schedule:
    cron: "0 0 1 * *"  # First day of month
```

## Manual Trigger

Want to send a mailing on demand without waiting for its schedule? Use the template command:

```
/lmb template <mailing_id> [player]
```

- **Requires**: `lammailbox.admin` permission
- **mailing_id**: The key from `mailings.yml` (e.g., `welcome-new-players`, `daily-reward`)
- **player** (optional): Override the mailing's default receiver. If omitted, uses the configured receiver
- **Tab completion**: Suggests all mailing IDs and online player names
- **Works with**: All mailing features including items, commands, sender, expire-days, and even disabled mailings

### Examples

```bash
# Send welcome kit to a specific player
/lmb template starter-kit Steve

# Send daily reward to all players (uses mailing's receiver)
/lmb template daily-reward

# Test a disabled mailing before enabling it
/lmb template weekend-promo Alex
```

**Use cases**: Testing new mailings, manually rewarding players, re-sending missed FIRST_JOIN kits, or triggering special events outside the normal schedule.

## Manage & Troubleshoot

- ` /lmb mailings ` shows status, next run, and error flags for every entry.
- Edit `mailings.yml`, then run `/lmbreload` to apply changes and clean stale status records.
- Storage of execution status lives in `mailing-status.yml` (YAML) or the SQLite database automatically.
- **Cron precision & catch-up**: LamMailBox uses UNIX-style cron (minute granularity). During normal operation it polls every ~10 seconds and fires any runs that became due. If the server was offline, it replays overdue runs in batches of up to five per tick until caught up; each replay still increments run-count toward any `max-runs` limit.

| Symptom | Fix |
|---------|-----|
| Mailing never fires | Confirm `enabled: true`, verify cron syntax, and make sure the server time zone matches expectations. |
| Some players skip FIRST_JOIN mail | They may have joined before the mailing existed; run a manual `/lmb send` or delete their status entry to resend. |
| Commands didn’t run | Ensure commands live under `commands:` or inside a `command-items` bundle and include `%player%` where required. |

Need help sending one-off mail? Return to **[Sending Mail](Sending-Mail)**. To update notifications or storage, continue to **[Configuration](Configuration)**.
