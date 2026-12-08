# Development

This document describes the source layout and the local workflow for contributing to Android Presence.

## Requirements

- Linux desktop session.
- Python 3.10 or newer.
- ADB (`android-tools` on Arch Linux).
- A running Discord desktop client for testing Rich Presence.
- An Android device or Android environment reachable through ADB.

The application and installer are designed to run as a normal user. Do not use `sudo` for development installation or execution.

## Source layout

```text
android-presence/
├── config/
│   └── config.yaml
├── docs/
├── scripts/
│   ├── install.sh
│   └── uninstall.sh
├── src/
│   └── android_presence/
│       ├── apps.py
│       ├── cli.py
│       ├── commands.py
│       ├── config.py
│       ├── database.py
│       ├── detector.py
│       ├── discord_rpc.py
│       ├── play_store.py
│       └── runtime.py
├── systemd/
│   └── android-presence.service.in
├── tests/
└── pyproject.toml
```

### Main modules

| Module | Responsibility |
|---|---|
| `cli.py` | Parses command-line arguments and selects the command or daemon. |
| `commands.py` | Implements diagnostics, package inventory and database commands. |
| `config.py` | Loads, validates and reloads YAML configuration. |
| `detector.py` | Communicates with ADB, selects a device and detects the foreground package. |
| `apps.py` | Resolves the effective activity metadata and per-app Client ID. |
| `database.py` | Loads and manages bundled and user application metadata. |
| `play_store.py` | Looks up public Google Play metadata for unknown packages. |
| `discord_rpc.py` | Manages the local Discord IPC Rich Presence connection. |
| `runtime.py` | Coordinates ADB detection, metadata resolution and activity updates. |

## Set up a development environment

From the project root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
```

The editable installation exposes the `android-presence` command while using the source tree:

```bash
android-presence --version
android-presence --help
```

Use a separate development configuration when testing:

```bash
cp config/config.yaml /tmp/android-presence-dev.yaml
```

Set a valid `discord.client_id` in that file before running the daemon.

## Run tests

Run the full test suite:

```bash
pytest
```

Run an individual test module:

```bash
pytest tests/test_detector.py
```

Tests are located in `tests/` and cover configuration, package metadata, database handling, ADB detection, Discord RPC and runtime behavior.

## Useful local checks

Compile the Python package:

```bash
python -m compileall -q src/android_presence
```

Check the CLI:

```bash
android-presence --help
android-presence --version
android-presence --validate-config --config /tmp/android-presence-dev.yaml
```

Check ADB and Discord connectivity using the development configuration:

```bash
android-presence --test --config /tmp/android-presence-dev.yaml
```

`--doctor` is also available for read-only environment diagnostics.

## Installer and service

The installer copies the source package into the per-user data directory, creates a virtual environment, installs the package and installs a `systemd --user` unit:

```text
~/.local/share/android-presence/
~/.config/android-presence/
~/.config/systemd/user/android-presence.service
```

Test installer changes only in a disposable user account or after backing up your configuration. The installer replaces the installed source tree and restarts the user service, but preserves the existing configuration file.

The uninstaller removes the program and service. By default it preserves configuration and logs:

```bash
./scripts/uninstall.sh
```

To remove configuration and logs as well:

```bash
./scripts/uninstall.sh --purge
```

## Design constraints

- Run as the logged-in desktop user; no root daemon or privileged helper.
- Use the user's ADB server and authorized ADB device.
- Use the user's local Discord IPC connection.
- Keep configuration, database and logs in user-owned directories.
- Keep Android-specific device interaction behind ADB so physical devices and ADB-accessible Android environments can use the same integration.

When changing behavior, update or add tests and keep the documentation aligned with the actual CLI and configuration schema.
