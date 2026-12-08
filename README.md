# Android Presence

Discord Rich Presence for applications running on Android devices, using ADB. Supports physical Android devices and Android environments such as Waydroid, as long as they are reachable through ADB.

## Screenshots

![Discord Rich Presence](screenshots/Screenshot_20261112_133834.png)

![Discord Rich Presence](screenshots/Screenshot_20261113_111554.png)

## Zero-root principles

- The Python daemon always runs as the logged-in user.
- Integration uses the user's ADB server and an authorized Android ADB device.
- Startup is managed by `systemd --user`.
- Configuration and logs live in the user's home directories.
- No root service, privileged helper, shared `/tmp` state file, or elevated installer is used.
- The user service applies additional systemd sandboxing where compatible with desktop Discord IPC and ADB.

If a future feature appears to require root, the project should first seek an unprivileged ADB, user-session, or Android/ADB interface instead.

See [`CHANGELOG.md`](docs/CHANGELOG.md) for version history.

## Licensing and upstream

This project is distributed under the MIT License. See [LICENSE](LICENSE) for the full text.
