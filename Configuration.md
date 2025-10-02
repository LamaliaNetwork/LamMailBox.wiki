# Configuration

This page highlights the core settings you are most likely to tweak after installing LamMailBox.

## Core Settings (`config.yml`)

| Setting | Why it matters                                                                                                                                             |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `settings.notification.*` | Toggle chat, title, and sound alerts. Set `chat-enabled`, `title-enabled`, `sound`, `volume`, `pitch`, and `join-notification` to match your server style. |
| `messages.*` / `titles.*` | Customise the text shown in notifications and GUI prompts. LamMailBox supports standard `&` colour codes.                                                  |
| `settings.command-aliases.base` | First value becomes the clickable command suggestion (e.g. `/mail view <id>`).                                                                             |
| `gui.*` sections | Control every inventory title, icon, lore, filler, and command item. For full theming guidance, see [GUI Customization](GUI-Customization).                |

Tip: run `/lmbreload` after editing to apply changes without restarting.

## Storage Choices (`storage.yml`)

| Backend | Best for | Notes |
|---------|----------|-------|
| `yaml`  | Small servers (< ~1000 mails) | Easy manual inspection (`plugins/LamMailBox/database.yml`). Sequential file IO makes huge datasets slower. |
| `sqlite` | High-volume or long-term retention | Stores data in `plugins/LamMailBox/mailbox.db`. Handles thousands of mails with less lag but requires DB tools for manual edits. |

**Switching backends safely**
1. Back up your `plugins/LamMailBox` folder.
2. Ensure the *target* backend is empty (delete `mailbox.db` or `database.yml` copy after backup).
3. Run `/lmbmigrate <source> <target>` (e.g. `yaml sqlite`).
4. Update `storage.yml` to the new type and `/lmbreload` (or restart).

## Commands & Permissions

| Command | Role | Permission |
|---------|------|------------|
| `/lmb` | Players open their own mailbox. | `lammailbox.open` (default true) |
| `/lmb <player>` | Admins view other inboxes. | `lammailbox.open.others` |
| `/lmb send …` | Compose via chat (bulk targets, scheduling, command bundles). | `lammailbox.admin` |
| `/lmb mailings` | View automation dashboard. | `lammailbox.admin` |
| `/lmbreload` | Reload configs, schedules, messages. | `lammailbox.reload` |
| `/lmbmigrate …` | Move data between YAML ↔ SQLite. | `lammailbox.migrate` |

GUI-specific permissions are wired to `settings.permissions`:
- `compose` → controls access to the Create Mail button.
- `add-items` → toggles the attachment editor.
- `delete` → enables deleting sent records.
Adjust those keys if you prefer granular nodes (e.g., `lammailbox.compose` for trusted players, admins retain `lammailbox.admin`).

## Further Customization

- **Mail look & feel**: follow [GUI Customization](GUI-Customization) for slot maps, icon themes, and decoration commands.
- **Messages & localisation**: keep phrases in `messages.yml` to preserve translations; avoid hardcoding strings in code.
- **Automation deep dive**: see [Automated Mailings](Automated-Mailings) for cron tips and management.
- **Sending workflows**: return to [Sending Mail](Sending-Mail) for everything players and admins can do manually.
