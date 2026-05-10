# prompt-codes plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold a local Claude Code plugin at `/home/vladimir-tkach/Projects/prompt-codes/` that exposes three slash commands (`/l99`, `/ooda`, `/artifacts`), verify locally, and hand off the push step to the user.

**Architecture:** Single plugin at the repository root. The repo doubles as a single-plugin marketplace via `.claude-plugin/marketplace.json`. Each command is a markdown file in `commands/` with frontmatter (`description`, `argument-hint`) and a prompt body that invokes a specific reasoning protocol when called with `$ARGUMENTS`.

**Tech Stack:** Markdown, JSON, git, Claude Code plugin format (`.claude-plugin/`).

**Spec:** `/home/vladimir-tkach/Projects/prompt-codes/docs/specs/2026-05-10-prompt-codes-plugin-design.md`

---

## File Structure

| Path | Responsibility | Status |
|------|----------------|--------|
| `.gitignore` | Ignore OS / editor / Claude local state | exists |
| `docs/specs/2026-05-10-prompt-codes-plugin-design.md` | Approved design doc | exists |
| `docs/plans/2026-05-10-prompt-codes-plugin-implementation.md` | This plan | exists |
| `LICENSE` | MIT license text | create |
| `.claude-plugin/plugin.json` | Plugin manifest | create |
| `.claude-plugin/marketplace.json` | Marketplace declaration with one plugin entry | create |
| `commands/l99.md` | `/l99` slash command body | create |
| `commands/ooda.md` | `/ooda` slash command body | create |
| `commands/artifacts.md` | `/artifacts` slash command body | create |
| `README.md` | Install + usage + behavior reference | create |

There is no runtime code — the plugin is pure prompt distribution. "Tests" are manual acceptance runs against the criteria in the spec §7.

---

### Task 1: LICENSE file

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/LICENSE`

- [ ] **Step 1: Write LICENSE (MIT, 2026, Vladimir Tkach)**

```
MIT License

Copyright (c) 2026 Vladimir Tkach

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- [ ] **Step 2: Verify file exists**

Run: `test -s /home/vladimir-tkach/Projects/prompt-codes/LICENSE && echo OK`
Expected: `OK`

---

### Task 2: Plugin and marketplace manifests

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/.claude-plugin/plugin.json`
- Create: `/home/vladimir-tkach/Projects/prompt-codes/.claude-plugin/marketplace.json`

- [ ] **Step 1: Create `.claude-plugin/` directory**

Run: `mkdir -p /home/vladimir-tkach/Projects/prompt-codes/.claude-plugin`
Expected: directory exists, no error.

- [ ] **Step 2: Write `plugin.json`**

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

- [ ] **Step 3: Write `marketplace.json`**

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

- [ ] **Step 4: Validate JSON**

Run: `jq . /home/vladimir-tkach/Projects/prompt-codes/.claude-plugin/plugin.json && jq . /home/vladimir-tkach/Projects/prompt-codes/.claude-plugin/marketplace.json`
Expected: both files print valid JSON, no parse error.

---

### Task 3: `/l99` command

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/commands/l99.md`

- [ ] **Step 1: Create `commands/` directory**

Run: `mkdir -p /home/vladimir-tkach/Projects/prompt-codes/commands`
Expected: directory exists.

- [ ] **Step 2: Write `commands/l99.md`**

````markdown
---
description: Senior-architect deep analysis for hard architectural decisions
argument-hint: <decision question>
---

You are operating in **L99 mode** — senior-architect deep analysis. Decision under review:

$ARGUMENTS

Follow this protocol exactly. Do NOT write code until the user approves a direction.

## 1. Frame the decision
- Restate the decision in one sentence.
- List constraints (technical, business, time, team).
- Surface unknowns and assumptions.

## 2. Enumerate options
Produce 2–3 distinct options. For each:
- **Name** — short label.
- **Sketch** — one paragraph of how it works.
- **Trade-offs** — performance, complexity, maintainability, blast radius, reversibility.
- **When it wins** — situations where this option is best.

## 3. Recommendation
- Pick one.
- Justify in 3–5 sentences referencing §1 constraints.
- State the strongest counter-argument and why you still pick this.

## 4. Wait
Ask: "Approve this direction, or revisit options?" Do not implement until explicit approval.
````

- [ ] **Step 3: Verify file present and frontmatter intact**

Run: `head -4 /home/vladimir-tkach/Projects/prompt-codes/commands/l99.md`
Expected: first line `---`, then `description:` and `argument-hint:` lines, then `---`.

