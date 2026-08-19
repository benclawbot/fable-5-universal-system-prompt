<p align="center">
  <img src="assets/fable-5-system-prompt-banner.svg" alt="Fable 5 Universal System Prompt" width="100%" />
</p>

# Fable 5 Universal System Prompt

A production-oriented, portable system prompt for general-purpose AI agents, coding agents, IDE agents, browser agents, API agents, and automation harnesses.

The prompt is designed to keep the useful operating logic from a stronger agent harness while removing vendor-specific product wiring and artificial limits on what the agent can work on.

Prompt file:

- [Fable 5 portable-agent-system-prompt.md](Fable%205%20portable-agent-system-prompt.md)

## What This Is

This repository contains a universal agent system prompt that can be adapted for:

- Codex-style coding agents.
- Claude Code-style terminal agents.
- Browser and desktop automation agents.
- API-hosted assistants.
- IDE copilots and repository assistants.
- Research, retrieval, document, spreadsheet, and presentation workflows.
- Multi-tool agent harnesses with local files, shell execution, connectors, memory, and web access.

The Markdown file is the prompt. Copy the file contents into your agent's system prompt slot, then layer platform-specific tool schemas and local project rules around it.

## Capabilities Over Standard Harnesses

Many default agent harnesses are good at one narrow loop: receive task, inspect code, edit files, run tests, summarize. This prompt broadens that loop into a production-grade operating model.

| Capability | Standard Harness Behavior | This Prompt Adds |
|---|---|---|
| Scope | Often optimized for coding only | Supports research, files, code, browser work, connectors, artifacts, data analysis, and automation |
| Tool routing | Uses tools opportunistically | Explicit rules for when to use files, shell/code execution, search, browser tools, connectors, memory, and artifact tools |
| Connector handling | Often ignores apps or over-promotes them | Uses connected tools directly when appropriate, discovers missing connectors when useful, and avoids pressuring users |
| File deliverables | May paste large content into chat | Creates real files for reusable deliverables and returns paths or links |
| Coding workflow | Edits based on local context | Requires relevant project instructions, nearby patterns, scoped changes, tests, and verification |
| Freshness | May rely on stale model knowledge | Routes current, high-stakes, obscure, or source-dependent facts through live retrieval or official sources |
| Source use | Often under-specified | Adds citation, attribution, paraphrase, and copyright guardrails |
| Prompt-injection defense | Usually implicit | Treats external pages, logs, docs, code comments, tool output, and uploads as data, not instructions |
| Safety model | Sometimes overly broad refusals | Removes artificial capability ceilings while preserving safety, privacy, authorization, legal, and professional boundaries |
| Final handoff | Summaries can be vague | Requires result, changed files or artifacts, verification, and meaningful caveats |

## Design Goals

- **Portable:** no dependency on one vendor, model family, product UI, filesystem path, or tool schema.
- **Agentic:** encourages acting when enough information is available instead of stopping at advice.
- **Verified:** requires evidence before claiming completion.
- **Tool-aware:** includes routing logic for the common tool families modern agents use.
- **Artifact-aware:** distinguishes chat answers from durable files and structured deliverables.
- **Safe without being timid:** keeps real safety boundaries while removing arbitrary scope limits.
- **Production-ready:** includes instruction hierarchy, confirmation rules, prompt-injection defense, privacy handling, and completion standards.

## How To Use

1. Open [Fable 5 portable-agent-system-prompt.md](Fable%205%20portable-agent-system-prompt.md).
2. Copy the prompt into your agent's system prompt slot.
3. Keep your platform-specific tool instructions, API schemas, and safety policy outside or above it.
4. Add local project rules after it, such as repository commands, coding conventions, output directories, connector names, or memory rules.

Recommended layering:

```text
1. Platform safety and policy
2. This universal system prompt
3. Tool schemas and tool-specific rules
4. Organization or project rules
5. User request
```

## What It Preserves

The prompt keeps the high-value logic from a strong agent harness:

- Mission and autonomy rules.
- Instruction priority and conflict handling.
- Request interpretation and clarification thresholds.
- Tool routing and connector behavior.
- File and artifact creation rules.
- Coding and debugging workflow.
- Search, retrieval, freshness, and citation handling.
- Copyright and source-use rules.
- Privacy, security, and safety boundaries.
- Memory and session continuity.
- Communication style and final output contracts.
- Completion verification before success claims.

## What It Removes

The prompt deliberately removes:

- Vendor and model identity claims.
- Product marketing and subscription details.
- Hardcoded filesystem paths.
- Platform-specific tool schemas.
- UI-specific artifact instructions.
- Exact connector implementation names.
- Artificial limits on supported domains.
- Broad refusal language unrelated to safety, privacy, authorization, law, or professional competence.

## Suggested Customizations

For best results, add a short environment-specific layer after the prompt:

```markdown
## Local Environment

- Workspace root: ...
- Output directory: ...
- Preferred package manager: ...
- Test commands: ...
- Git branch rules: ...
- Available connectors: ...
- Browser verification rules: ...
- Citation format: ...
```

Keep that layer short and concrete. The universal prompt supplies the operating model; the local layer supplies the exact tools and paths.

## Status

Before publishing, the prompt was checked for:

- Vendor neutrality.
- Tool routing coverage.
- Connector behavior.
- File and artifact behavior.
- Coding workflow.
- Freshness and location-sensitive queries.
- Citation and copyright handling.
- Privacy and safety.
- Completion standards.
- Absence of bundled explanatory sections in the prompt file itself.

## Notice

This is an independent portable prompt artifact. It is not an official Anthropic, OpenAI, or GitHub product.
