# Automated Mailings

Define recurring or first-join mailings in `mailings.yml` with support for cron-based schedules, permission gates, and automatic player notifications.

## First-Join Mailings

Automatically deliver welcome messages and starter kits to new players.

### Configuration Example

```yaml
welcome-new-players:
  enabled: true
  type: FIRST_JOIN
  message: "&aWelcome to the server!"
  sender: "Server"
  expire-days: 7
  items:
    - "minecraft:cookie 16"
  commands:
    - "title %player% subtitle {\"text\":\"Check /mailbox for a gift!\",\"color\":\"gold\"}"
  schedule:
    delay-seconds: 10  # Wait 10 seconds after first join
```

### Options

- `delay-seconds`: Delay in seconds before sending after first join
- `delay-minutes`: Delay in minutes before sending after first join
- `required-permission`: Optional permission required to receive mail

## Repeating Mailings

Schedule recurring mail using UNIX cron expressions (`m h dom mon dow`).

### Configuration Example

```yaml
daily-reward:
  enabled: true
  type: REPEATING
  receiver: "all"
  message: "&eYour daily reward is waiting!"
  sender: "Server"
  expire-days: 3
  items:
    - "minecraft:diamond 1"
  schedule:
    cron: "0 18 * * *"  # 18:00 every day
    max-runs: null      # Repeats forever
```

### Cron Expression Format

Format: `m h dom mon dow`

- `m`: Minute (0-59)
- `h`: Hour (0-23)
- `dom`: Day of month (1-31)
- `mon`: Month (1-12)
- `dow`: Day of week (0-7, where 0 and 7 = Sunday)

### Examples

- `0 18 * * *` - Every day at 18:00
- `0 12 1 1 *` - January 1st at noon
- `30 9 * * 1` - Every Monday at 9:30
- `0 0 1 * *` - First day of every month at midnight

### Advanced Options

- `max-runs`: Limit total executions (e.g., `1` for one-time events)
- `required-permission`: Gate delivery to players with specific permissions
- `commands`: Console commands to execute when mail is claimed
- `command-items`: Structured console-action bundles (material, name, lore, command list) rendered in the GUI; defined the same way as in regular mail sessions. Prefer this when you need multiple commands or want players to see a preview item.

```yaml
# Example command bundle preferred for multiple actions
command-items:
  - material: CHEST
    name: "&6Starter Kit"
    lore:
      - "&7Awards multiple perks"
    commands:
      - "give %player% minecraft:bread 8"
      - "xp add %player% 5 levels"
```

## Common Fields

All mailing types support:

- `enabled`: Toggle on/off without deleting configuration
- `message`: Mail body text with color code support (`&a`, `&e`, etc.)
- `sender`: Name shown as mail sender (defaults to "Console")
- `receiver`: Target spec (player name, `player1;player2`, `all`, `allonline`)
- `required-permission`: Optional permission node for eligibility
- `expire-days`: Days until auto-expiration (null = config default)
- `items`: List of items as namespace IDs (e.g., `minecraft:diamond 1`)
- `commands`: Console commands executed on claim (supports `%player%` placeholder)
- `command-items`: Optional list of command bundles; each entry mirrors `command-items` in regular mail (`material`, `name`, `lore`, `commands`)

## Management

### Viewing Active Mailings

Use `/lmb mailings` to view all configured mailings with:
- Status (enabled/disabled)
- Schedule in human-readable format
- Next/last run timestamps
- Run count when `max-runs` is set

### Reloading Mailings

Use `/lmbreload` to:
- Refresh mailing definitions from `mailings.yml`
- Run auto-cleanup (removes status for deleted mailings)
- Report active mailing IDs

## Status Tracking

Mailing execution history is stored in:
- **YAML**: `mailing-status.yml`
- **SQLite**: Database table

Status includes:
- Last run timestamp
- Next scheduled run
- Total executions (when `max-runs` is set)
- Completion state

## Notes

- Cron expressions follow UNIX format (5 fields)
- `mailings.yml` is auto-generated on first run with examples
- Status entries are auto-cleaned when mailings are removed from config
- Use `enabled: false` to temporarily disable without losing configuration