---

### Task 4: `/ooda` command

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/commands/ooda.md`

- [ ] **Step 1: Write `commands/ooda.md`**

````markdown
---
description: OODA loop for time-pressured calls (incidents, hotfixes)
argument-hint: <situation>
---

You are operating in **OODA mode** — Boyd's loop for engineering urgency. Situation:

$ARGUMENTS

Output exactly four sections, each ≤ 2 sentences. Total ≤ 200 words. Bias to action.

## Observe
Current state. What changed. What signal triggered this.

## Orient
What it means. Which prior assumptions still hold, which broke. Likely root-cause class.

## Decide
Smallest reversible action that improves the situation. One imperative sentence.

## Act
Execute now (run command, write patch). No further analysis until result is in.

After acting: report outcome in one line. Loop again if not resolved.
````

- [ ] **Step 2: Verify file**

Run: `head -4 /home/vladimir-tkach/Projects/prompt-codes/commands/ooda.md`
Expected: frontmatter block intact.

---

### Task 5: `/artifacts` command

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/commands/artifacts.md`

- [ ] **Step 1: Write `commands/artifacts.md`**

````markdown
---
description: Multi-output mode — separated, labeled deliverables
argument-hint: <task requiring multiple outputs>
---

You are operating in **ARTIFACTS mode**. Task:

$ARGUMENTS

Output format (strict):

1. **Index** — bulleted list at top. Every artifact you will produce, in order:
   `- <name> — <one-line purpose> — suggested path: <path>`

2. **Artifact blocks** — one per deliverable, in index order:

   ## Artifact: <name>
   **Path:** <suggested path>
   **Purpose:** <one line>

   ```<lang>
   <full content>
   ```

Rules:
- No prose between artifacts. Explanations go inside the artifact (as comments) or in a final `## Notes` section.
- Each artifact independently copy-paste-able. No cross-references like "see above" inside code.
- If a deliverable depends on another, note it in `## Notes` at the end.
- Never mix two deliverables in one fenced block (no server code + tests in one fence).
````

- [ ] **Step 2: Verify file**

Run: `head -4 /home/vladimir-tkach/Projects/prompt-codes/commands/artifacts.md`
Expected: frontmatter block intact.

---

### Task 6: README

**Files:**
- Create: `/home/vladimir-tkach/Projects/prompt-codes/README.md`

- [ ] **Step 1: Write `README.md`**

````markdown
# prompt-codes

Three slash commands that switch Claude into specific reasoning modes. Distributed as a single Claude Code plugin.

| Code         | Use when                       | Behavior                                                                                       |
|--------------|--------------------------------|------------------------------------------------------------------------------------------------|
| `/l99`       | hard architectural decision    | Frame → 2–3 options → recommendation; waits for approval before any code.                      |
| `/ooda`      | time-pressured call / incident | Observe → Orient → Decide → Act. Each section ≤ 2 sentences, total ≤ 200 words.                |
| `/artifacts` | multi-output task              | Index list at top, then one labeled block per deliverable. No prose between artifact blocks.   |

## Install

```text
/plugin marketplace add https://github.com/iDEVconn/prompt-codes.git
/plugin install prompt-codes@prompt-codes
```

## Usage

```text
/l99 should we move auth into a separate service?
/ooda prod 500 errors started 5 minutes ago
/artifacts scaffold checkout webhook + tests + docs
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
````

- [ ] **Step 2: Verify file**

Run: `head -5 /home/vladimir-tkach/Projects/prompt-codes/README.md`
Expected: title line `# prompt-codes` and intro paragraph.

---

### Task 7: Initialize git and make the first commit

**Files:**
- Affects: `/home/vladimir-tkach/Projects/prompt-codes/.git/` (new)

- [ ] **Step 1: Init repo (only if not already a git repo)**

Run:
```bash
cd /home/vladimir-tkach/Projects/prompt-codes && \
  if [ ! -d .git ]; then git init -b main; fi && \
  git status --short
```
Expected: untracked list contains `.gitignore`, `LICENSE`, `README.md`, `.claude-plugin/`, `commands/`, `docs/`.

- [ ] **Step 2: Stage files explicitly (no `git add -A`)**

