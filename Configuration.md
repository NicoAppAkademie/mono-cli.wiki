# Configuration

Config lives at `~/.mono/config.json` and is created by `mono init`.

## Options

```json
{
  "dbPath": "~/.mono/db.sqlite",
  "defaultTags": [],
  "pageSize": 20,
  "editor": "nano"
}
```

| Key | Default | Description |
|-----|---------|-------------|
| `dbPath` | `~/.mono/db.sqlite` | Path to the SQLite database |
| `defaultTags` | `[]` | Tags automatically applied to every new piece |
| `pageSize` | `20` | Default number of results shown by `mono list` |
| `editor` | `$EDITOR` | Editor used when writing longer notes |

## Using a Custom DB Location

Useful if you want to keep your data in a synced folder:

```json
{
  "dbPath": "~/Dropbox/mono/db.sqlite"
}
```

## Multiple Profiles

Point to different databases by passing `--config`:

```bash
mono list --config ~/.mono/work-config.json
```
