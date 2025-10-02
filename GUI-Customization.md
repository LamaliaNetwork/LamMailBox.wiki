# GUI Customization

LamMailBox builds every inventory screen from `config.yml`. Each screen lives under `gui.<screen>` and can be fully re-skinned by editing titles, items, lore, and decoration entries.

## Available Screens

- `gui.main` – player mailbox view
- `gui.sent-mail` – sent mail history
- `gui.mail-view` – detail view for received mail
- `gui.sent-mail-view` – detail view for sent mail
- `gui.create-mail` – compose interface
- `gui.items` – item attachment editor
- `gui.command-items-editor` – command item list
- `gui.command-item-creator` – command item editor

## Layout Structure

Every screen follows the same structure: a title/size, optional `decoration`, and an `items` section.

```yaml
gui:
  main:
    title: '&8ᴍᴀɪʟʙᴏx'
    size: 45
    decoration:
      border:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: ' '
        slots: [0,1,2,3,4,5,6,7,8,9,17,18,26,27,35,36,37,38,39,40,41,42,43,44]
    items:
      create-mail:
        enabled: true
        material: WRITABLE_BOOK
        name: '&6ᴄʀᴇᴀᴛᴇ ɴᴇᴡ ᴍᴀɪʟ'
        lore:
          - '&7ᴄʟɪᴄᴋ ᴛᴏ ᴄᴏᴍᴘᴏsᴇ'
        slot: 44
      mail-display:
        enabled: true
        material: MAP
        name: '&6ғʀᴏᴍ: &f%sender%'
        message-prefix: '&f'
        lore:
          - '&7ᴄʟɪᴄᴋ ᴛᴏ ᴠɪᴇᴡ'
          - '&cᴇxᴘɪʀᴇs: &f%expire_date%'
        slots: [10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32,33,34,37,38,39,40,41,42]
```

- Use `slot` for single-slot items and `slots` for multi-slot layouts.
- Any item can be hidden by setting `enabled: false`.
- Decoration entries are non-interactive fillers unless `command` or `commands` are defined.

## Enabling or Hiding Elements

```yaml
gui:
  create-mail:
    items:
      schedule-clock:
        enabled: false  # Hide scheduling controls entirely
```

Disabled items keep their configuration so they can be re-enabled later. Some controls (for example `items-chest`) automatically fall back to a glass filler when a player lacks the required permission.

## Permission-Driven Visibility

LamMailBox combines configuration flags with runtime permissions:

| Feature | Permission check |
|---------|------------------|
| Compose GUI access | `lammailbox.compose` |
| Add items button in compose GUI | `settings.permissions.add-items` (default `lammailbox.items`) |
| Command item editor & schedule clock | `settings.admin-permission` (default `lammailbox.admin`) |
| Sent mail delete button | `settings.permissions.delete` (default `lammailbox.delete`) |

Players without the required permission either see a filler item or nothing at that slot, keeping the interface clean for non-admin users.

## Decoration Commands

Decorations can execute console commands when clicked. Placeholders support player context.

```yaml
gui:
  main:
    decoration:
      reward-toggle:
        enabled: true
        material: LIGHT_WEIGHTED_PRESSURE_PLATE
        name: '&bTrigger Reward'
        lore:
          - '&7Runs console commands on click.'
        slots: [22]
        commands:
          - 'lp user %player% parent add reward'
          - 'say %player% (%uuid%) triggered the reward!'
```

Available placeholders inside decoration commands:
- `%player%` – player name
- `%uuid%` – player UUID

## Placeholder Support in Items

Mail display entries expose several placeholders:

- `%sender%`, `%receiver%`
- `%sent_date%`, `%expire_date%`
- `%message%` (single-line preview)
- `%schedule_time%`, `%expire_time%` in schedule clock lore
- `%count%` for command item summaries

Use `message-prefix` to append formatted message lines below the lore, as shown in the default `mail-display` configuration.

## Slot Reference

```
 0  1  2  3  4  5  6  7  8
 9 10 11 12 13 14 15 16 17
18 19 20 21 22 23 24 25 26
27 28 29 30 31 32 33 34 35
36 37 38 39 40 41 42 43 44
45 46 47 48 49 50 51 52 53
```

- Slots 0–8 are the top row; 45–53 are the bottom row.
- Inventory sizes must be multiples of 9 (up to 54).

## Color and Formatting Codes

All text fields run through `LamMailBox.colorize`, so standard `&` codes apply.

| Code | Result | Code | Result |
|------|--------|------|--------|
| `&0` | Black | `&l` | Bold |
| `&1` | Dark Blue | `&m` | Strikethrough |
| `&2` | Dark Green | `&n` | Underline |
| `&3` | Dark Aqua | `&o` | Italic |
| `&4` | Dark Red | `&r` | Reset |
| `&5` | Dark Purple |  |  |
| `&6` | Gold |  |  |
| `&7` | Gray |  |  |
| `&8` | Dark Gray |  |  |
| `&9` | Blue |  |  |
| `&a` | Green |  |  |
| `&b` | Aqua |  |  |
| `&c` | Red |  |  |
| `&d` | Light Purple |  |  |
| `&e` | Yellow |  |  |
| `&f` | White |  |  |

Example:

```yaml
name: '&6&lImportant Button'
lore:
  - '&7&oClick to continue'
```

Line breaks inside lore are configured with YAML arrays; use `\n` only when configuring message previews (e.g., `%message%`).

## Multi-Slot Items

Items that represent collections (mail lists, attachments) accept multiple `slots` and automatically paginate when combined with command items.

```yaml
gui:
  mail-view:
    items:
      items-display:
        enabled: true
        slots: [10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32,33,34]
```

Pagination buttons live under `gui.mail-view.items.pagination` with dedicated entries for previous/next arrows and a page indicator.

## Command Item Editors

Customize the command item interfaces through `gui.command-items-editor` and `gui.command-item-creator`. These screens control the material, lore, and button layout players see while building command bundles.

## Sample Customization

```yaml
gui:
  create-mail:
    title: '&6&lCompose Mail'
    size: 27
    decoration:
      border:
        enabled: true
        material: BLUE_STAINED_GLASS_PANE
        name: ' '
        slots: [0,1,2,3,4,5,6,7,8,9,17,18,19,20,21,22,23,24,25,26]
    items:
      receiver-head:
        enabled: true
        material: PLAYER_HEAD
        name: '&bRecipients'
        adminlore:
          - '&7Click to enter targets (all, allonline, name;name)'
        lore:
          - '&7Click to choose a receiver'
        slot: 10
      items-chest:
        enabled: true
        material: ENDER_CHEST
        name: '&aAttachments'
        lore:
          - '&7Drag items into the editor'
        slot: 13
      send-button:
        enabled: true
        material: GREEN_TERRACOTTA
        name: '&aSend Mail'
        lore:
          - '&7Delivers immediately (or at scheduled time)'
        slot: 26
```

## Applying Changes

After editing `config.yml`, run:

```bash
/lmbreload
```

Reloading rebuilds every GUI from disk, applies new lore, materials, slots, and decoration commands, and re-registers command aliases if they changed.
