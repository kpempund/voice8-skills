# Voice8 for AI assistants

Connect Claude, ChatGPT or Codex to your Voice8 workspace to build and improve
voice agents. Server URL: `https://mcp.voice8-beryl8.com/mcp`. Every route ends at
the Voice8 sign-in and permission screen, where you choose what the assistant may do.

This repo holds the `voice8-agent-builder` skill: how to design, write and tune a
Voice8 agent. It is optional: without it, the assistant reads the same guide
through the server's `get_guide` tool.

## Claude Desktop
1. Customize → Connectors → Add custom connector → name `Voice8`, the URL above
   → Connect → sign in → Allow.
2. Optional: upload [`voice8-agent-builder.zip`](https://github.com/kpempund/voice8-skills/releases/latest/download/voice8-agent-builder.zip)
   under Customize → Skills.

## ChatGPT
Plugins → + → Add custom MCP server → the URL above → accept the warning → sign
in → Allow.

## Claude Code
```
/plugin install voice8 --marketplace kpempund/voice8-skills
```
On Claude Code older than 2.1.275, run `/plugin marketplace add kpempund/voice8-skills`
then `/plugin install voice8`. The plugin adds the server and the skill. Then `/mcp` → voice8 → Authenticate →
sign in → Allow.

## Codex (and other coding agents)
```
codex mcp add voice8 --url https://mcp.voice8-beryl8.com/mcp
codex mcp login voice8
npx skills add kpempund/voice8-skills -a codex -g
```
`npx skills` installs the skill into most coding agents; drop `-a codex` to pick
from the list.

This repo is published from Voice8's own repository; changes made here are
overwritten.
