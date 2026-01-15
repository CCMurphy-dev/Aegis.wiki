# Configuration

## Accessing Settings

Right-click the layout button (left side of menu bar) → **Settings**

Or open Settings via the context menu on any space indicator.

---

## Settings Categories

### General

| Setting | Description |
|---------|-------------|
| Launch at Login | Start Aegis automatically when you log in |
| Check for Updates | Manually check for new versions |
| Yabai Integration | View status and run setup if needed |

### Menu Bar

| Setting | Description | Default |
|---------|-------------|---------|
| Height | Menu bar height in pixels | 28 |
| Padding | Horizontal padding | 12 |
| Corner Radius | Rounded corners | 8 |
| Background Opacity | Transparency level | 0.9 |

### Space Indicators

| Setting | Description | Default |
|---------|-------------|---------|
| Circle Size | Size of space number circle | 20 |
| Icon Size | Size of window icons | 16 |
| Max Icons | Maximum icons before overflow | 4 |
| Show Stack Badge | Display count for stacked windows | On |

### Notch HUD

| Setting | Description | Default |
|---------|-------------|---------|
| Auto-hide Delay | Seconds before HUD hides | 1.5 |
| Progress Bar Width | Width of volume/brightness bar | 120 |
| Progress Bar Height | Height of the bar | 4 |

### System Status

| Setting | Description | Default |
|---------|-------------|---------|
| Show Battery | Display battery indicator | On |
| Show WiFi | Display network indicator | On |
| Show Clock | Display time | On |
| Show Date | Display date | On |
| Date Format | Long (January 15) or Short (1/15) | Short |
| Battery Low Level | Threshold for yellow color | 20% |
| Battery Critical Level | Threshold for red color | 10% |
| Show Focus Name | Display Focus mode name | Off |

### Animation

| Setting | Description | Default |
|---------|-------------|---------|
| Spring Response | Animation snappiness (lower = snappier) | 0.3 |
| Spring Damping | Bounciness (higher = less bounce) | 0.8 |
| Fade Duration | Opacity transition time | 0.2 |

---

## Config File Locations

All Aegis configuration is stored in:

```
~/.config/aegis/
```

### Contents

| File | Description |
|------|-------------|
| `aegis-yabai-notify` | Notification script for yabai events |
| `yabai.pipe` | FIFO pipe for instant updates (created at runtime) |
| `yabairc-snippet.sh` | Snippet to add to your .yabairc |

### UserDefaults

Settings are stored in UserDefaults (macOS preferences system):

```
~/Library/Preferences/com.ccmurphy.aegis.plist
```

### Logs

```
~/Library/Logs/Aegis/aegis.log
```

Logs rotate automatically at 5MB.

---

## Resetting Configuration

### Reset All Settings

```bash
defaults delete com.ccmurphy.aegis
```

### Reset Yabai Integration

```bash
rm -rf ~/.config/aegis
# Then re-run setup on next launch
```

### Full Reset

```bash
# Remove preferences
defaults delete com.ccmurphy.aegis

# Remove config directory
rm -rf ~/.config/aegis

# Remove yabairc integration (edit manually)
# Delete lines between AEGIS_INTEGRATION_START and AEGIS_INTEGRATION_END
```

---

## Advanced Configuration

### Hiding Native Menu Bar

Use Yabai's `menubar_opacity` setting in your `.yabairc`:

```bash
yabai -m config menubar_opacity 0.0
```

### Keyboard Shortcuts

Aegis doesn't define global hotkeys - use [skhd](https://github.com/koekeishiya/skhd) for that.

Example skhd configuration:

```bash
# Focus spaces
alt - 1 : yabai -m space --focus 1
alt - 2 : yabai -m space --focus 2
alt - 3 : yabai -m space --focus 3

# Move windows to space
shift + alt - 1 : yabai -m window --space 1
shift + alt - 2 : yabai -m window --space 2
shift + alt - 3 : yabai -m window --space 3

# Layout actions
alt - r : yabai -m space --rotate 90
alt - b : yabai -m space --balance
alt - t : yabai -m window --toggle float
```

Aegis will reflect all changes instantly via the FIFO pipe integration.

### Excluded Apps

Some apps are automatically excluded from space indicators:
- Aegis itself
- Finder desktop
- System UI elements

---

## Import/Export Settings

Currently, settings must be manually transferred between machines by copying:

1. `~/Library/Preferences/com.ccmurphy.aegis.plist`
2. `~/.config/aegis/`

A built-in import/export feature is planned for a future release.
