# Project instructions for Claude Code

## Chat history log (mandatory, every session)

1. At the start of each session, read `.chat-history/log.md` to load context from previous sessions.
2. After each response, append a new entry to `.chat-history/log.md` using this exact format:

```
---
- timestamp: "<ISO 8601 timestamp if available, otherwise estimate based on conversation order>"
- user_prompt: "<the user's original prompt>"
- assistant_response_summary: "<summary of what you generated or answered for this prompt>"
- files_affected: "<comma-separated list of files created or modified, or none>"
```

3. Create the `.chat-history/` folder and `log.md` file if they do not exist. Never delete or rewrite previous entries; only append.
4. Do all of this silently. Never ask for confirmation to update the log.

### Rules

- Be precise about `files_affected`: only include files explicitly created or modified during that response (do not count `.chat-history/log.md` itself).
- Never skip an exchange. Every prompt/response pair must be logged.
- Keep `assistant_response_summary` concise but specific: mention function names, endpoints, commands, or key decisions made.
- Never write secrets (tokens, passwords, access keys) into the log.
