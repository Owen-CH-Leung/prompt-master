# Credit-Killing Patterns Reference

Load when fixing an underperforming prompt or diagnosing re-prompts. Fix silently; flag only if a fix alters user intent.

## Task Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 1 | Vague task verb | "help me with my code" | "Refactor `getUserData()` to async/await and handle null returns" |
| 2 | Unrelated tasks combined | "fix login and write a sales email" | Split unrelated outcomes; combine only shared-contract work |
| 3 | No success criteria | "make it better" | "Done when existing unit tests pass and null input does not throw" |
| 4 | Over-permissive agent | "do whatever it takes" | Explicit allowed and forbidden action lists |
| 5 | Emotional symptom | "it's broken, fix everything" | "Uncaught TypeError at line 43 when `user` is null" |
| 6 | Whole-app one-shot | "build my entire app" | Sequence into scaffold → core feature → polish prompts |
| 7 | Implicit reference | "add the other thing we discussed" | Restate the full task explicitly |

## Context Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 8 | Assumed or conflicting session history | "continue where we left off" / stack drift | Prepend Memory Block with locked stack, architecture, and prior decisions |
| 9 | Missing domain context | "write a cover letter" | State role, domain, years of experience, and concrete proof |
| 10 | Hallucination invite / unbounded facts | "what do experts say about X?" | Require verifiable citations and `[uncertain]` flags |
| 11 | Undefined audience | "write something for users" | Specify reader role, technical level, and decision goal |
| 12 | Omitted failed attempts | (blank) | State what was tried, why it failed, and forbid repeating it |

## Format Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 13 | Missing output format | "explain this concept" | "1-sentence summary + 3 bullets under 20 words each" |
| 14 | Implicit length | "write a summary" | "Exactly 3 sentences" |
| 15 | Missing domain perspective | Specialized task, generic framing | Add a specific expert role only when it changes output |
| 16 | Vague aesthetics | "make it look professional" | Concrete specs (palette, font size, line height, layout rules) |
| 17 | Missing image negatives | "a portrait of a woman" | Add negative prompt (`no watermark, blur, distortion, text`) |
| 18 | Prose for Midjourney | Full descriptive paragraph | Comma-separated descriptors + trailing `--ar`/`--v` flags |

## Scope Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 19 | No scope boundary | "fix my app" | "Fix only login validation in `src/auth.js`; touch nothing else" |
| 20 | Missing stack constraints | "build a React component" | "React 18, strict TypeScript, Tailwind only, no new deps" |
| 21 | No agent stop condition | "build the whole feature" | Explicit stop gates, milestones, and verification output |
| 22 | No file path for IDE AI | "update the login function" | "Update `handleLogin()` in `src/pages/Login.tsx` only" |
| 23 | Wrong template for tool | Prose LLM prompt in Cursor | Use [Template G](templates-coding.md#template-g--file-scope) |
| 24 | Full codebase pasted | Entire repo per prompt | Scope to only the relevant file and function |

## Reasoning Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 25 | No audit contract | "which approach is better?" | Request conclusion, assumptions, criteria, evidence, and checks |
| 26 | Requesting hidden CoT | "show your chain of thought" | Remove; ask for concise rationale, evidence, and verification |

## Agentic Patterns

| # | Pattern | Bad | Fix |
|---|---|---|---|
| 27 | No starting state | "build me a REST API" | State existing runtime, dependencies, and starter files |
| 28 | No target state | "add authentication" | Name exact target files, endpoints, and middleware |
| 29 | Silent agent | No progress contract | Require milestones, blockers, and final verification evidence |
| 30 | Unlocked filesystem | No path limits | Restrict edits to target paths; list forbidden files/dirs |
| 31 | No human approval gate | Unbounded autonomy | Stop and ask before deleting files, adding deps, or DB changes |
| 32 | Vague agentic first turn | "fix the auth bug" | Use [Template M](templates-coding.md#template-m--current-claude-task-brief) or [Template N](templates-coding.md#template-n--openai-task-brief) |
| 33 | Long-session context rot | Stale assumptions accumulate | Start fresh for unrelated work or compact around current state |
