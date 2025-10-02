# Commands & Permissions

Complete reference for all LamMailBox commands and permission nodes.

## Commands

### `/lmb`
Open your own mailbox.

**Permission:** `lammailbox.open` (default: true)
**Aliases:** `/mailbox`, `/mail`, `/mb`

**Usage:**
```bash
/lmb
```

---

### `/lmb <player>`
View another player's mailbox.

**Permission:** `lammailbox.open.others` (default: op)
**Aliases:** `/mailbox <player>`, `/mail <player>`

**Usage:**
```bash
/lmb Steve
/lmb Notch
```

---

### `/lmb view <id>`
View a specific mail by ID.

**Permission:** None (access validated by mail ownership)
**Aliases:** `/mailbox view <id>`, `/mail view <id>`

**Usage:**
```bash
/lmb view 12345
```

**Notes:**
- Only works if you have access to the mail (sender or receiver)
- Mail ID shown in notifications and mail list GUI

---

### `/lmb as <player>`
View the mail interface as another player.

**Permission:** `lammailbox.view.as` (default: op)
**Aliases:** `/mailbox as <player>`, `/mail as <player>`

**Usage:**
```bash
/lmb as Steve
```

**Use cases:**
- Admin support for player mail issues
- Debugging mail delivery problems
- Verifying mail visibility

---

### `/lmb send <targets> <message>`
Send mail via command line.

**Permission:** `lammailbox.admin` (default: op via `settings.admin-permission`)
**Aliases:** `/mailbox send`, `/mail send`, `/mb send`

**Basic usage:**
```bash
/lmb send Steve &aWelcome to the server!
```

**Advanced syntax:**
```bash
/lmb send <targets> <message> | [commands] | schedule:YYYY:MM:DD:HH:mm | expire:YYYY:MM:DD:HH:mm
```

**Examples:**

Simple message:
```bash
/lmb send Steve &eYour daily reward is ready!
```

With commands:
```bash
/lmb send Steve &aVIP rank granted! | [lp user %player% parent add vip]
```

With schedule:
```bash
/lmb send Steve &6Birthday gift! | schedule:2025:12:25:12:00
```

With expiration:
```bash
/lmb send Steve &cLimited time offer! | expire:2025:01:15:23:59
```

Full example:
```bash
/lmb send Steve &aWelcome gift! | [lp user %player% parent add member, title %player% subtitle {"text":"Welcome!","color":"gold"}] | schedule:2025:01:01:12:00 | expire:2025:01:15:23:59
```

**Bulk targeting:**
```bash
/lmb send Steve;Alex;Notch &eReward for all!    # Multiple players
/lmb send allonline &aServer restart soon!      # All currently online
/lmb send all &6New update available!           # Persistent for everyone
```

**Notes:**
- Commands in `[brackets]` are executed as console when mail is claimed. For anything beyond a single action, prefer building a GUI command item bundle so players can preview and reuse it.
- Use `%player%` placeholder in commands for dynamic player name
- Schedule and expire times use format `YYYY:MM:DD:HH:mm`
- Multiple commands separated by commas: `[command1, command2]`

---

### `/lmb mailings`
Display the mailings dashboard showing all configured automated mailings.

**Permission:** `lammailbox.admin` (default: op)
**Aliases:** `/mailbox mailings`, `/mail mailings`, `/mb mailings`

**Usage:**
```bash
/lmb mailings
```

**Output includes:**
- Mailing ID and name
- Status (enabled/disabled with colors)
- Schedule in human-readable format
- Next run timestamp (for repeating mailings)
- Last run timestamp
- Run count (when `max-runs` is set)
- Completion status

**Example output:**
```
=== Scheduled Mailings ===

✓ welcome-new-players [FIRST_JOIN]
  Next: When player joins | Last: Never

✓ daily-reward [REPEATING]
  Schedule: Every day at 18:00
  Next: 2025-10-03 18:00 | Last: 2025-10-02 18:00

✗ launch-announcement [REPEATING]
  Schedule: January 1 at 12:00
  Runs: 1/1 (completed)
```

---

### `/lmbreload`
Reload all configuration files without restarting.

**Permission:** `lammailbox.reload` (default: op)
**Aliases:** None

**Usage:**
```bash
/lmbreload
```

**Reloads:**
- `config.yml` - Main configuration
- `mailings.yml` - Automated mailing definitions
- `storage.yml` - Storage backend settings
- Messages and GUI layouts
- Mailing schedules

