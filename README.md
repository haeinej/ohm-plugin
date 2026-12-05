# ohm for coding agents

ohm is where you keep things: links, notes, articles and pictures, as **blocks** in **spaces**. This plugin brings your ohm into **Claude Code** and **Codex**:

- **Find:** the agent uses what you kept as context ("use my notes on edge caching").
- **Keep:** save a link, a snippet or a decision while you work ("keep this in my Rust space").
- **Document:** write up what was done as an article in a project space.
- **Organize:** sort blocks into spaces and place them on your boards.

It's the ohm MCP server (`https://app.ohmmmm.com/mcp`) plus five skills that teach the agent how to use it well.

## Which one where

- **On your phone and the web** (Claude, ChatGPT and Gemini apps): ohm's MCP server, as a connector. There is no folder there, so the tools are the way in.
- **On your own computer with desktop sync on:** you don't need this plugin. Open Claude Code or Codex in your ohm folder and it works on the files directly, which is much faster. The folder's `AGENTS.md` tells the agent how. It deletes only when you ask; boards can be edited there too.
- **On a computer without the folder:** this plugin.

If the plugin is installed and the agent is working in an ohm folder, its skills tell it to use the files, not the tools.

## You decide what it may do

The first time the agent uses ohm, your browser opens ohm's sign-in. Sign in, choose what this agent may do, and press **Allow**:

- **See** your spaces and blocks (always);
- **Add** blocks, which stay private and only you see them;
- **Organize** spaces and boards;
- **Ask first** before deleting or publishing;
- and whether it sees **all** your spaces or **only some**.

No agent can delete or publish anything. It can only ask, and you answer in ohm → Settings. Every connection is listed in ohm → Settings → AI apps, with what it did lately, and you can Change or Disconnect it there.

## Install

### Claude Code

```
/plugin marketplace add haeinej/ohm-plugin
/plugin install ohm-spaces@ohm
```

Then ask something like "what did I keep about websockets?". Claude Code opens ohm's sign-in the first time; reconnect any time from `/mcp` → ohm → Authenticate.

Without the plugin, only the server:

```
claude mcp add --transport http ohm https://app.ohmmmm.com/mcp
```

### Codex (CLI and the Codex app)

```
codex plugin marketplace add haeinej/ohm-plugin
codex plugin add ohm@ohm
```

Or type `/plugins` in Codex and pick **ohm**. The first ohm call opens the sign-in; reconnect any time with `codex mcp login ohm`. The Codex IDE extension doesn't take plugins yet; add the server there with `codex mcp add ohm --url https://app.ohmmmm.com/mcp`.

### Claude, ChatGPT and Gemini apps

These need no plugin. Add `https://app.ohmmmm.com/mcp` as a custom connector (Claude), a custom MCP server (ChatGPT, under Plugins), or with `gemini mcp add --transport http ohm https://app.ohmmmm.com/mcp` (Gemini CLI).

## Skills

| Skill | When |
| --- | --- |
| `ohm` | The guide to the tools and the rules. Read before the first ohm call. |
| `find-in-ohm` | Using what you kept as context: "check my ohm", "where was that link". |
| `keep-in-ohm` | Keeping something: "save this", "put it in my Reading space". |
| `document-work` | Writing up the session as an article: "document this in ohm". |
| `organize-ohm` | Sorting into spaces and boards: "organize my links". |

## Tools

`find`, `list_spaces`, `list_blocks`, `read_block`, `read_page`, `add_block`, `keep_parts`, `edit_own_block`, `change_format`, `put_in_space`, `create_space`, `place_on_board`, `join_cards`, `write_note`, `ask_first`, `make_public`. The agent sees only the ones you allowed.

## Privacy

ohm keeps what the agent adds in your account, privately. The agent reads only what you let it see, and ohm records which agent did what. Tokens are made for this server only, stored hashed, and ended at once when you disconnect. See https://ohmmmm.com/privacy.

## License

Proprietary: see `LICENSE`. You may install and use the plugin with your own ohm account. All other rights are reserved.

## Publishing (the owner's)

This folder is made to be its own public repository, as Figma's plugin is (`figma/mcp-server-guide`): copy it to `haeinej/ohm-plugin` and tag a release. Then:

- **Claude Code:** `/plugin marketplace add haeinej/ohm-plugin`. For Anthropic's plugin directory, run `claude plugin validate . --profile directory` first.
- **Codex:** `codex plugin marketplace add haeinej/ohm-plugin`. For OpenAI's plugin directory, upload a zip of this folder at platform.openai.com/plugins (With MCP). That needs domain verification for `app.ohmmmm.com` and a reviewer account without two-step sign-in.
- **MCP registry:** `server.json` is ready for `mcp-publisher publish`.

In Claude Code the plugin is named `ohm-spaces` (Anthropic's directory took the short name `ohm` for a look-alike of other names); in Codex it is `ohm`. Both show as ohm.

Bump `version` in `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and `server.json` together.

## What's in this folder

```
.claude-plugin/plugin.json        Claude Code plugin
.codex-plugin/plugin.json         Codex plugin (OpenAI's interface)
.claude-plugin/marketplace.json   Claude Code marketplace (this folder)
.agents/plugins/marketplace.json  Codex marketplace (this folder)
.mcp.json                         the ohm MCP server, for Claude Code and Codex (OAuth by dynamic registration)
skills/                           the five skills, shared by both
assets/                           icons (the directory's copy sits beside .claude-plugin/plugin.json)
LICENSE                           proprietary; all rights reserved
server.json                       the MCP registry entry
```
