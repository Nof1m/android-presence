# Application database

Android Presence uses an application database keyed by Android package ID. It provides display names and large-image metadata for recognized apps without requiring a separate Discord asset for every game.

## Database locations

The bundled seed database is shipped with the Python package:

```text
src/android_presence/data/apps.json
```

User-managed entries are stored separately:

```text
~/.local/share/android-presence/apps.json
```

The user database survives installer updates. Its location follows `XDG_DATA_HOME` when that variable is set.

## Lookup order

For each focused Android package, metadata is resolved in this order:

1. `apps.custom.<package>` in `config.yaml`.
2. The user database.
3. The bundled seed database.
4. The configured fallback icon and the package ID.

User database fields override matching bundled fields. The configuration's `apps.custom` values have the highest priority for fields they define.

## Inspect the database

Use the installed command:

```bash
PRESENCE="$HOME/.local/share/android-presence/.venv/bin/android-presence"
```

Print the user database path and entry counts:

```bash
"$PRESENCE" --db-path
```

Inspect the database entry and effective activity for a package:

```bash
"$PRESENCE" --db-lookup com.example.game
```

The lookup output identifies the source entry and, when the configuration can be loaded, shows the effective activity after configuration overrides.

## Add or update an entry

```bash
"$PRESENCE" --db-set com.example.game \
  --db-name "Example Game" \
  --db-icon "https://example.com/game-icon.png"
```

Supported fields:

| Option | Description |
|---|---|
| `--db-name NAME` | Display name. |
| `--db-icon URL` | Public HTTP(S) image URL or Discord asset key. |
| `--db-large-text TEXT` | Large-image tooltip. |
| `--db-client-id ID` | Numeric Discord Application ID to use for this package. |

At least one field is required with `--db-set`. Only the fields passed are updated; other existing user-entry fields are retained.

A running daemon checks the user database for changes and can apply updated metadata without a restart.

## Fetch metadata from Google Play

```bash
"$PRESENCE" --db-fetch com.example.game
```

This attempts to find the package's public Google Play listing and save its name and icon URL to the user database. It does not install the Android app.

A package without a public listing may not be found. In that case, add the entry manually with `--db-set`.

Automatic background lookup for unknown focused packages can be enabled or disabled with `database.auto_lookup` in `config.yaml`. See [Configuration](configuration.md#database-lookup).

## Remove a user entry

```bash
"$PRESENCE" --db-remove com.example.game
```

This removes only the user-managed entry. If the package also exists in the bundled seed database, the bundled entry becomes active again.

Bundled entries cannot be removed through `--db-remove`. Use an `apps.custom` override when you need to override a bundled package's metadata.

## JSON format

The user database is a JSON object with a version and an `apps` mapping:

```json
{
  "version": 1,
  "apps": {
    "com.example.game": {
      "name": "Example Game",
      "icon": "https://example.com/game-icon.png",
      "large_text": "Example Game",
      "application_name": "Example Game",
      "client_id": "123456789012345678"
    }
  }
}
```

Supported entry fields are `name`, `icon`, `large_text`, `application_name`, `client_id`, `source` and `fetched_at`. The `icon_url` field is also accepted as an alias for `icon`.

Package IDs must contain letters, numbers, underscores and dots. A database entry must define at least one of `name`, `icon`, `application_name` or `client_id`.

The database is plain JSON. If it is edited manually, keep the JSON syntax valid.

## Per-game Discord application names

The official Discord desktop client uses the name of the Discord Developer Application associated with the RPC Client ID. It does not honor the custom RPC `name` field.

To show a different application name for a particular game in the official client:

1. Create another application in the Discord Developer Portal and give it the desired name.
2. Configure its Rich Presence assets if you use Discord asset keys.
3. Add its numeric Application ID to that package using `--db-client-id`.

Example:

```bash
"$PRESENCE" --db-set com.example.game \
  --db-client-id 123456789012345678
```

The runtime switches to that Client ID while the package is focused and returns to the global `discord.client_id` when idle or when another app without its own Client ID is focused.

Clients such as Vesktop, Equibop and Vencord may honor the RPC `name` field. For those clients, use `application_name` in the database, global configuration or per-app configuration.

## Contributing bundled entries

The bundled seed is a curated starter list, not an exhaustive app catalog. New entries can be contributed in:

```text
src/android_presence/data/apps.json
```

Keep package IDs accurate and use publicly accessible image URLs.