**Effects:**
- Active mailings are rescheduled
- Status cleanup runs (removes orphaned mailing status)
- New settings applied immediately
- Active GUIs update on next open

**Notes:**
- Does NOT reload `storage.yml` backend type (requires restart)
- Safe to run while players are online
- Does not interrupt ongoing mail operations

---

### `/lmbmigrate <source> <target>`
Migrate mail data between storage backends.

**Permission:** `lammailbox.migrate` (default: op)
**Aliases:** None

**Usage:**
```bash
/lmbmigrate yaml sqlite    # YAML → SQLite
/lmbmigrate sqlite yaml    # SQLite → YAML
```

**Tab completion:**
```bash
/lmbmigrate <TAB>          # Shows: yaml, sqlite
/lmbmigrate yaml <TAB>     # Shows: sqlite
/lmbmigrate sqlite <TAB>   # Shows: yaml
```

**Safety checks:**
- Prevents migration when target storage has existing data
- Validates source and target are different
- Atomic operation (all or nothing)

**Process:**
1. Validates source contains data
2. Validates target is empty
3. Copies all mail records
4. Verifies successful transfer
5. Reports completion status

**Notes:**
- Always backup before migration
- Target storage must be completely empty
- Does NOT automatically switch `storage.yml` setting
- After migration, manually update `storage.yml` and reload

---

## Permissions

### Player Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `lammailbox.open` | Open own mailbox | true |

### Admin Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `lammailbox.admin` | Grants all advanced features (bulk targeting, scheduling, command attachments, `/lmb send`, `/lmb mailings`) | op |
| `lammailbox.open.others` | View other players' mailboxes | op |
| `lammailbox.compose` | Access the compose GUI | op |
| `lammailbox.items` | Attach items while composing | op |
| `lammailbox.delete` | Remove entries from the sent mail view | op |
| `lammailbox.view.as` | Use `/lmb as` to mirror another player | op |
| `lammailbox.reload` | Run `/lmbreload` | op |
| `lammailbox.migrate` | Run `/lmbmigrate` | op |

### Permission Inheritance

The `lammailbox.admin` permission grants access to everything gated by `settings.admin-permission`:
- Bulk receiver targets (`all`, `allonline`, semicolon lists)
- Scheduling and expiration controls in the compose GUI
- Command attachments (command items)
- `/lmb send` and `/lmb mailings`
- Admin-specific lore/tooltips in GUI elements

For granular control, assign specific permissions instead:
```yaml
# LuckPerms example
lp user Steve permission set lammailbox.compose true
lp user Steve permission set lammailbox.items false
```

### Permission-Based GUI

The compose GUI automatically hides features based on permissions:

**Without `lammailbox.items`:**
- Item attachment slots hidden
- Cannot add items to mail

**Without `lammailbox.admin`:**
- Command attachment hidden
- Schedule/expire controls hidden (if configured as admin-only)
- Bulk targeting restricted

## Command Aliases

Configure custom command aliases in `config.yml`:

```yaml
settings:
  command-aliases:
    base: [mailbox, mail, mb]
```

**Effect:**
- All aliases work identically: `/lmb`, `/mailbox`, `/mail`, `/mb`
- Notifications use first alias in list
- Tab completion works for all aliases

**Use cases:**
- Server branding consistency
- Permission system compatibility
- Player familiarity with specific commands

## Console Commands

All player commands work from console:

```bash
lmb send Steve &aWelcome!
lmb send allonline &cServer restart in 5 minutes
lmb mailings
lmbreload
lmbmigrate yaml sqlite
```

**Console-specific features:**
- Bypass permission checks (console always has access)
- Ideal for automation scripts
- Integration with other plugins
- Scheduled task execution

## Third-Party Integration

Other plugins can execute LamMailBox commands:

**Example (Skript):**
```
command /reward:
  trigger:
    execute console command "lmb send %player% &aDaily reward! | [give %player% diamond 1]"
```

**Example (DeluxeMenus):**
```yaml
menu_items:
  reward_button:
    command: "lmb send %player% &aClick reward claimed!"
```

## Permission Troubleshooting

### Player can't open mailbox
Check: `lammailbox.open` permission

### Player can't compose mail
Check: `lammailbox.compose` permission

### Can't attach items in composer
Check: `lammailbox.items` permission

### Can't view mailings dashboard
Check: `lammailbox.admin` permission

### Migration command not working
Check: `lammailbox.migrate` permission

### Reload command blocked
Check: `lammailbox.reload` permission
