# Troubleshooting

This page covers common problems with ADB detection, Discord IPC and the Android Presence user service.

## Run the diagnostic command

Start with:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --doctor
```

It checks the configuration, ADB executable and device, foreground detection, Discord IPC, the user systemd service, application database and log directory.

Validate the YAML separately:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --validate-config
```

## ADB cannot find the device

Check the host ADB server:

```bash
adb devices -l
```

The device must appear with state `device`.

- `unauthorized`: unlock Android and accept the USB or wireless debugging authorization prompt.
- No device listed: check the USB cable, USB debugging setting, wireless ADB connection and host permissions.
- More than one authorized device: set `adb.device` to the desired serial in `config.yaml`, or disconnect the other devices when using `auto`.

For wireless ADB, connect using the endpoint shown by Android:

```bash
adb connect ANDROID_IP:PORT
adb devices -l
```

Do not run ADB or Android Presence with `sudo`. The application uses the ADB server belonging to the logged-in desktop user.

If automatic connection is desired, configure `adb.reconnect: true` and set `adb.endpoint` in the YAML file.

## The wrong device is selected or multiple devices are connected

With:

```yaml
adb:
  device: auto
```

Android Presence requires exactly one authorized device. To select one explicitly, copy its serial from `adb devices -l`:

```yaml
adb:
  device: "DEVICE_SERIAL"
```

Then validate the configuration and allow the daemon to reload it, or restart the service.

## Foreground app is not detected

Check what Android Presence currently detects:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --current
```

The detector reads the focused window from `adb shell dumpsys window`. If it prints `idle`, verify that the Android device is connected and that an app is actually in the foreground.

Packages listed under `apps.ignored_packages` are intentionally treated as idle. Remove a package from that list if you want it to publish presence.

You can list installed package IDs with:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --packages
```

Filter to user-installed or system packages:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --packages --user
~/.local/share/android-presence/.venv/bin/android-presence --packages --system
```

Search package IDs:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --packages --search fate
```

## Discord activity does not appear

Check that the Discord desktop client is running in the same user session as Android Presence. The application connects through the local Discord IPC interface; it does not publish Rich Presence through a Discord bot or a remote API.

Verify that `discord.client_id` contains the numeric Application ID from the Discord Developer Portal:

```yaml
discord:
  client_id: "123456789012345678"
```

Then test the connection:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --test
```

If Discord was restarted, Android Presence periodically reconnects and republishes the activity. Check the service log for connection or RPC errors.

## The activity has the wrong name or image

Inspect the effective metadata for the package:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --db-lookup com.example.game
```

Metadata priority is:

1. `apps.custom` in `config.yaml`.
2. User database.
3. Bundled database.
4. Fallback values.

Check that the image URL is publicly reachable or that the Discord asset key exists in the Developer Application selected for that package.

The official Discord client uses the Developer Application name. `application_name` is only honored by clients that support the RPC `name` field, such as Vesktop, Equibop and Vencord. To change the application name in the official client per game, configure a separate `client_id` for that package.

See [Application database](application-database.md) for details.

## Unknown package has no metadata

Unknown apps can be looked up automatically when `database.auto_lookup` is enabled. The lookup uses the public Google Play listing and caches successful results in the user database.

You can also try manually:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --db-fetch com.example.game
```

If no listing is found, add the name and icon manually with `--db-set`.

## Service fails to start

Check the service status:

```bash
systemctl --user status android-presence.service
```

Read recent logs:

```bash
journalctl --user -u android-presence.service -b
```

Follow logs live:

```bash
journalctl --user -u android-presence.service -f
```

After changing the service unit manually, reload systemd:

```bash
systemctl --user daemon-reload
systemctl --user restart android-presence.service
```

The installer manages a user service. Do not run it with `sudo`.

## Configuration changes are ignored

The daemon reloads valid YAML changes periodically. If an edit is invalid, the new configuration is rejected and the last valid configuration remains active.

Run:

```bash
~/.local/share/android-presence/.venv/bin/android-presence --validate-config
```

Then inspect the log for the validation error. YAML indentation is significant; use spaces rather than tabs.

## Find the log file

The default log path is:

```text
~/.local/state/android-presence/android-presence.log
```

The path and log level can be changed in the `logging` section of `config.yaml`.

For service-managed logs, `journalctl` is usually the quickest way to inspect startup errors.
