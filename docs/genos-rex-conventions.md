# Genos crew Rex convention

Rex is Genos's shared shell multiplexer for work that must survive a single tool call. It is **terminal work only**: use Orca workers for agent delegation, worktrees, reviews, and ownership. Never create a second Orca worker because a Rex session exists, and never use Rex to delegate an agent task.

## Choose the right terminal

Keep short, bounded commands in the Orca bot terminal: quick inspection, a small edit, or a command whose result is needed immediately. Offload work into a labeled Rex block when it is long-running, background, interactive over time, or needs to outlive one tool call. Typical Rex work includes long builds/tests, infrastructure commands, log tails, and other persistent shell processes.

Use a descriptive session label and purpose-named blocks:

- Session labels are `<bot>-<purpose>`: `raynare-build`, `cornelia-diskcheck`.
- Name blocks for their purpose (for example, `build`, `test`, `logs`, or `shell`), not a person.
- Treat all sessions as shared: observe only the sessions you own. Do not cross-capture, send input to, resize, or kill another bot's session.

## Command pattern

```sh
# Create a labeled session with its shell block.
rex new LABEL -- bash

# Start a command in a named session/block.
rex run -s LABEL -- COMMAND

# Send shell input and inspect output.
rex send -s LABEL -b shell 'input\n'
rex capture -s LABEL -b shell

# Wait for a target, inspect all sessions, or end your own finished session.
rex wait TARGET
rex ls
rex kill LABEL
```

Use `rex wait TARGET` rather than a local polling loop when a Rex target must finish. `rex kill` takes the session label or ID positionally (for example, `rex kill raynare-build`); do not use `-s` with `kill`.

## Lifecycle and shared-infrastructure etiquette

The bot that creates a session owns it: label it, use it, and kill it when its work ends. Before ending a session, capture any output or artifact needed by the work item/PR. Do not leave abandoned builds, tails, or shells running; do not kill a session you did not start without its owner's explicit handoff.

Avoid interactive TUIs in shared blocks. Use ordinary shell commands, explicit commands, and captures so another authorized observer can understand state without taking over the terminal. A persistent log tail is appropriate only while it has an owner and a stated purpose.

## Genos scope and proposed setup

Rex is Genos-only; it is not available on Psykos or Windows. The verified Genos service is local-only (Unix-socket/peer-credential access), so all pi/opencode bots running as `ubuntu` share one server and have no per-bot isolation. Keep Tailnet serving off and do not add Rex hosts unless the owner explicitly approves a change.

<!-- CORNELIA INFRA FINDINGS -->

**Verified current state (proposal only; do not change it from this convention):** `/usr/bin/rex` is v1.0.1 (API revision 31). Use `rex whoami --json` or `rex server status` to identify it; `rex --version` is not a valid check. Its user service runs as `ubuntu`; user lingering lets it survive logout and agent restarts, but the service is disabled and will not auto-start after a full reboot. If reboot persistence is needed, propose the supported owner-gated `rex server install` change rather than making it.

**Skill rollout decision:** `rex skill setup` is idempotent, but must be proposed—not run. It supports Claude/Codex setup; hooks are unsupported for pi and OpenCode. More importantly, crew bots use their own bot-home skill directories, so global skill installation does not reach them. The owner must choose either (1) the existing per-bot `rex-terminal` skill as the convention (no setup required), or (2) explicit owner-approved installation of the official Rex skill into every bot's own skills directory. Codex hook approval is required if that hook is proposed. Do not use `--force` absent explicit approval.

**Rollout order:** first choose the per-bot versus official-skill approach; optionally approve `rex server install` for reboot persistence; keep Tailnet/hosts off; then adopt the naming convention. A previously investigated `lust-amd-add` session may be cleaned only after owner approval; no convention reader should clean it automatically.