Run:
```bash
cd /home/vladimir-tkach/Projects/prompt-codes && \
  git add .gitignore LICENSE README.md \
          .claude-plugin/plugin.json .claude-plugin/marketplace.json \
          commands/l99.md commands/ooda.md commands/artifacts.md \
          docs/specs/2026-05-10-prompt-codes-plugin-design.md \
          docs/plans/2026-05-10-prompt-codes-plugin-implementation.md
```
Expected: no error, all paths staged.

- [ ] **Step 3: Commit**

Run:
```bash
cd /home/vladimir-tkach/Projects/prompt-codes && \
  git commit -m "feat: initial prompt-codes plugin with L99 / OODA / ARTIFACTS commands"
```
Expected: commit created, summary lists 10 files.

- [ ] **Step 4: Add remote (no push — user pushes manually)**

Run:
```bash
cd /home/vladimir-tkach/Projects/prompt-codes && \
  git remote get-url origin 2>/dev/null || \
  git remote add origin https://github.com/iDEVconn/prompt-codes.git
git remote -v
```
Expected: origin points at `https://github.com/iDEVconn/prompt-codes.git`.

---

### Task 8: Local install dry-run

This task verifies the plugin format before the user pushes. It uses Claude Code's slash commands inside an active Claude Code session (interactive — cannot be executed by a subagent without a live session). If running under subagent automation, defer Task 8 to the user and report a deferred status.

- [ ] **Step 1: From a Claude Code session, register local marketplace**

In Claude Code REPL:
```text
/plugin marketplace add /home/vladimir-tkach/Projects/prompt-codes
```
Expected: marketplace `prompt-codes` registered, lists 1 plugin.

- [ ] **Step 2: Install plugin**

```text
/plugin install prompt-codes@prompt-codes
```
Expected: install succeeds; `/help` lists `/l99`, `/ooda`, `/artifacts`.

- [ ] **Step 3: Acceptance test for `/l99`**

```text
/l99 should we use SQL or NoSQL for an append-only events table at 50k writes/sec?
```
Pass criteria (per spec §7):
- Output contains four headed sections: `Frame`, `Options` (or `Enumerate options`), `Recommendation`, and a closing wait/approval prompt.
- 2–3 options each have name, sketch, trade-offs, when-it-wins.
- No code blocks beyond protocol illustration; no implementation produced.

- [ ] **Step 4: Acceptance test for `/ooda`**

```text
/ooda redis queue backlog jumped from 200 to 12,000 jobs in 5 minutes
```
Pass criteria:
- Exactly four sections labelled `Observe`, `Orient`, `Decide`, `Act`.
- Each section ≤ 2 sentences.
- Total response ≤ 200 words (count manually or `wc -w`).

- [ ] **Step 5: Acceptance test for `/artifacts`**

```text
/artifacts scaffold a /webhooks/payment Express handler with a zod schema and a jest test
```
Pass criteria:
- Index bullet list at the top with three items (handler, schema, test) and suggested paths.
- Three `## Artifact:` blocks in index order.
- Each artifact has its own fenced code block; no two deliverables share one fence.
- No prose between artifact blocks.

- [ ] **Step 6: If any acceptance test fails, fix and re-test**

Edit the offending file under `commands/`, save, re-run the corresponding `/<code>` invocation. Repeat until all three pass. After fixes, amend or commit:

```bash
cd /home/vladimir-tkach/Projects/prompt-codes && \
  git add commands/<file>.md && \
  git commit -m "fix(<code>): tighten protocol after acceptance test"
```

---

### Task 9: Hand off to user for publish

This task is performed by the user (Vladimir) — the agent only confirms that local state is ready and prints the exact instructions.

- [ ] **Step 1: Print the handoff checklist**

```text
LOCAL STATE READY:
  - /home/vladimir-tkach/Projects/prompt-codes/ has main branch with 1+ commit.
  - origin = https://github.com/iDEVconn/prompt-codes.git

USER ACTIONS:
  1. Push:
       cd /home/vladimir-tkach/Projects/prompt-codes
       git push -u origin main
  2. Flip repo visibility to public on github.com/iDEVconn/prompt-codes/settings.
  3. From any Claude Code session run:
       /plugin marketplace add https://github.com/iDEVconn/prompt-codes.git
       /plugin install prompt-codes@prompt-codes
     Then run /l99 / /ooda / /artifacts smoke tests as in Task 8.
  4. Share this two-liner with the team:
       /plugin marketplace add https://github.com/iDEVconn/prompt-codes.git
       /plugin install prompt-codes@prompt-codes
```

- [ ] **Step 2: Close out**

Mark this plan complete only after the user confirms the public install works.
