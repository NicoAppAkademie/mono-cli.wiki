# Getting Started

## Prerequisites

- Node.js 18 or later

## Installation

```bash
npm install -g mono-cli
```

## First Run

Initialize your local content store:

```bash
mono init
```

This creates a `~/.mono/` directory with a local SQLite database and a default config file.

## Saving Your First Piece

```bash
mono add https://www.theverge.com/some-article
```

Add tags and a note at the same time:

```bash
mono add https://news.ycombinator.com/item?id=12345 \
  --tag tech,ai \
  --note "Interesting take on LLM scaling"
```

## Browsing Your Feed

List all saved pieces, newest first:

```bash
mono list
```

Filter by tag:

```bash
mono list --tag ai
```

Open a saved piece in your browser:

```bash
mono open 7
```

## Next Steps

- [CLI Reference](CLI-Reference) — every command and flag
- [Configuration](Configuration) — change storage location, default tags, and more
