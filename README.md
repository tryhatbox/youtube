# Hatbox YouTube Spy

See which videos are blowing up in your niche today and what their titles promise, so your next video gets the views.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/youtube
```

Type it with the slash: `setup tryhatbox youtube` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/youtube`.
It asks for your email, connects YouTube Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/youtube](https://tryhatbox.com/youtube).
Claude Code plugin: `/plugin marketplace add tryhatbox/youtube`, then `/plugin install hatbox-youtube@hatbox-youtube`, then say
`set up hatbox youtube spy`.

## What you can ask

- "I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title."
- "Show the 10 latest videos on MrBeast's channel with views, and which ones beat his average."
- "Give me 10 video ideas for 'home workout' that people actually search for, with real monthly Google searches."

## How it works

YouTube Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:youtube:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/youtube) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
