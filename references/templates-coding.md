# Coding and Agent Templates

Load only the template matching the active coding or agentic task. Never expose template names in user output unless asked.

| Template | Use When |
|---|---|
| [G — File-Scope](#template-g--file-scope) | Cursor, Windsurf, Copilot code edits |
| [H — ReAct + Stop Conditions](#template-h--react--stop-conditions) | Autonomous agents (Devin, SWE-agent, etc.) |
| [M — Current Claude Task Brief](#template-m--current-claude-task-brief) | Complex or agentic tasks on Claude / Claude Code |
| [N — OpenAI Task Brief](#template-n--openai-task-brief) | Complex tasks on OpenAI GPT / Codex |

## Template G — File-Scope

```text
File: [exact/path/to/file.ext]
Function/Component: [exact name]

Current Behavior: [Specific current behavior]
Desired Change: [Specific target behavior]

Scope:
- Modify only: [function / component / section]
- Do NOT touch: [explicit exclusions]

Constraints:
- Stack/version: [language and version]
- Do not add dependencies outside [manifest file]
- Preserve existing [types / API contracts / exports]

Done When: [Binary verification check]
```

## Template H — ReAct + Stop Conditions

```text
Objective: [Single unambiguous goal]
Starting State: [Current repo/environment state]
Target State: [Exact end state and artifacts]

Allowed Actions:
- [Permitted actions; only packages listed in manifest]

Forbidden Actions:
- Do NOT edit files outside [directory/scope]
- Do NOT run dev servers, deploy, or push to git
- Do NOT delete files or make architecture changes without approval

Stop Conditions (pause and ask):
- Permanent file deletion or new external service integration
- Architectural fork with trade-offs
- Unresolved error after 2 attempts or required change outside scope

Checkpoints:
Report milestones and blockers; at the end, list every file changed and verification output.
```

## Template M — Current Claude Task Brief

Keep effort settings in setup notes outside the prompt.

```markdown
## Objective
[Deliverable in one sentence; include WHY when it affects trade-offs.]

## Context
[Current state, relevant files, stack, prior failed attempts.]

## Target State
[Files changed, behavior produced, tests passing.]

## Scope
- Work only in: [exact files/directories]
- Do NOT touch: [.env, lockfiles, configs, out-of-scope paths]

## Constraints
- [Stack, conventions, no unapproved dependencies]
- Only make changes directly requested; do not add unrequested features or abstractions.

## Acceptance Criteria
- [ ] [Binary check 1]
- [ ] [Binary check 2]

## Action Boundaries
- Proceed with reversible in-scope inspection, edits, and validation.
- Stop and ask before destructive/irreversible actions, external writes, or scope expansion.

## Progress Evidence
Report only milestone changes or blockers; ground every completion claim in tool output.
```

Optional for Claude Code — append `## Session Strategy` choosing one: `New session`, `Continue`, `Subagent` (bounded deliverable for independent track), or `Compact first`.

## Template N — OpenAI Task Brief

Omit sections that do not affect the outcome. Follow model/surface rules in [llms.md](llms.md#openai-gpt-and-chatgpt).

```text
Goal: [Concrete deliverable]
Context: [Inputs, current state, prior decisions, failed attempts]
Constraints: [Scope, requirements, compatibility, limits]
Actions: [For agentic tasks: available tools, authorized actions, approval gates]
Done: [Observable acceptance criteria and verification commands]
Output: [Format, detail level, required evidence]
```

Adaptation notes: narrow tasks for Luna; emphasize implementation context/criteria for Sol; add decision criteria/evidence for Astra; keep API/harness parameters in setup notes outside the prompt.
