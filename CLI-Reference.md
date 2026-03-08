# CLI Reference

## Global Flags

| Flag | Description |
|------|-------------|
| `--help`, `-h` | Show help |
| `--version` | Print installed version |

---

## `mono init`

Set up a new local content store.

```bash
mono init
```

Creates `~/.mono/db.sqlite` and `~/.mono/config.json`. Safe to run more than once — will not overwrite existing data.

---

## `mono add`

Save a content piece.

```bash
mono add <url> [options]
```

| Option | Description |
|--------|-------------|
| `--tag <tags>` | Comma-separated tags (e.g. `tech,reading`) |
| `--note <text>` | A short annotation |
| `--title <text>` | Override the auto-fetched title |

**Example:**

```bash
mono add https://example.com --tag design --note "revisit this"
```

---

## `mono list`

List saved pieces.

```bash
mono list [options]
```

| Option | Description |
|--------|-------------|
| `--tag <tag>` | Filter by tag |
| `--search <query>` | Full-text search across titles and notes |
| `--limit <n>` | Number of results to show (default: 20) |
| `--json` | Output as JSON |

---

## `mono view`

Show full details for a single piece.

```bash
mono view <id>
```

Prints the URL, title, tags, note, and timestamp.

---

## `mono open`

Open a saved piece in the default browser.

```bash
mono open <id>
```

---

## `mono annotate`

Add or update the note on an existing piece.

```bash
mono annotate <id> "<text>"
```

---

## `mono tag`

Add or remove tags on an existing piece.

```bash
mono tag <id> --add <tags>
mono tag <id> --remove <tags>
```

---

## `mono delete`

Remove a piece from the store.

```bash
mono delete <id>
```

---

## `mono tags`

List all tags in use, with counts.

```bash
mono tags
```
