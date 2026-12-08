# Configuration

Android Presence is configured through a YAML file:

```text
~/.config/android-presence/config.yaml
```

The installer creates this file on the first installation. Existing configuration is preserved during updates.

To edit it:

```bash
nano ~/.config/android-presence/config.yaml
```

Validate the file before restarting the service:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --validate-config
```

Valid changes are reloaded automatically while the daemon is running. Invalid changes are logged and ignored; the last valid configuration remains active.

## Discord

```yaml
discord:
  client_id: "YOUR_DISCORD_APPLICATION_ID"
  application_name: ""
  reconnect_interval: 10
  presence_refresh_interval: 15
```

| Option | Description |
|---|---|
| `client_id` | Numeric Application ID from the Discord Developer Portal. Required for normal daemon operation. |
| `application_name` | Optional activity-name override for clients that support the RPC `name` field, such as Vesktop and Vencord. The official Discord client ignores this field. |
| `reconnect_interval` | Minimum interval, in seconds, between Discord IPC reconnection attempts. |
| `presence_refresh_interval` | How often the current activity is republished, helping detect Discord restarts. |

Create a Discord application in the [Discord Developer Portal](https://discord.com/developers/applications) and copy its Application ID into `client_id`.

## ADB

```yaml
adb:
  executable: /usr/bin/adb
  device: auto
  timeout: 15
  reconnect: true
  reconnect_interval: 5
  endpoint: ""
```

| Option | Description |
|---|---|
| `executable` | Path to the ADB executable. |
| `device` | `auto` selects the only authorized device. Set a serial to select one device explicitly. |
| `timeout` | Timeout in seconds for ADB commands. |
| `reconnect` | Enables automatic connection attempts when `endpoint` is configured. |
| `reconnect_interval` | Interval between automatic ADB connection attempts. |
| `endpoint` | Optional wireless ADB endpoint, such as `192.168.1.20:5555`. |

With `device: auto`, exactly one authorized device must be available. If multiple devices are connected, set `device` to the intended serial shown by `adb devices -l`.

USB and wireless devices, as well as Waydroid when exposed through ADB, use the same settings.

## Presence

```yaml
presence:
  poll_interval: 5
  idle_behavior: clear
  unavailable_behavior: keep
  unavailable_clear_after: 30
  default_icon_key: waydroid
  default_icon_text: Android
  show_package_name: true
  show_elapsed_time: true
  idle_details: Idle
```

| Option | Description |
|---|---|
| `poll_interval` | Interval, in seconds, between foreground-app checks. |
| `idle_behavior` | `clear` removes the activity when no foreground app is detected; `show_idle` publishes an idle activity. |
| `unavailable_behavior` | `keep` retains the last activity during an ADB outage; `clear` clears it. |
| `unavailable_clear_after` | With `keep`, clears stale activity after this many seconds without ADB. Set to `0` to disable the timeout. |
| `default_icon_key` | Fallback Discord asset key when no custom or database icon is available. |
| `default_icon_text` | Tooltip for the fallback large image. |
| `show_package_name` | Includes the Android package ID in the activity state when enabled. |
| `show_elapsed_time` | Includes the session start time when enabled. |
| `idle_details` | Details text used when `idle_behavior` is `show_idle`. |

The sample configuration keeps `waydroid` as the fallback asset key for compatibility with existing Discord applications. Change it if your Discord application uses a different asset key.

## Applications

```yaml
apps:
  ignored_packages:
    - com.android.launcher3
  custom: {}
```

`ignored_packages` lists package IDs that should be treated as idle rather than published as an app activity.

Use `custom` to override metadata for specific packages:

```yaml
apps:
  ignored_packages:
    - com.android.launcher3

  custom:
    com.example.game:
      name: Example Game
      details: Playing Example Game
      state: In a match
      icon: https://example.com/game-icon.png
      large_text: Example Game
      small_image: game_class
      small_text: Character class
      application_name: Example Game
      # client_id: "123456789012345678"
      buttons:
        - label: Official Website
          url: https://example.com
```

Supported per-app fields:

| Field | Description |
|---|---|
| `name` | Display name used to build the default details text. |
| `details` | Main activity details line. |
| `state` | Activity state line. |
| `icon` | Large image: a Discord asset key or public HTTP(S) URL. |
| `large_text` | Tooltip for the large image. |
| `small_image` | Optional small Discord asset key. |
| `small_text` | Tooltip for the small image. |
| `application_name` | Optional RPC activity-name override on clients that support it. |
| `client_id` | Optional numeric Discord Application ID used while this package is focused. |
| `buttons` | Optional list of up to two activity buttons, each with `label` and `url`. |

Custom values override corresponding database values. See [Application database](application-database.md) for the lookup order and database management.

Discord asset keys must exist in the Rich Presence Art Assets of the selected Discord application. Public image URLs do not need to be uploaded as Discord assets.

## Database lookup

```yaml
database:
  auto_lookup: true
  timeout: 8
  cooldown: 600
```

| Option | Description |
|---|---|
| `auto_lookup` | Looks up unknown focused packages on public Google Play listings and caches discovered metadata. Set to `false` to disable automatic network lookups. |
| `timeout` | Timeout in seconds for a lookup. |
| `cooldown` | Delay, in seconds, before retrying a package after a failed lookup. |

Only the Android package name is sent to the Google Play lookup.

## Runtime and logging

```yaml
runtime:
  config_reload_interval: 3

logging:
  level: INFO
  file: ~/.local/state/android-presence/android-presence.log
```

`config_reload_interval` controls how often the daemon checks the YAML file for changes.

`logging.level` accepts `DEBUG`, `INFO`, `WARNING` or `ERROR`. `logging.file` sets the log file path.

## Applying changes

Most valid YAML changes are applied automatically. To restart manually:

```bash
systemctl --user restart android-presence.service
```

Check the service and its logs with:

```bash
systemctl --user status android-presence.service
journalctl --user -u android-presence.service -f
```
