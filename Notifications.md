# Notifications

LamMailBox notifies players about new or pending mail using chat messages, titles, and sounds. All toggles live under the `settings.notification` section of `config.yml`, while the actual text comes from `messages` and `titles`.

## Chat Notifications

- Controlled by `settings.notification.chat-enabled` (default `true`).
- The clickable message is defined in `messages.new-mail-clickable` and is prefixed with `messages.prefix`.
- The plugin automatically inserts the first alias from `settings.command-aliases.base` into the `/view` command suggestion.

**Example configuration:**
```yaml
settings:
  notification:
    chat-enabled: true

messages:
  prefix: '&8[&6✉ LamMailBox&8] '
  new-mail-clickable: '&a[📬 Click to View] &fNew mail from &e%sender%'
```

## Title Notifications

- Controlled by `settings.notification.title-enabled`.
- Text and timings live under `titles.notification`.
- Supports standard `&` color codes and the `%sender%` placeholder.

```yaml
settings:
  notification:
    title-enabled: true

titles:
  notification:
    title: '&6New Mail Arrived'
    subtitle: '&eFrom %sender%'
    fadein: 10
    stay: 70
    fadeout: 20
```

## Sound Alerts

- Set `settings.notification.sound` to any valid `org.bukkit.Sound` enum value (or leave blank to disable).
- `settings.notification.volume` and `settings.notification.pitch` define playback parameters.

```yaml
settings:
  notification:
    sound: ENTITY_EXPERIENCE_ORB_PICKUP
    volume: 1.0
    pitch: 1.0
```

## Join Reminders

- Gate controlled by `settings.join-notification`.
- On join, LamMailBox replays the same notification workflow for each active mail (`chat`, `title`, `sound` as enabled).
- Automated mailings also hook into the same notification pipeline when they deliver.

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%sender%` | Name of the player or console that sent the mail |
| `%player%` | Recipient name (in decoration commands) |
| `%uuid%` | Recipient UUID (in decoration commands) |

## Customising the Command Alias in Messages

The plugin uses the first entry of `settings.command-aliases.base` when building clickable chat messages:

```yaml
settings:
  command-aliases:
    base: [mailbox, mail, mb]
```

With this configuration, players see `/mail view <id>` in the click action instead of `/lmb view <id>`.

## Disabling Notifications

- Set `settings.notification.chat-enabled` to `false` to disable chat messages.
- Set `settings.notification.title-enabled` to `false` to disable titles.
- Set `settings.notification.sound` to an empty string to suppress audio.
- Set `settings.join-notification` to `false` to skip join-time reminders entirely.

## Troubleshooting

- **No sound:** Verify the sound name is a valid Spigot sound enum and that `volume`/`pitch` are within expected ranges.
- **Clickable message missing:** Ensure the player has not disabled chat components and that `chat-enabled` is true.
- **Wrong command alias:** Confirm the desired alias is the first entry in `settings.command-aliases.base` and run `/lmbreload`.
- **Join notifications not firing:** Check `settings.join-notification` and verify the mail is still active (not expired or already claimed).
