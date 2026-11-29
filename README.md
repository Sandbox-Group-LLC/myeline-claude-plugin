# Myeline

Plug-and-play memory for AI agents, with receipts.

Myeline connects an agent to a reviewed knowledge base that survives every
session. The agent searches it before answering questions about the user's
preferences, history, decisions, and projects, saves what the user asks it to
remember, and every memory carries its source. Machines propose, humans
approve: nothing becomes memory without the user's click in the Myeline
workspace.

This plugin adds the hosted Myeline MCP server (streamable HTTP with OAuth).

> **Myeline is a commercial product, not free software.** These connector files are open source under the MIT license and free to use. The Myeline service is not: it runs on Myeline's plans, a free tier and paid plans, under the [Terms of Service](https://myeline.si/tos).

- Server: https://cortex.myeline.si/mcp
- Sign up free: https://workspace.myeline.si
- Docs: https://github.com/Sandbox-Group-LLC/myeline-mcp
- Privacy: Myeline stores only what the user asks the agent to send. It never
  reads conversations or files on its own.

## Tools

- `cortex_query` - search the knowledge base; every answer shows its source
- `cortex_remember` / `cortex_add_fact` - stage a memory for user approval
- `cortex_retract` - remove a memory with a stated reason
- `cortex_daily_card` - file a day's card when the user asks for it
- `cortex_save_prompt` / `cortex_prompt` - saved prompts by #handle

## Install (Claude Code 2.1.275+)

```
/plugin install myeline --marketplace Sandbox-Group-LLC/myeline-claude-plugin
```

## License

The files in this repository are MIT licensed, by Sandbox Group LLC. That covers these connector files only: Myeline itself is a commercial product (see the notice at the top) and is governed by the [Terms of Service](https://myeline.si/tos).
