# Offline Mail Delivery

Send mail and item attachments to any player, regardless of their online status. Items remain server-side until claimed, ensuring secure delivery without risk of loss.

## Use Cases

- Reward players for events or achievements while they're offline
- Send compensation items without waiting for players to log in
- Automate gift delivery from other plugins or scheduled tasks

## How It Works

1. Admin composes mail through GUI or `/lmb send` command
2. Mail is stored in the selected backend (YAML or SQLite)
3. Player receives notification when they join the server
4. Player opens mailbox and claims items when convenient
5. Items are transferred directly to player inventory with space validation

## Features

- Items stored server-side until claimed
- No risk of item loss due to offline status
- Automatic inventory space checking
- Support for any ItemStack type
- Namespace ID support (e.g., `minecraft:diamond 64`)
