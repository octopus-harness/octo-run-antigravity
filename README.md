# octo-run-antigravity

> Bring [octo-com](https://github.com/octopus-ai/octo-com) workflows into **Google Antigravity** with a single `/run` command.

A lightweight Antigravity plugin that adds a `/run` slash-command skill—the Antigravity counterpart to [octo-run-opencode](https://github.com/octopus-harness/octo-run-opencode).

## Key Features

- **Zero-config `/run` skill** — Fetch and execute `octo-com` command definitions directly in your current Antigravity session.
- **Strict error handling** — Fails fast and surfaces exact `com get` errors without hallucinating or improvising.
- **Native Antigravity plugin** — Packaged cleanly with `plugin.json` and `SKILL.md`, ready to toggle in Antigravity Customizations.
- **Cross-harness parity** — Mirrors the `/run` workflow of `octo-run-opencode` for seamless switching between OpenCode and Antigravity.

## What it does

`/run` fetches a command definition from [octo-com](https://github.com/octopus-ai/octo-com) and executes it in the current Antigravity session.

```text
/run help
/run help --details
/run astronomer_find 'alpha centauri'
```

## How it works

1. You type `/run <args>` in Antigravity.
2. The `run` skill instructs the agent to execute `com get <args>` under the hood.
3. The output (the command definition text) becomes the active instruction for the current turn.
4. The agent processes and executes the command.

### Error handling

If `com get` fails (for example, an unknown command or `com` not on `PATH`), the agent stops immediately and reports the exact error output without attempting to improvise.

## Installation

Clone the repository and symlink it into Antigravity's local plugins directory:

```sh
git clone https://github.com/octopus-harness/octo-run-antigravity.git
mkdir -p ~/.gemini/config/plugins
ln -s "$(pwd)/octo-run-antigravity" ~/.gemini/config/plugins/octo-run
```

No additional setup required — `com` is expected to be on your `PATH`, and Antigravity will automatically discover the `octo-run` plugin.

## Source structure

```text
├── plugin.json           # Plugin manifest (name, displayName, starter prompts)
├── README.md             # Documentation
└── skills/
    └── run/
        └── SKILL.md      # /run skill definition
```

The key pieces:

- **`plugin.json`** — Registers `octo-run` ("Octo Run") in Antigravity's plugin loader with starter prompts.
- **`skills/run/SKILL.md`** — Defines the `/run` skill, `com get <args>` execution, and strict error handling.

## Requirements

- Google Antigravity
- `com` installed and on your `PATH`

## Ecosystem

- [octo-com](https://github.com/octopus-ai/octo-com) — Command registry and CLI (`com`)
- [octo-run-opencode](https://github.com/octopus-harness/octo-run-opencode) — OpenCode plugin for `/run`
