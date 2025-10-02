# Bulk Targeting

Send mail to multiple recipients in a single operation using special target specifiers.

## Target Types

### Specific Players

Send to multiple named players using semicolon-separated list:

```bash
/lmb send Steve;Alex;Notch &eReward for all!
```

**Features:**
- Unlimited number of players
- Case-sensitive player names
- Offline players supported
- Each player receives individual mail copy

**Compose GUI tip:** Click the receiver head to open a chat prompt and enter the full target string (`Steve;Alex`, `all`, `allonline`). The selected value appears in the receiver lore so you can confirm or replace it before sending.

### All Online Players

Snapshot current online players at time of sending:

```bash
/lmb send allonline &cServer restart in 5 minutes!
```

**Behavior:**
- Captures the player list the moment the mail is created (even if a future schedule is set)
- Players who join later do NOT receive mail
- Players who log off before delivery still receive mail on next join
- Useful for time-sensitive announcements

**Use cases:**
- Server restart warnings
- Event announcements for current players
- Maintenance notifications
- Emergency broadcasts

### Everyone (Persistent)

Create persistent mail that remains until every player claims it:

```bash
/lmb send all &6New update available!
```

**Behavior:**
- Mail visible to ALL players (current and future)
- Remains in mailboxes until claimed
- New players automatically receive it
- Ideal for permanent announcements

**Use cases:**
- Welcome messages
- Rule updates
- Permanent server information
- Long-term announcements

## Target Comparison

| Target | Who Receives | New Players | Persistent |
|--------|-------------|-------------|------------|
| `Steve;Alex` | Named players only | No | No |
| `allonline` | Currently online | No | No |
| `all` | Everyone | Yes | Yes |

## Permission Requirements

Bulk targeting requires admin permissions:

| Target Type | Required Permission |
|------------|-------------------|
| Specific players (semicolon list) | `lammailbox.admin` |
| `allonline` | `lammailbox.admin` |
| `all` | `lammailbox.admin` |

Regular players can only send to single recipients (if they have `lammailbox.compose`).

## Scheduled Bulk Mail

Combine bulk targets with scheduling:

```bash
/lmb send all &6Event starts tomorrow! | schedule:2025:10:03:12:00
```

**Behavior:**
- `allonline` target snapshots players when the mail is saved (even for future schedules)
- `all` target remains persistent regardless of schedule
- Specific players receive mail at the scheduled time

## Expiring Bulk Mail

Set expiration for bulk announcements:

```bash
/lmb send allonline &cLimited time sale! | expire:2025:10:05:23:59
```

**Behavior:**
- All recipients' mail expires at the specified time
- Unclaimed mail auto-deleted on expiration
- Useful for time-sensitive offers

## Safety Features

### Self-Mailing Prevention

Players cannot send mail to themselves by entering only their own name:

```bash
/lmb send Steve &aTest  # Blocked if you ARE Steve
```

**Error message:** "You cannot send mail to yourself"

### Capacity Checks

When targeting a single player, LamMailBox verifies their mailbox has space (based on `settings.max-mails-per-player`). Bulk targets (`all`, `allonline`, or semicolon lists) skip this check, so confirm high-volume mailboxes manually if needed.

## GUI Bulk Targeting

The compose GUI accepts the same syntax as the `/lmb send` command:

1. Click the receiver head to open the chat prompt.
2. Type a target spec (`Steve;Alex`, `all`, or `allonline`).
3. Re-open the GUI; the receiver lore displays the stored value.
4. Click the receiver head again to replace the value if needed.

## Automated Mailings

Bulk targets work in `mailings.yml`:

### All Players (Persistent)
```yaml
mailings:
  daily-reward:
    receiver: "all"
    message: "&eDaily reward available!"
```

### Currently Online
```yaml
mailings:
  restart-warning:
    receiver: "allonline"
    message: "&cServer restarting soon!"
```

### Specific Players
```yaml
mailings:
  vip-reward:
    receiver: "Steve;Alex;Notch"
    message: "&6VIP exclusive reward!"
```

## Target Normalization

`allonline` targets are normalized before storage:

**At send time:**
```
Target: allonline
Players online: Steve, Alex, Notch
```

**After normalization:**
```
Target stored as: Steve;Alex;Notch
```

**Benefit:** Scheduled deliveries reach the correct recipients even if player list changes after the mail is created. Normalization happens immediately, so the stored receiver list is fixed once you save the mail.

## Use Case Examples

### Event Announcement (Current Players)
```bash
/lmb send allonline &6Event starting in spawn! | [tp %player% spawn]
```

### Permanent Rule Update (Everyone)
```bash
/lmb send all &c&lRULE UPDATE\n&r\n&7New griefing policy in effect.\n&eType /rules for details.
```

### Team Reward (Specific Players)
```bash
/lmb send Steve;Alex;Notch &aTournament winners!\n&7You each received 64 diamonds. | [give %player% diamond 64]
```

### Scheduled Maintenance (Future Snapshot)
```bash
/lmb send allonline &eMaintenance starts in 1 hour! | schedule:2025:10:03:14:00
```

## Best Practices

### Use `allonline` for:
- Time-sensitive announcements
- Server restarts
- Current event notifications
- Immediate broadcasts

### Use `all` for:
- Permanent announcements
- Rule changes
- Update notifications
- Welcome messages (alternative to FIRST_JOIN)

### Use specific players for:
- Team/group rewards
- Targeted announcements
- Private group messages
- Contest winners

## Troubleshooting

### Mail not received by all players
- Verify spelling of player names (case-sensitive)
- Check if players exceeded mailbox capacity
- Confirm players have required permission (if set)
- Review expiration settings

### `allonline` sent to wrong players
- Remember: snapshots at send time (or schedule time)
- Players who join later won't receive it
- Use `all` for persistent mail instead

### Cannot send bulk mail
- Verify `lammailbox.admin` permission
- Check command syntax (semicolon separator)
- Ensure target type is spelled correctly
