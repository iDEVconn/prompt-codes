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
