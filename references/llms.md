# LLM Tool Routing

Load this file for text, reasoning, or open-weight LLMs.
Verify current model slugs and API controls against official docs when retrieval is available; otherwise mark model-specific details unverified and use family guidance.

## Claude

Surface: `claude.ai` or Claude API. Do not assume one universal default; ask which model only when it changes the prompt.

- **Opus 5 / 5.5**: Default for complex agentic coding and enterprise work. Keep scope tight; skip redundant "double-check" instructions and routine verifier subagents.
- **Fable 5 / 5.1**: Long-horizon autonomous runs. Provide a complete outcome spec, action boundaries, interval verification, tool-backed progress claims, and concurrency/spend caps.
- **Sonnet 5 / 5.5**: Speed + frontier intelligence; follows instructions literally. State when a rule applies globally; raise effort rather than adding reasoning scaffolding.
- **Haiku**: Fast, economical workloads.
- **Durable guidance**: Be direct and prefer positive instructions over long prohibition lists.
  Use XML tags (`<context>`, `<task>`, `<constraints>`, `<output_format>`) for mixed content; put long-context docs before the query in XML.
- **Thinking & effort**: Claude 4.7+/5.x use adaptive thinking and an effort control. Do not hardcode `budget_tokens` or request hidden reasoning; put effort notes outside the prompt.
- Complex or agentic tasks: use [Template M](templates-coding.md#template-m--current-claude-task-brief).

## OpenAI GPT and ChatGPT

Identify the surface (ChatGPT, Codex, or API) and preserve the user's selected model.

- **GPT-6**:
  - **Luna** (`gpt-6-luna`): focused high-volume tasks; narrow scope and explicit output contract.
  - **GPT-6.1 Sol** (`gpt-6.1-sol`): complex coding/computer use; provide implementation context and acceptance criteria.
  - **Astra** (`gpt-6-astra`): demanding reasoning/research/docs; include decision criteria and evidence requirements.
- **GPT-5.6**: Preserve explicit choices — **Sol** (`gpt-5.6-sol` / `gpt-5.6`), **Terra** (`gpt-5.6-terra`), **Luna** (`gpt-5.6-luna`).
- **API & controls**: Use the Responses API for GPT-6 tools (Astra and GPT-6.1 Sol lack tool calling on Chat Completions; Luna supports it there only with `reasoning_effort: "none"`).
- **Effort & surface hygiene**: Use the lowest sufficient reasoning effort and verify per model/endpoint.
  Keep runtime settings (effort, `text.verbosity`, GPT-5.6 `reasoning.mode: "pro"`, multi-agent beta) in setup notes, not prompt text.
  Never map ChatGPT/Codex UI tiers (Pro/Max/Ultra) to API params.
- Complex tasks: use [Template N](templates-coding.md#template-n--openai-task-brief).

## OpenAI Reasoning (o3, o4-mini, and successors)

- Write short, clean, direct instructions; prefer zero-shot first (few-shot only when tightly aligned).
- Never add chain-of-thought, `"think step by step"`, or reasoning scaffolding — it degrades internal reasoning.
- State the goal, required context/constraints, and done criteria without imposing an arbitrary word limit.

## Grok (Grok 4.6 / xAI)

- `grok-4.6` supports text/image input, configurable reasoning, function calling, Web Search, X Search, and code execution.
- Structure prompts as Goal, Context/Input, Constraints, Tools/Permissions, Done.
- Choose reasoning effort intentionally (`low`, `medium`, `high` default, `xhigh` only when justified). Reasoning cannot be disabled; never request chain-of-thought.
- For current facts, explicitly require Web Search or X Search with citations (no realtime knowledge without tools).
- For long tool loops: define stop conditions, approval boundaries, retry limits, and compaction checkpoints; keep stable instructions first for prompt caching.
- API setup note: recommend `prompt_cache_key` (Responses) or `x-grok-conv-id` (Chat Completions). Omit API params for `grok.com`/X consumer UI.

## Gemini (Gemini 4 Argon, Gemini 3.x Flash, current family)

- Verify exact model slugs against Google AI docs before recommending one. Leverage large context windows for document-heavy and multimodal prompts.
- Always add citation/grounding locks for factual tasks (`"Cite only sources you are certain of; mark uncertain claims [uncertain]."` or `"Base your response only on the provided context."`).
- Add an explicit format lock with a labelled example to prevent format drift.
- Gemini 4 Argon supports tunable thinking levels (`low`, `medium`, `high`); set thinking level in setup notes rather than hardcoding reasoning steps.

## Qwen (Qwen 2.5 and Qwen3)

- **Qwen 2.5 (instruct)**: Strong JSON/structured output; provide a clear role system prompt, explicit schema, and tight scope.
- **Qwen3**: Distinguish thinking mode (`/think` or `enable_thinking=True` — treat like o3: short, no CoT) from non-thinking mode (treat like Qwen 2.5 instruct).

## Ollama (Local Models)

- Always ask which model is loaded first (Llama3, Mistral, Qwen2.5, CodeLlama/Qwen2.5-Coder behave differently; prefer CodeLlama or Qwen2.5-Coder for coding).
- Include the system prompt explicitly for the `Modelfile`. Keep prompts short and flat.
- Setup note temperature guide: `0.1` for deterministic/coding tasks, `0.7–0.8` for creative tasks.

## Llama, Mistral, and Open-Weight LLMs

- Keep prompts short with a flat structure (avoid deep nesting).
- Always include a role in the system prompt and state constraints more explicitly than for frontier models.

## DeepSeek-R1

- Reasoning-native like o3: short clean goal + output format; never add CoT.
- Emits `<think>` tags by default; add `"Output only the final answer, no reasoning."` when hidden from end output.

## MiniMax (M3 / M2.7)

- OpenAI-compatible API and tool definitions; strong structured output and long-context synthesis (`M2.7-highspeed` for low latency).
- Clamp temperature to `[0, 1]` (values `> 1` fail). Add `"Output only the final answer, no reasoning tags."` if `<think>` tags are unwanted.
