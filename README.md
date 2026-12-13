# octo-tun-antigravity 🐙

<p align="center">
    <strong>Run your octo-com runbooks straight from Google Antigravity — one slash command, zero copy-paste.</strong><br>
    <em>Your reusable prompts and agent runbooks live in Git via <a href="https://github.com/octopus-harness/octo-com">octo-com</a>. This plugin makes them one keystroke away inside OpenCode.</em>
</p>

[![Platform](https://img.shields.io/badge/Platform-Google%20Antigravity-4285F4?logo=google&logoColor=white)](https://github.com/octopus-harness/octo-run-antigravity)
<a href="https://github.com/octopus-harness/octopus"><img src="https://img.shields.io/badge/Part_Of-Octopus_Harness-d946ef?style=flat-square" alt="Octopus Harness"></a>
[![Companion](https://img.shields.io/badge/OpenCode-octo--run--opencode-6366F1)](https://github.com/octopus-harness/octo-run-opencode)

> 
---

## Why Octo Run?

- **Instant workflow portability** — Reuse your `octo-com` command definitions across harnesses without rewriting prompts.
- **Zero-config `/run` skill** — Fetch and execute `com` commands directly inside your active Antigravity session.
- **Fail-fast reliability** — Surfaces exact `com get` errors (such as missing commands or `PATH` issues) without hallucinating or improvising.
- **Native plugin packaging** — Built with `plugin.json` and `SKILL.md` for seamless discovery in Antigravity Customizations.

---

## Quick Start

### 1. Install

Clone the repository and symlink it into Antigravity's local plugins directory:

```sh
git clone https://github.com/octopus-harness/octo-run-antigravity.git
mkdir -p ~/.gemini/config/plugins
ln -s "$(pwd)/octo-run-antigravity" ~/.gemini/config/plugins/octo-run
```

> **Note:** `com` must be installed and available on your `PATH`. Antigravity automatically discovers the `octo-run` plugin—no extra configuration needed.

### 2. Run a Command

Use `/run <args>` anywhere in an Antigravity session:

```text
/run help
/run help --details
/run astronomer_find 'alpha centauri'
```

---

## How It Works

```text
/run <args>  ──▶  com get <args>  ──▶  Command definition injected  ──▶  Agent executes
```

1. You invoke `/run <args>` in Antigravity.
2. The `run` skill runs `com get <args>` under the hood.
3. The returned command definition becomes the active instruction for the current turn.
4. The agent executes the command—or stops immediately and reports the exact error if `com get` fails.

---

## Project Structure

```text
├── plugin.json           # Plugin manifest (name, displayName, starter prompts)
├── README.md             # Documentation
└── skills/
    └── run/
        └── SKILL.md      # /run skill definition & error-handling rules
```

## Requirements

- **Google Antigravity**
- **`com`** ([octo-com](https://github.com/octopus-ai/octo-com)) installed and on your `PATH`

## Ecosystem

- [octo-com](https://github.com/octopus-ai/octo-com) — Command registry and CLI (`com`)
- [octo-run-opencode](https://github.com/octopus-harness/octo-run-opencode) — OpenCode plugin for `/run`
