# MicroDev demo

[![Open in MicroDev](https://microdev.dev/open-in-microdev.svg)](https://microdev.dev/start?repository=microdev-dev/microdev-demo)

A small Rust checklist tool for the `- [ ]` lines in Markdown files (`TODO.md`), with no external dependencies, so it builds and tests in seconds. This is the sample repository behind the three-subagent run on [microdev.dev](https://microdev.dev).

## 1. Clone and run locally

```sh
git clone https://github.com/microdev-dev/microdev-demo.git
cd microdev-demo
cargo test
cargo run -- list
```

## 2. Set up MicroDev with one paste

Open Claude Code, Codex, or another shell-capable coding agent in this folder and paste:

```text
Set up MicroDev so my parallel work runs in its subagents: run `curl -fsSL https://microdev.dev/install.sh | sh`, then run `~/.local/bin/microdev init` and do what it says until it reports ready.
```

Your agent installs `~/.local/bin/microdev` (verified by SHA-256, no sudo) and registers MicroDev's tools. You approve GitHub sign-in (no card) and your Claude or ChatGPT model account.

Prefer the browser? Use the **Open in MicroDev** badge above to open `/start` with this repository preselected.

## 3. Run three subagents in parallel

Ask your agent:

```text
Add undo, --pending and remove in parallel with MicroDev
```

Your agent starts three cloud subagents from this folder, each in its own Firecracker microVM on its own `task/NAME` branch, waits for them to finish, and merges their branches back into yours (resolving conflicts in `src/main.rs` along the way):

```sh
microdev tasks spawn add-undo -- "Add undo NUMBER, which unchecks an item, with tests. Run cargo test to verify."
microdev tasks spawn pending-flag -- "Add --pending to list, which shows only undone items, with tests. Run cargo test to verify."
microdev tasks spawn remove-item -- "Add remove NUMBER, which deletes an item and keeps surrounding lines, with tests. Run cargo test to verify."
microdev tasks wait
microdev tasks merge add-undo
microdev tasks merge pending-flag
microdev tasks merge remove-item
```

Claude Code and Codex run those commands without `--agent` because MicroDev detects them from their environment. To run `microdev tasks spawn` directly from your own shell, add `--agent claude`, `--agent codex`, or `--agent pi`.

Check state, inspect a report, verify tests, or clean up from this folder:

```sh
microdev tasks status
microdev tasks read add-undo
cargo test
microdev tasks pause add-undo pending-flag remove-item
microdev tasks delete add-undo pending-flag remove-item
```

Each subagent starts from a copy of your folder as it is (uncommitted work included), with no Git credential inside the microVM. Nothing touches your local branch until `microdev tasks merge` runs.

## More tasks to try

- Add `undo NUMBER`, which unchecks an item, with tests.
- Add `--pending` to `list`, which shows only undone items, with tests.
- Add `remove NUMBER`, which deletes an item and keeps the lines around it, with tests.
- Make `list` print done items after undone items, keeping their original numbers and leaving `TODO.md` in its original order.

## Trial and pricing

New accounts get 5 agent-hours free over 14 days with no card (small 2-vCPU, 4 GiB subagents, up to 4 at once). After the trial, pay as you go is $0.15 per agent-hour, billed by the second while running. Idle subagents pause automatically after 15 minutes, and paused time is free. Run `microdev budget` to inspect or change your monthly cap (200 agent-hours, $30 by default).

Subagents run on your own Claude or ChatGPT model account and count against its limits; MicroDev bills only the machines. Full reference: [microdev.dev/docs](https://microdev.dev/docs).
