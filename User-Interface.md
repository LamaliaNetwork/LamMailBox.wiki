# User Interface

LamMailBox renders several inventory screens to manage mail. All layouts, materials, and lore are defined in `config.yml` and can be tailored to match your server theme.

## Main Mailbox (`gui.main`)

**Access:** `/lmb`, `/mailbox`, `/mail`, or `/mb`

**Components:**
- **Mail grid:** Slots from `gui.main.items.mail-display.slots` show received mail, newest first. Each entry includes the sender name, expiration date, and optional message preview.
- **Admin mail styling:** When viewing mail sent by administrators, the plugin uses `admin-mail-display` for separate formatting.
- **Create button:** `create-mail` opens the compose interface for players with `lammailbox.compose`. When you are viewing another player's mailbox via `/lmb as`, the button shows the disabled lore from the configuration.
- **Sent mail button:** `sent-mail` jumps to the sent-mail history screen.
- **Decoration:** Borders and fillers are defined under `gui.main.decoration` and keep the layout tidy.

> **Note:** The main mailbox does not paginate; configure enough slots to fit the amount of mail you want players to see at once.

## Sent Mail (`gui.sent-mail`)

**Access:** Click the sent-mail button in the main mailbox.

**Components:**
- **Sent mail list:** Entries from `gui.sent-mail.items.sent-mail-display.slots` list all mail you have sent (or the player you are viewing as).
- **Back button:** Returns to the main mailbox.
- **Delete button:** Visible only if the viewer has `settings.permissions.delete`. Deleting removes the record from storage after a confirmation click handled by `messages.delete-confirmation`.

## Mail View (`gui.mail-view`)

**Access:** Click any mail entry in the main mailbox or run `/lmb view <id>`.

**Components:**
- **Sender head:** Displays the sender's name (and skull when the sender is a player).
- **Message paper:** Shows the full message body with line breaks and color codes.
- **Attachments grid:** Items (and command item previews) fill the slots listed under `items-display`. The view paginates automatically when there are more attachments than fit on one page.
- **Command actions:** Command items render using `command-item` or the legacy styling (`command-legacy`) for older single-command mail.
- **Pagination controls:** `gui.mail-view.items.pagination` defines previous/next arrows and a page indicator. These only appear when multiple pages exist.
- **Claim / Dismiss button:** Claiming runs inventory checks and executes command items. For mail without rewards, the dismiss button marks it as read. Both buttons share the configured slot.

## Sent Mail View (`gui.sent-mail-view`)

**Access:** Click an entry in the sent mail screen.

**Components:**
- Receiver head and message preview (similar to the main mail view).
- Attachment grid displaying stored items and command items.
- Delete button for senders with `settings.permissions.delete`.

## Compose Mail (`gui.create-mail`)

**Opening:** Click the create mail button from the main mailbox. Players must have `lammailbox.compose` and cannot compose while viewing as another player.

**Workflow:**
- **Receiver head:** Clicking prompts a chat input. Enter a player name, semicolon-separated list, `all`, or `allonline`. The current value is shown in the lore using `current-receiver-format`.
- **Message paper:** Clicking prompts for a chat message. Players can use `\n` for line breaks and standard color codes.
- **Items chest:** Opens the item attachment editor when the player has `settings.permissions.add-items`. Without permission, LamMailBox inserts a disabled filler.
- **Command block:** Opens the command item editor for players with `settings.admin-permission` (default `lammailbox.admin`).
- **Schedule clock:** Left-click to enter a delivery schedule, right-click to set an expiration date. These options also require `settings.admin-permission`.
- **Send button:** Completes the mail creation process. If a future schedule is set, the player receives a confirmation message with the scheduled date.

## Item Attachment Editor (`gui.items`)

**Behavior:**
- A 27-slot inventory where players can drag items into the first 26 slots.
- Slot 26 contains the save button defined under `save-button`.
- Items are cloned when saved to avoid duping.
- Closing the inventory without saving keeps the previous attachment list intact.

## Command Item Interfaces

- **Command Items Editor (`gui.command-items-editor`):** Lists existing command bundles, lets players add new ones, edit existing entries, or remove them.
- **Command Item Creator (`gui.command-item-creator`):** Chat-driven interface for setting the material, display name, lore, and console commands. Each button (material selector, name editor, lore editor, commands editor, save button) can be restyled in the configuration.

## Inventory Management & Safety

- Claiming attachments checks storage slots (`settings.max-mails-per-player` governs how many active mails a recipient may have, while inventory space is validated before items are transferred).
- When inventory space is insufficient, the player receives `messages.inventory-space-needed` and the mail remains untouched.
- Command items run asynchronously on the Folia region thread to avoid main-thread blocking.
- Closing any GUI during compose returns items to the player and keeps the session open, allowing them to resume later.

## Notifications During Use

- Claiming mail sends `messages.items-claimed` (or `messages.no-items-in-mail` for text-only mail).
- Scheduling and expiration inputs confirm with `messages.schedule-set` and `messages.expire-set`.
- Attempting restricted actions triggers `messages.no-permission`.

## Customization Tips

- All titles, lore, and item materials live in `config.yml` and support color codes.
- Use decoration entries to provide branding or run console commands (with `%player%`/`%uuid%` placeholders).
- To hide advanced features from regular staff, rely on the permission-controlled slots described above.
- After editing `config.yml`, run `/lmbreload` to rebuild every GUI from disk.
