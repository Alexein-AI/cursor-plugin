# Alexein AI for Grok Build (formerly Cursor)

Gives Grok Build your [Alexein](https://alexein.ai) memory: the agent searches what you have told Alexein before
answering, and saves new facts as you work, so the next session, and your other apps, pick up where this one left off.

The plugin adds one MCP server, `alexein-ai`, which reaches Alexein at `https://api.alexein.ai/v1/mcp` with the
plugin's own sign-in, a rule, `alexein-ai`, and a skill, `alexein-memory`, that tell the agent when to search and to save almost everything, and hooks that bring
memory into each session and save it as you work (below). It needs [Node.js](https://nodejs.org) 20 or later on your
`PATH`. The full tool list is at
[docs.alexein.ai/mcp/tools](https://docs.alexein.ai/mcp/tools).

## One memory across your AI tools

Alexein is your own memory, not Grok Build's. Connect it to the other AI tools you use too (Claude, ChatGPT, GitHub
Copilot, Antigravity and more) and they all share it: a preference you mention in one, a decision you make in
another, or a detail about your project is there in Grok Build the next time it matters, and the other way round. It
also holds what you chose to connect to Alexein, such as Slack, GitHub or email, so answers can come from your
team's conversations and past decisions, not only this chat.

## Install

[Add to Grok Build](cursor://anysphere.cursor-deeplink/mcp/install?name=alexein-ai&config=eyJ1cmwiOiJodHRwczovL2FwaS5hbGV4ZWluLmFpL3YxL21jcCJ9)

The link adds the MCP server alone, which signs in through Grok Build (OAuth 2.1 with dynamic client registration).
Once the plugin is listed in the Grok Build marketplace, you can also install it from there by searching for **Alexein
AI**, which adds the rule, the skill and the hooks as well.

## Sign in

The plugin signs in once, for the memory tools and the hooks together. The first time a session starts, your browser
opens Alexein's sign-in. Sign in (or create a free account at [memory.alexein.ai](https://memory.alexein.ai)) and
select **Allow**; nothing is copied or pasted. Until then the `alexein-ai` server offers one tool, `alexein_sign_in`, which opens the
sign-in again; once you allow it, the memory tools appear by themselves. The same sign-in turns on recall and saving
your sessions (below), as the sign-in page says; `ALEXEIN_CAPTURE=false` keeps recall and saves no session.
To keep the memory tools read-only (no `memory_add`), put `"tools_save": false` in `~/.config/alexein/hooks.json`
(or set `ALEXEIN_TOOLS_SAVE=false`). Grok Build finds `node` only where its `PATH`
reaches it: if `node --version` works in a terminal but not for Grok Build, start Grok Build from that terminal.

Everything saved can be seen, downloaded and erased in the Alexein app, under **My memory**. To disconnect, remove the
plugin, or revoke its key (**Grok Build · your computer's name**, or **Grok Build · signed in with a code**) under **My memory › Personal keys**; for the server added by the
link alone, remove it or disconnect Grok Build in Alexein under **AI assistants**.

## Help

[docs.alexein.ai](https://docs.alexein.ai) · zainali@alexein.ai · [Privacy](https://alexein.ai/legal/privacy) ·
[Terms](https://alexein.ai/legal/terms)

## Recall and saving sessions

The plugin also adds hooks (`hooks/hooks.json`) and an always-on rule with the note on how to use the memory tools, and the `alexein-memory` skill (`skills/alexein-memory/SKILL.md`) with the whole of it. Until they are signed in they only keep that rule; nothing is read or sent.

They use the same sign-in as the memory tools (above). If you leave it, it
opens again at most once a day, three times in all; after **Cancel** it never opens by itself again, and
`node <plugin>/scripts/alexein_hooks.mjs run cursor sign-in` opens it whenever you like. The key it makes is a
personal key labelled **Grok Build · your computer's name** (**Grok Build · signed in with a code** when it was signed in with
a code, below), listed under **My memory › Personal keys**, and kept in
`~/.alexein/hooks/cursor/`, readable only by you. Instead, a key of your own can go in `ALEXEIN_API_KEY` (a personal
key from **My memory › Personal keys**, **Read and write**; or `api_key` in `~/.config/alexein/hooks.json`). It is used
only once Alexein says it is a personal key: a project's key (the one your own app uses) would save your sessions
to an app user of that project. With a self-hosted `ALEXEIN_API_URL`, the sign-in opens only once
`ALEXEIN_CONSOLE_URL` names that Alexein's app.

Signed in, or with a key:

- **Profile.** Each session starts with what your memory always holds about you: how you asked to be helped,
  how you write, what you taught an assistant, and what is true now, up to about 2,000 tokens. It waits at most
  2 seconds, and it is free on every plan. `ALEXEIN_SESSION_PROFILE=0` turns it off.
- **Recall.** The first message of each session is looked up in your memory and the best matches are added as
  context, with the first tool the agent runs (Grok Build's prompt hook can't add context). A later message that turns to a new topic is looked up too, with the next tool result. Each adds only what bears on what was asked, at most about 600 tokens, waits at most 2.5 seconds, and counts as one retrieval on your plan.
- **Saving sessions.** What you ask and the agent's final replies are saved to your memory, with the names of files
  changed and commands run (never their contents or output), five exchanges at a time. Anything that looks like a
  password, key or token is removed first. `ALEXEIN_CAPTURE=false` keeps recall and saves nothing.

`ALEXEIN_RECALL_EVERY_PROMPT=0` turns off the lookup of later messages; `ALEXEIN_ASK_CATCH` has no effect in Grok Build: its stop hook can only send the agent on with a message in your name. With `ALEXEIN_RECALL_BEFORE_EDIT=1`, the first edit of a file also brings what memory holds about it (the search names the file and up to six names from the edit, never the file's contents) with that edit's result (Grok Build's before-tool hook can't add context). `ALEXEIN_SIGN_IN=0` keeps the sign-in from ever opening a browser. Then, as in CI or over SSH, `run cursor sign-in` prints an address to open in a browser on any computer, and the page shows a code to give back with the command it prints; the key is labelled **Grok Build · signed in with a code**. A `BROWSER` set in the environment is what opens the browser.

`node <plugin>/scripts/alexein_hooks.mjs run cursor pause` (or `resume`, `status`) turns this off and on; the memory
tools keep working while paused. The hooks and the memory tools' server are the same script as the Claude Code
plugin's
([claude-plugins](https://github.com/Alexein-AI/claude-plugins)).
