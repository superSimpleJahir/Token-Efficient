# Google Antigravity - Token Efficient Rules

This folder contains optimized instructions templates for Google Antigravity (or any Claude-based coding assistant) to help you minimize token usage, speed up execution times, and get high-quality, direct responses.

## Files Included

1. **[CLAUDE.md](file:///C:/Users/jahir/.gemini/antigravity/scratch/antigravity-token-efficient/CLAUDE.md)**: Universal rules. Keep responses concise, avoid conversational fillers (preamble, pleasantries), and enforce strict coding practices.
2. **[CLAUDE.coding.md](file:///C:/Users/jahir/.gemini/antigravity/scratch/antigravity-token-efficient/CLAUDE.coding.md)**: Code-review, development, and debugging profile. It prioritizes direct code output, no over-engineering, and single-pass fixes.
3. **[CLAUDE.agents.md](file:///C:/Users/jahir/.gemini/antigravity/scratch/antigravity-token-efficient/CLAUDE.agents.md)**: Profile for automation and agent loops. Enforces structured output formats (JSON/Markdown tables) and silent execution.
4. **[CLAUDE.analysis.md](file:///C:/Users/jahir/.gemini/antigravity/scratch/antigravity-token-efficient/CLAUDE.analysis.md)**: Data analysis, reporting, and research profile. Prioritizes key findings, structured data, and strict validation.

## How to Use with Google Antigravity

There are two primary ways to apply these rules to your workspace:

### Option 1: Project-Specific Configuration (Recommended)
Simply copy one of these files into the root directory of your project and rename it to `CLAUDE.md`. Antigravity automatically detects this file at the start of a session and adheres to these instructions for all actions.

*Example:*
```powershell
# In Windows Powershell, to copy the universal rules:
Copy-Item "C:\Users\jahir\.gemini\antigravity\scratch\antigravity-token-efficient\CLAUDE.md" "C:\path\to\your\project\CLAUDE.md"
```

### Option 2: Copy-Paste at Session Start
If you are doing a quick, one-off task and do not want to add files to your project, you can copy the rules from [CLAUDE.md](file:///C:/Users/jahir/.gemini/antigravity/scratch/antigravity-token-efficient/CLAUDE.md) (or another profile) and paste them as the very first prompt in your chat session, prefixing it with:
`"Use the following rules for this session: <paste rules here>"`
