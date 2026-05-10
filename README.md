# prompt-codes

Three slash commands that switch Claude into specific reasoning modes. Distributed as a single Claude Code plugin.

| Code                      | Use when                       | Behavior                                                                                       |
|---------------------------|--------------------------------|------------------------------------------------------------------------------------------------|
| `/prompt-codes:l99`       | hard architectural decision    | Frame → 2–3 options → recommendation; waits for approval before any code.                      |
| `/prompt-codes:ooda`      | time-pressured call / incident | Observe → Orient → Decide → Act. Each section ≤ 2 sentences, total ≤ 200 words.                |
| `/prompt-codes:artifacts` | multi-output task              | Index list at top, then one labeled block per deliverable. No prose between artifact blocks.   |

## Install

```text
/plugin marketplace add https://github.com/iDEVconn/prompt-codes.git
/plugin install prompt-codes@prompt-codes
```

## Usage

```text
/prompt-codes:l99 should we move auth into a separate service?
/prompt-codes:ooda prod 500 errors started 5 minutes ago
/prompt-codes:artifacts scaffold checkout webhook + tests + docs
```

Each command takes a free-form argument that becomes the task. The command body switches Claude into the matching protocol for that single response.

## Updating

```text
/plugin marketplace update prompt-codes
```

Run after the maintainer publishes new behavior.

## Uninstall

```text
/plugin uninstall prompt-codes
```

## Customizing

Each code is one markdown file under `commands/`. Edit the body to adjust the protocol, push, and ask the team to run `/plugin marketplace update prompt-codes` to pick up the change. Bump `version` in `.claude-plugin/plugin.json` (semver) and tag the release in git so anyone who wants to pin a version can.

Edits made directly inside `~/.claude/plugins/` on a developer machine will be overwritten on the next marketplace update.

## Requirements

- Claude Code with plugin support and `$ARGUMENTS` substitution. The plugin is pure prompts; no other dependencies.

## License

MIT — see `LICENSE`.
