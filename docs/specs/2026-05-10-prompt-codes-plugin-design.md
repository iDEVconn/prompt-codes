# prompt-codes plugin — design

**Date:** 2026-05-10
**Author:** Vladimir Tkach (iDEVconn)
**Status:** approved (pre-implementation)
**Repo:** https://github.com/iDEVconn/prompt-codes (will be public)

## 1. Goal

Ship three reusable Claude Code slash commands as a single installable plugin so the whole team can adopt the same reasoning modes with one install command.

The three codes:

| Code         | Trigger             | Purpose                                                          |
|--------------|---------------------|------------------------------------------------------------------|
| `/l99`       | `/l99 <task>`       | Senior-architect deep analysis for hard architectural decisions. |
| `/ooda`      | `/ooda <task>`      | OODA loop for time-pressured calls (incidents, hotfixes).        |
| `/artifacts` | `/artifacts <task>` | Multi-output mode — separated, labeled deliverables.             |

## 2. Constraints

- Distribution must work for the whole team with one install command.
- Codes are invoked explicitly at the start of a message (matches the original prompt-code pattern).
- Updates must propagate to every developer without re-install.
- Documentation in English (team language).
- Local-first scaffold; the user pushes to GitHub manually.

## 3. Architecture

Single Claude Code plugin at the root of a dedicated repository. The repository doubles as a single-plugin marketplace via `.claude-plugin/marketplace.json`.

### Repository layout

```
prompt-codes/
├── .claude-plugin/
│   ├── marketplace.json       declares marketplace + plugin entry
│   └── plugin.json            plugin manifest (name, version, description)
├── commands/
│   ├── l99.md                 slash command body for /l99
│   ├── ooda.md                slash command body for /ooda
│   └── artifacts.md           slash command body for /artifacts
├── docs/
│   └── specs/
│       └── 2026-05-10-prompt-codes-plugin-design.md  (this file)
├── .gitignore                 OS / editor / Claude local state
├── README.md                  install + usage + behavior reference
└── LICENSE                    MIT
```

### Why single-plugin, not multiple

Each code is a thin protocol document — there is no shared logic to extract. Splitting into three plugins would triple maintenance for zero benefit. Bundling them lets the team install once and discover all three from one README.

### Why dedicated repo, not a marketplace of plugins

The repo is purpose-built for these three codes. A marketplace wrapper would only pay off if more unrelated plugins joined later. If that happens, the repo can be restructured at that point — YAGNI for now.

## 4. Component design

### 4.1 `commands/l99.md`

**Triggered by:** `/l99 <decision question>`

**Behavior:** force a four-phase protocol before any code is written.

1. **Frame** — restate the decision; list constraints (technical, business, time, team); surface unknowns and assumptions.
2. **Options** — produce 2–3 distinct options. For each: name, sketch, trade-offs (performance, complexity, maintainability, blast radius, reversibility), when-it-wins.
3. **Recommendation** — pick one; justify in 3–5 sentences referencing §1 constraints; surface the strongest counter-argument and why the pick still stands.
4. **Wait** — ask the user to approve the direction; do not implement until approval is explicit.

### 4.2 `commands/ooda.md`

**Triggered by:** `/ooda <situation>`

**Behavior:** strict four-phase OODA loop, biased to action.

- **Observe** — current state, what changed, triggering signal.
- **Orient** — what it means, which prior assumptions still hold or broke, likely root-cause class.
- **Decide** — smallest reversible action that improves the situation, stated as one imperative sentence.
- **Act** — execute now (run the command, write the patch). No further analysis until result is in.

Constraints: each section ≤ 2 sentences, total response ≤ 200 words, loop again if the situation is not resolved.

### 4.3 `commands/artifacts.md`

**Triggered by:** `/artifacts <multi-output task>`

**Behavior:** structured output with one labeled block per deliverable.

- **Index** at the top: bullet list of every artifact in order, format `- <name> — <one-line purpose> — suggested path: <path>`.
- **Artifact blocks** below the index, in the same order. Each block has:
  - `## Artifact: <name>` heading
  - `**Path:**` line with suggested path
  - `**Purpose:**` line with one-line description
  - one fenced code block containing the full content of the artifact

