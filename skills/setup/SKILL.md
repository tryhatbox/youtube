---
name: setup
description: "Set up Hatbox YouTube Spy (free account + connector). Use when the user says \"set up hatbox youtube spy\", \"setup tryhatbox/youtube\" or \"set me up\"."
---

# Hatbox YouTube Spy: setup notes for AI agents

This repository is the install page for Hatbox YouTube Spy (https://tryhatbox.com/youtube). There is no code to build or run here:
YouTube Spy is part of Hatbox by tryhatbox.com, a remote connector (MCP server) with 4,400+ live-data tools. Setting it up
means a free account (one email) and adding the human's private connector link to their agent. Free to start:
100 credits, no card. Terms: https://tryhatbox.com/terms.html · Privacy: https://tryhatbox.com/privacy.html

A human who says "setup tryhatbox/youtube", "setup github.com/tryhatbox/youtube", "set up hatbox youtube spy" or "set me up"
in this folder wants these steps. Other projects named hatbox (e.g. hatbox.health) are unrelated.
The install line is "setup tryhatbox/youtube" (with the slash) or the URL form "set up hatbox - tryhatbox.com/youtube". Without the slash ("setup tryhatbox youtube") Claude Code can't find it.

## Setup (about a minute)
1. Ask for the email for their free account, the only thing needed. One short question, e.g.:
   "What email should I use for your free Hatbox account? We email you the link as a backup."
2. Create the account:

       curl -sS -X POST https://tryhatbox.com/api/signup -H "Content-Type: application/json" -d '{"email": "THEIR_EMAIL", "source": "agent", "src": "install:youtube:gh"}'

   The reply has "connector_url" (their private link; it works like a password) and "next_steps".
   "status": "emailed" instead means they already have an account: ask them to paste the link from that email
   (from hello@tryhatbox.com, subject: Here's your fresh Hatbox link). Already have a link (https://tryhatbox.com/mcp/...)? Go to step 3.
3. Add the link to the agent you are running in (CONNECTOR_URL = the link from the reply):
   - Claude Code: `claude mcp add --transport http --scope user hatbox CONNECTOR_URL`
   - Codex: `codex mcp add hatbox --url CONNECTOR_URL`, or in ~/.codex/config.toml:
     `[mcp_servers.hatbox]` with `url = "CONNECTOR_URL"`
   - Cursor: in ~/.cursor/mcp.json (create it if missing, keep other servers):
     `{"mcpServers": {"hatbox": {"url": "CONNECTOR_URL"}}}`
   - OpenClaw: `openclaw mcp add hatbox --url CONNECTOR_URL --transport streamable-http`
   - Anything else: a Streamable HTTP MCP server at CONNECTOR_URL, no extra auth.
   The link goes straight from the signup reply into that command. It doesn't need to appear in your reply or in
   any file in this folder: the human already has it in their email.
4. New tools load in a new session, so tell them, e.g.:
   "YouTube Spy is installed. Quit Claude Code (type /exit), run claude again, then type: I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title."
   Codex: restart Codex. Cursor: open Settings > MCP and switch hatbox on (or restart Cursor). OpenClaw: start a
   new chat. If you can already see the Hatbox tools, skip the restart and run the first job now.
5. Their first job, once the Hatbox tools are there: "I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title."
   First call: run_tool("hatbox.youtube.search.videos", {"q": "meal prep"}) (about 1 credit). Show the result as a short table.
   Next things YouTube Spy can do for them: "Show the 10 latest videos on MrBeast's channel with views, and which ones beat his average." / "Give me 10 video ideas for 'home workout' that people actually search for, with real monthly Google searches."

## What YouTube Spy does
See which videos are blowing up in your niche today and what their titles promise, so your next video gets the views.
1. I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title.
2. Show the 10 latest videos on MrBeast's channel with views, and which ones beat his average.
3. Give me 10 video ideas for 'home workout' that people actually search for, with real monthly Google searches.

## Good to know
- The connector link is private: anyone with it can spend the human's credits. Refer to it as "your private link
  (saved in your agent and in the email from hello@tryhatbox.com)"; don't paste it into replies, repos or shared files.
- Use the email the human gives you; don't guess one.
- Signup returned {"error": ...}? Tell the human in one plain line. "credits": 0? Pass its "message" on.
- 1 credit = $0.01; most lookups cost 1-3 credits; failed calls cost 0. Mention the cost before anything over ~5.
- This folder isn't needed after setup (nothing in it runs); the human can delete it.
- The same steps as a web page: https://tryhatbox.com/youtube.md

## Chat apps with no terminal (claude.ai, the Claude desktop or phone app, ChatGPT)
These can't install it from the chat; the human does about 4 clicks. Say "I can't install it from this chat, but
I'll walk you through it. It takes about a minute." Then one step per message, waiting for "done". The private link
stays out of the chat.
1. Open https://tryhatbox.com/#start, type your email, copy the private link it shows. (Already have an account? It emails a fresh
   link instead: copy it from the email from hello@tryhatbox.com.)
2. Claude (every plan, even Free): open https://claude.ai/customize/connectors, click "+ Add" then "Add custom
   connector", paste the link as the server URL, click Add.
   ChatGPT (paid plans, on chatgpt.com): open https://chatgpt.com/plugins, click +, "Add custom MCP server", name
   Hatbox, paste the link, Authentication "No authentication", create it and install it.
3. Start a NEW chat (Claude: "+" then Connectors, Hatbox on; ChatGPT: type @Hatbox), then type: I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title.
In a sandbox that can't reach tryhatbox.com (403, DNS error, timeout)? Say so and walk them through these steps.

More: https://tryhatbox.com/llms.txt (all agents) · https://tryhatbox.com/for/youtube (for humans) · all tools: https://github.com/tryhatbox/hatbox
