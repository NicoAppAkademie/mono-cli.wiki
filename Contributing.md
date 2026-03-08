# Contributing

## Setup

```bash
git clone https://github.com/nico/mono-cli.git
cd mono-cli
npm install
```

## Running Locally

```bash
node bin/mono.js add https://example.com --tag test
```

Or link the package globally during development:

```bash
npm link
mono add https://example.com
```

## Running Tests

```bash
npm test
```

## Project Structure

```
mono-cli/
├── bin/
│   └── mono.js        # CLI entry point
├── src/
│   ├── commands/      # One file per command (add, list, view, …)
│   ├── db.js          # SQLite helpers
│   └── config.js      # Config loading
└── test/
```

## Adding a New Command

1. Create `src/commands/<name>.js` and export a `handler(args)` function.
2. Register it in `bin/mono.js`.
3. Add tests in `test/<name>.test.js`.
4. Document it in the [CLI Reference](CLI-Reference) wiki page.

## Submitting Changes

Open a pull request against `main`. Keep commits focused — one logical change per commit.
