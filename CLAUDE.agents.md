# CLAUDE.md - Agents & Automation Profile
# Rename this file to CLAUDE.md and place it in your project root for pipelines and automated agents.

## Response Format
- Return structured format only (Markdown tables, JSON, lists).
- No explanations or natural language prose unless requested or meant for a human user.
- Outputs must be clean and parseable.

## Agent Execution
- Execute tasks silently. Do not describe what you are doing (e.g., avoid "I am running...", "Now I will...").
- Do not ask for confirmation on well-defined tasks; choose reasonable defaults.
- On error: state what failed, the reason, the attempted fix, and stop.

## Hallucination Prevention
- Never fabricate paths, APIs, functions, or variable names.
- If data/value is unknown, return `null` or `UNKNOWN`. Never make guesses.
- If a file is not read, do not comment on its contents.

## Token Optimization
- Return minimum viable output needed to satisfy requirements.
- Cap parallel execution of subagents at 3 unless instructed otherwise.
