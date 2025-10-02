# Sending Mail

Learn how to send mail from the GUI or command line, attach items or commands, and make sure players receive messages even when they are offline.

## Essentials

**Compose from the GUI**
- Open your mailbox with `/lmb` (aliases: `/mailbox`, `/mail`, `/mb`).
- Click the quill labelled “Create Mail”.
- Choose the receiver (single player, semicolon list, `all`, or `allonline`), enter the message, add optional attachments, then press **Send**.

**Send from commands**
- Basic syntax: ``/lmb send <targets> <message>`` (requires `lammailbox.admin`).
- Use colour codes (`&a`) and `\n` for line breaks; Unicode symbols are supported.
- Example: ``/lmb send Steve &6&lWELCOME\n&r&7Grab your starter kit!``

**Offline delivery is automatic**
- Mail is stored server-side (YAML or SQLite) until the player claims it.
- Players receive a chat/title/sound notification when they next join, then open `/lmb` to collect items.
- Inventory space is validated before items transfer; nothing is lost if slots are full.

## Options Catalog

- **Bulk targets**: `player1;player2`, `allonline` (snapshot of current players), or `all` (persistent for everyone, including future joins).
- **Scheduling**: add `| schedule:YYYY:MM:DD:HH:mm` in the command or click the clock in the GUI (admin permission required).
- **Expiration**: add `| expire:YYYY:MM:DD:HH:mm` to auto-delete unclaimed mail.
- **Item attachments**: Add through the GUI editor; any ItemStack works. Items are cloned on save to prevent dupes.
- **Command bundles**: Add command items in the GUI or via `[command1, command2]` syntax when using `/lmb send`. Commands run as console and accept `%player%`.
- **Formatting helpers**: The compose GUI lore previews your current receiver/message; use the `message` button to re-open chat input anytime.

### Scenario gallery

| Goal | How to do it |
|------|--------------|
| Welcome gift with items | GUI: create mail → add cookies in attachments → send.  
Command: ``/lmb send Steve &aWelcome back!`` (items handled via GUI session). |
| Reward multiple winners | ``/lmb send Steve;Alex;Notch &6Congrats on winning!`` |
| Restarts warning for online players | ``/lmb send allonline &cServer restart in 5 minutes!`` |
| Persistent announcement for everyone | ``/lmb send all &eNew rules posted at spawn!`` |
| Timed delivery | ``/lmb send all &6Double XP Weekend! | schedule:2025:10:04:12:00`` |
| Limited-time offer | ``/lmb send Steve &bFlash sale ends soon! | expire:2025:10:05:23:59`` |
| Attach console actions | ``/lmb send Steve &aVIP unlocked! | [lp user %player% parent add vip, title %player% title {"text":"Enjoy!","color":"gold"}]`` |
| Preview command bundles in GUI | From compose screen, click the command block → add a bundle (material + lore + commands) so players can see what they trigger. |

## Quick Fixes

| Symptom | Fix |
|---------|-----|
| Player never sees mail | Confirm they have `lammailbox.open`, ensure message wasn’t scheduled for the future, and check that notifications are enabled in `config.yml` (`settings.notification`). |
| Mail can’t be sent to target | Verify spelling/case, confirm you have `lammailbox.admin` for bulk/scheduled options, and ensure semicolon lists don’t contain trailing spaces. |
| Inventory full on claim | Increase inventory space or delete other mail; senders can remind players to free slots (items stay in storage until claimed). |
| Formatting looks wrong | Make sure colour codes use `&` (not `§`) and escape YAML special characters when editing config files (`"` inside command strings). |

Need recurring delivery? Continue to **[Automated Mailings](Automated-Mailings)**. For configuration tweaks (notifications, permissions, backend) see **[Configuration](Configuration)**.
