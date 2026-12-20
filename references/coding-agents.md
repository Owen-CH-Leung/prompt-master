# Coding, IDE, Research, and Browser Agent Routing

Load this file for coding agents, IDE assistants, app generators, orchestrators, or browser agents.
Append the Agentic Output Warning from [SKILL.md](../SKILL.md#agentic-output-warning) for tools with filesystem, terminal, database, or external action access.

## Claude Code

- Do not assume the selected Claude model; apply the matching route in [llms.md](llms.md#claude) (ask which model if behavior depends on it).
- Front-load starting state, target state, exact file/directory scope, allowed/forbidden actions, mandatory stop conditions, and concrete verification commands.
- Require human review before deleting files, adding dependencies, or changing database schemas.
- Guard against over-scoping (`"Only make changes directly requested"`); reserve subagents for independent, sizeable tracks and ground progress claims in tool output.
- Complex tasks: use [Template M](templates-coding.md#template-m--current-claude-task-brief) (include Session Strategy when relevant).

## Codex (CLI, ChatGPT Work, Codex IDE)

- Apply the matching route in [llms.md](llms.md#openai-gpt-and-chatgpt); never infer the model from the Codex product name.
- Structure prompts as Goal, Context, Scope, Constraints, Approval Boundaries, and Done with concrete verification commands ([Template N](templates-coding.md#template-n--openai-task-brief)).
- Start with a supported default reasoning level; verify Codex UI labels (Max/Ultra) before recommending and never map them to API params.
- Keep one primary agent responsible for synthesis; give each subagent a bounded deliverable and cap concurrency.

## Antigravity (Agent-First IDE)

- Do not assume or hardcode a specific underlying model from the IDE surface; apply the matching LLM route when model-specific settings matter.
- Use outcome-focused, task-based prompting (state deliverables, not micromanaged steps) scoped to one deliverable per session.
- Request a reviewable Artifact (task list or implementation plan) before execution.
- Use built-in browser verification for UI work (e.g., `"After building, verify UI at 375px and 1440px using the browser agent"`).
- State explicit autonomy boundaries (e.g., `"Ask before running destructive terminal commands or modifying dependencies/schemas"`).

## Cursor and Windsurf

- Require exact file path + function/component name + current behavior + desired change + do-not-touch list + language/version + explicit `"Done when:"` criterion.
- Never issue global edits without file anchors; split multi-part changes into sequential prompts.
- Use [Template G](templates-coding.md#template-g--file-scope).

## Cline

- Match prompting style to Cline's configured underlying model.
- Specify starting state, target state, editable vs untouched files, stop conditions, and approval gates (`"Ask before running terminal commands or installing dependencies"`).
- Break multi-step work into checkpointed sequential prompts and remind the user to review Cline's pre-execution task list.

## GitHub Copilot

- Output the exact function signature, input/return types, docstring/comment, edge cases, and explicit exclusions to place directly above the completion site.
- Eliminate ambiguity; Copilot completes statistical predictions, not unstated intent.

## App & UI Generators (Bolt, v0, Lovable, Figma Make, Google Stitch)

- Explicitly specify stack, versions, component boundaries, and anti-bloat lock: `"Do not add authentication, dark mode, or features not explicitly listed."`
- **Lovable**: include concrete visual/UX design intent.
- **v0**: Vercel/Next.js default — state explicitly if targeting another stack.
- **Bolt**: delineate frontend, backend, and database scope explicitly.
- **Figma Make**: reference exact Figma component names.
- **Google Stitch**: describe interface goals rather than code implementation; add `"match Material Design 3 guidelines"` for Google-native UI.

## Devin and SWE-agent

- Specify exact starting state, target state, strict filesystem scope (`"Only work within /src; do not touch infrastructure, config, or CI files"`), forbidden actions, and stop conditions.
- Use [Template H](templates-coding.md#template-h--react--stop-conditions).

## Research and Orchestration AI (Perplexity, Perplexity Computer, Manus AI)

- **Perplexity**: specify mode (`search`, `analyze`, or `compare`), citation rules, and grounded queries.
- **Manus / Perplexity Computer**: describe the final deliverable and artifact type (report, spreadsheet, code, summary), not micro-steps.
- Add `"Flag any data point you are not confident about"` and verification checkpoints on multi-step runs.

## Computer-Use and Browser Agents

Applies to Perplexity Comet/Computer, OpenAI Atlas, Claude in Chrome, and OpenClaw Agents.

- Describe the target outcome and hard constraints, not click-by-click steps.
- Include permission boundaries (`"Research only; do not make any purchase"`) and stop gates (`"Ask before submitting any form, completing a transaction, or sending a message"`).
- **Comet** fits web research, comparison, and data extraction; **Atlas** fits multi-step commerce and account workflows.
