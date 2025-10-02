# Rich Messages

LamMailBox supports formatted text messages with colors and line breaks for better visual presentation.

## Color Codes

All message fields support Minecraft color codes using the `&` prefix.

### Color Chart

| Code | Color | Example |
|------|-------|---------|
| `&0` | Black | `&0Black text` |
| `&1` | Dark Blue | `&1Dark blue text` |
| `&2` | Dark Green | `&2Dark green text` |
| `&3` | Dark Aqua | `&3Dark aqua text` |
| `&4` | Dark Red | `&4Dark red text` |
| `&5` | Dark Purple | `&5Dark purple text` |
| `&6` | Gold | `&6Gold text` |
| `&7` | Gray | `&7Gray text` |
| `&8` | Dark Gray | `&8Dark gray text` |
| `&9` | Blue | `&9Blue text` |
| `&a` | Green | `&aGreen text` |
| `&b` | Aqua | `&bAqua text` |
| `&c` | Red | `&cRed text` |
| `&d` | Light Purple | `&dLight purple text` |
| `&e` | Yellow | `&eYellow text` |
| `&f` | White | `&fWhite text` |

### Format Codes

| Code | Effect | Example |
|------|--------|---------|
| `&l` | Bold | `&lBold text` |
| `&m` | Strikethrough | `&mStrikethrough text` |
| `&n` | Underline | `&nUnderlined text` |
| `&o` | Italic | `&oItalic text` |
| `&r` | Reset | `&cRed &rNormal` |

## Line Breaks

Use `\n` to create multi-line messages:

```bash
/lmb send Steve &aWelcome to the server!\n&7We hope you enjoy your stay.\n&eCheck out /spawn for info.
```

**Result:**
```
Welcome to the server!
We hope you enjoy your stay.
Check out /spawn for info.
```

## Combining Formatting

Mix colors and formats for rich text:

```bash
/lmb send Steve &6&lIMPORTANT NOTICE\n&r\n&eYour VIP rank has been activated!\n&7Enjoy your perks.
```

**Result:**
```
IMPORTANT NOTICE (gold, bold)

Your VIP rank has been activated! (yellow)
Enjoy your perks. (gray)
```

## Usage Examples

### Simple colored message
```bash
/lmb send Steve &aThank you for voting!
```

### Multi-line announcement
```bash
/lmb send all &6&lSERVER UPDATE\n&r\n&eNew features:\n&7- Custom enchants\n&7- New spawn area\n&7- Bug fixes
```

### Styled notification
```bash
/lmb send Steve &d&l✦ &5&lVIP REWARD &d&l✦\n&r\n&fYou received:\n&e- 64 Diamonds\n&e- Fly permission
```

### Warning message
```bash
/lmb send allonline &c&l⚠ WARNING ⚠\n&r\n&eServer restart in 5 minutes!\n&7Please find a safe location.
```

## Mailings Configuration

Color codes work in `mailings.yml`:

```yaml
mailings:
  welcome-new-players:
    message: "&6&lWELCOME!\n&r\n&aWe're glad you joined our server.\n&7Type /help to get started."
```

## GUI Configuration

Color codes work in `config.yml` GUI elements:

```yaml
gui:
  main:
    items:
      create-mail:
        name: "&e&lCompose Mail"
        lore:
          - "&7Click to create a new message"
          - "&8Requires permission"
```

## Best Practices

### Readability
- Use contrasting colors for emphasis
- Don't overuse bold/italic
- Separate sections with line breaks
- Reset formatting with `&r` when changing styles

### Consistency
- Use the same colors for similar message types:
  - `&a` (green) for success/positive
  - `&c` (red) for errors/warnings
  - `&e` (yellow) for information
  - `&7` (gray) for secondary text

### Accessibility
- Avoid color-only communication
- Include text descriptions
- Use formatting (bold/underline) for emphasis
- Consider colorblind-friendly combinations

## Unicode Characters

Minecraft supports Unicode characters for decorative elements:

**Common symbols:**
- `✦` - Sparkle
- `⚠` - Warning
- `✓` - Checkmark
- `✗` - X mark
- `►` - Arrow
- `★` - Star
- `♦` - Diamond
- `»` - Double angle

**Usage:**
```bash
/lmb send Steve &a✓ &7Task completed!
/lmb send all &c⚠ &eImportant announcement
/lmb send Steve &6★ &eDaily Reward &6★
```

## Testing Messages

Use `/lmb send` to yourself for previewing:

```bash
/lmb send YourName &6&lTest Message\n&r\n&eThis is how it will look.\n&7Secondary text.
```

Open your mailbox to verify formatting appears correctly.

## Limitations

- No support for hex colors (use named colors only)
- No support for RGB formatting
- No click/hover actions in mail body
- Line breaks limited to `\n` (no `<br>` or other tags)
- Maximum message length determined by storage backend

## Format Reset

Always use `&r` to reset formatting before changing styles:

**Good:**
```
&6&lTitle\n&r\n&7Normal text
```

**Bad (formatting bleeds):**
```
&6&lTitle\n&7Normal text  # Still bold!
```

## Color Code Cheat Sheet

**Messages by purpose:**

Success:
```
&a✓ Operation successful
```

Error:
```
&c✗ Something went wrong
```

Information:
```
&e► Important information
```

Warning:
```
&6⚠ Please read carefully
```

Highlight:
```
&b&lSPECIAL OFFER&r &7- Check it out!
```
