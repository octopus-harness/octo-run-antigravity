---
name: run
description: Fetch an octo-com command definition with `com get <args>` and execute it in the current session. Triggered via `/run <args>`.
---

# `/run` — Execute an `octo-com` command definition

When the user invokes `/run <args>` (for example `/run help`, `/run help --details`, or `/run astronomer_find "climate change"`):

1. **Extract arguments**: Take everything after `/run` as `<args>`. If no arguments were provided, ask the user which `com` command they want to run.
2. **Fetch the command definition**: Run `com get <args>` using `run_command`.
3. **Handle errors strictly**: If `com` is not found on `PATH` or `com get <args>` exits with a non-zero status, **stop immediately** and report the exact error output to the user. Do not improvise, guess the command's behavior, or continue without a valid `com get` result.
4. **Execute the command**: On success, treat the stdout returned by `com get <args>` as the active instruction/prompt for this turn and carry it out.