Rules:
- No prose between artifacts. Explanations live inside the artifact (as comments) or in a final `## Notes` section.
- Each artifact must be independently copy-paste-able. No cross-references like "see above" inside code.
- Cross-artifact dependencies belong in `## Notes` at the end.
- Never mix two deliverables in one fenced block.

### 4.4 `.claude-plugin/plugin.json`

```json
{
  "name": "prompt-codes",
  "version": "0.1.0",
  "description": "Slash commands that switch Claude into specific reasoning modes: L99 (architecture), OODA (incidents), ARTIFACTS (multi-output).",
  "author": { "name": "iDEVconn" },
  "homepage": "https://github.com/iDEVconn/prompt-codes",
  "license": "MIT"
}
```

### 4.5 `.claude-plugin/marketplace.json`

```json
{
  "name": "prompt-codes",
  "owner": { "name": "iDEVconn" },
  "plugins": [
    {
      "name": "prompt-codes",
      "source": ".",
      "description": "L99 / OODA / ARTIFACTS slash commands"
    }
  ]
}
```

### 4.6 `README.md`

Sections:
1. One-paragraph summary
2. Behavior table (the table from §1 of this spec)
3. Install (`/plugin marketplace add` + `/plugin install`)
4. Usage examples for each code
5. Updating (`/plugin marketplace update`)
6. Uninstall
7. Customizing (edit `commands/*.md`, push, team runs marketplace update)
8. License (MIT)

## 5. Data flow

There is no runtime data flow — Claude Code reads `commands/*.md` at plugin load time, registers slash commands, substitutes `$ARGUMENTS` at invocation time. The plugin is pure prompt distribution.

## 6. Error handling

No runtime errors are possible from the plugin itself. Failure modes belong to the install pipeline:

| Failure                                  | Cause                            | Mitigation                              |
|------------------------------------------|----------------------------------|-----------------------------------------|
| `/plugin install` fails                  | repo private + dev lacks auth    | Repo will be public; rollout step verifies. |
| Slash commands don't appear              | wrong manifest field names       | Validate against Claude Code plugin docs in implementation step. |
| `$ARGUMENTS` shows up literally          | Claude Code version too old      | README states minimum supported version (to be verified during testing). |

## 7. Testing strategy

Local dry-run before push:

1. Install from local path: `/plugin marketplace add /home/vladimir-tkach/Projects/prompt-codes`.
2. `/plugin install prompt-codes@prompt-codes`.
3. Run each command with a synthetic input and verify the output follows the protocol in §4.
4. If any output drifts from spec, edit the command body and re-test.

Acceptance criteria per command:

- `/l99` — output contains all four phases (Frame, Options, Recommendation, Wait) and stops before producing code.
- `/ooda` — exactly four sections, ≤ 200 words total.
- `/artifacts` — index list at top, one labeled block per deliverable, no prose between blocks.

## 8. Rollout

1. Vladimir pushes the scaffolded repo to GitHub.
2. Vladimir flips repo visibility to public.
3. Team install one-liner shared in chat / Confluence:
   ```
   /plugin marketplace add https://github.com/iDEVconn/prompt-codes.git
   /plugin install prompt-codes@prompt-codes
   ```
4. Updates: each dev runs `/plugin marketplace update prompt-codes` when notified.
5. Versioning: `plugin.json#version` bumped on every command-body change (semver). Git tags `v<version>` for pinning.

## 9. Out of scope

- Auto-trigger via skill descriptions (rejected during brainstorming — explicit slash invocation preferred).
- Multi-plugin marketplace housing other team tools (deferred until a second plugin exists).
- Hooks, MCP servers, or agent definitions (codes are pure prompts).
- Localization (team works in English).

## 10. Open questions

- Minimum Claude Code version that supports `$ARGUMENTS` substitution and `.claude-plugin/marketplace.json` discovery — to be confirmed during implementation testing and recorded in README.
