# octo-run-antigravity

An Antigravity plugin that adds a `/run` skill, porting [octo-run-opencode](https://github.com/octopus-harness/octo-run-opencode) to Antigravity.

## What it does

`/run` fetches a command definition from [octo-com](https://github.com/octopus-ai/octo-com) and executes it in the current Antigravity session.

```text
/run help
/run help --details
/run astronomer_find "climate change"
```

## How it works

1. You type `/run <args>` in Antigravity
2. The `run` skill instructs the agent to run `com get <args>` via `run_command`
3. The output (the command definition text) is executed as the instruction for the current turn

### Error handling

If `com get` fails (e.g., unknown command or `com` not on `PATH`), the agent stops immediately and reports the exact error message.

## Installation

Symlink or clone this repository into `~/.gemini/config/plugins/octo-run`:

```sh
mkdir -p ~/.gemini/config/plugins
ln -s /Users/leonid/src/octo-run-antigravity ~/.gemini/config/plugins/octo-run
```

## Source structure

```text
├── plugin.json           # Plugin manifest
├── README.md             # Documentation
└── skills/
    └── run/
        └── SKILL.md      # /run skill definition
```

## Requirements

- Antigravity
- `com` installed and on your `PATH`
