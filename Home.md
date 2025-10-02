# LamMailBox Features

LamMailBox is a secure mailbox system for Paper/Folia 1.20+ that enables admins to deliver items, messages, and commands to players who don't need to be online.

## Feature Documentation

Detailed documentation for each feature:

- **[Offline Delivery](Offline-Delivery)** – Send mail to offline players with server-side item storage
- **[Rich Messages](Rich-Messages)** – Color codes, formatting, and line breaks
- **[Bulk Targeting](Bulk-Targeting)** – Send to multiple players, all online, or everyone
- **[Automated Mailings](Automated-Mailings)** – Cron-based schedules and first-join triggers
- **[Storage Backends](Storage-Backends)** – YAML and SQLite options with migration
- **[Notifications](Notifications)** – Chat, title, and sound alerts
- **[User Interface](User-Interface)** – GUI screens and navigation
- **[GUI Customization](GUI-Customization)** – Configure buttons, colors, and layouts
- **[Commands & Permissions](Commands-and-Permissions)** – Complete command and permission reference

## Quick Overview

### Core Capabilities

- **Offline delivery**: Send items and messages to any player, anytime
- **Rich formatting**: Color codes (`&a`, `&e`) and line breaks (`\n`)
- **Item attachments**: Any ItemStack with inventory validation
- **Console commands**: Execute on mail claim with `%player%` placeholders
- **Scheduling**: Future delivery using `YYYY:MM:DD:HH:mm` format
- **Expiration**: Auto-delete after configured days
- **Bulk targeting**: `player1;player2`, `allonline`, or `all`
- **Automated mailings**: FIRST_JOIN and REPEATING types with cron
- **Flexible storage**: YAML or SQLite with migration support
- **Full customization**: Every GUI element configurable
- **Folia/Paper ready**: Cross-platform scheduler support

### Command Summary

| Command | Description |
|---------|-------------|
| `/lmb` | Open your mailbox |
| `/lmb <player>` | View another player's mailbox |
| `/lmb view <id>` | View mail by ID |
| `/lmb as <player>` | Open the mailbox UI while impersonating that player |
| `/lmb send <targets> <message>` | Send mail via command (admin only) |
| `/lmb mailings` | Show mailings dashboard |
| `/lmbreload` | Reload configuration |
| `/lmbmigrate <from> <to>` | Migrate storage backends |

**Aliases:** `/mailbox`, `/mail`, `/mb`

### Permission Summary

| Permission | Description | Default |
|-----------|-------------|---------|
| `lammailbox.open` | Open own mailbox | true |
| `lammailbox.open.others` | View other players' mailboxes | op |
| `lammailbox.compose` | Access the compose GUI | op |
| `lammailbox.items` | Attach items while composing | op |
| `lammailbox.delete` | Remove entries from the sent mail view | op |
| `lammailbox.view.as` | Use `/lmb as` to mirror another player | op |
| `lammailbox.reload` | Run `/lmbreload` | op |
| `lammailbox.migrate` | Run `/lmbmigrate` | op |
| `lammailbox.admin` | Grants bulk targets, scheduling, and command attachments | op |

## Configuration Files

- **config.yml**: GUI layouts, notifications, messages, settings
- **mailings.yml**: Automated mailing definitions
- **storage.yml**: Backend selection (yaml/sqlite)
- **database.yml**: YAML storage data file (used when `storage.type: yaml`)

## Requirements

- Paper or Folia 1.20+
- Java 21 runtime
- [YskLib](https://github.com/YusakiDev/YskLib/releases) 1.6.0 or above

## Support

- Issues: [GitHub](https://github.com/LamaliaNetwork/LamMailBox/issues)
- Discord: [YusakiDev](https://discord.gg/AjEh3dMPfq)
