# Shiro MCP connector

Connect your AI assistant to [Shiro](https://meetshiro.com/?utm_source=github&utm_medium=directory&utm_campaign=2026-11-distribution), a book-writing app for novels and long non-fiction, in English, French, German, Spanish, Hindi and Japanese.

Your agent can read your whole book: the outline, every scene, your characters and places, your style sheet and your notes. Ask it to find where a character was last seen, check a timeline, count how often a phrase comes back, or tighten a scene.

This repository holds the public connection configuration, a Shiro skill and setup notes for the hosted Shiro MCP server. It does not contain Shiro's app or server code.

## Connect

- Endpoint: `https://api.meetshiro.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE and dynamic client registration
- Account: sign in with your Shiro account, or create a free one from the sign-in page

### Claude Code

```sh
claude mcp add --transport http shiro https://api.meetshiro.com/mcp
```

Then open `/mcp` and sign in to Shiro in the browser. Or install the plugin, which adds the connection and the Shiro skill:

```sh
/plugin marketplace add meetshiro/shiro-mcp
/plugin install shiro@shiro
```

### Claude and Claude Desktop

Open [Shiro in Claude's connectors directory](https://claude.ai/directory/connectors/shiro), connect it, then sign in to Shiro and choose Allow.

If the listing doesn't open, add Shiro as a custom connector: in Claude, open Customize, Connectors, choose Add, then Add custom connector, paste `https://api.meetshiro.com/mcp`, and choose Connect next to Shiro.

On a Team or Enterprise plan, an Owner adds Shiro once for the organization, then each member connects.

### Gemini CLI

```sh
gemini extensions install https://github.com/meetshiro/shiro-mcp
```

Then run `/mcp auth shiro` to sign in.

### Cursor

[Add Shiro to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=shiro&config=eyJ1cmwiOiJodHRwczovL2FwaS5tZWV0c2hpcm8uY29tL21jcCJ9), or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "shiro": { "url": "https://api.meetshiro.com/mcp" } } }
```

### Kiro

[Add Shiro to Kiro](https://kiro.dev/launch/mcp/add?name=shiro&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.meetshiro.com%2Fmcp%22%7D)

### Cline

In the Cline CLI or the extension's MCP servers, add a server: type **Remote (HTTP)**, URL `https://api.meetshiro.com/mcp`, authentication **OAuth**, and leave the OAuth client ID empty (Shiro registers the client itself). Cline opens the browser to sign in.

### VS Code

```sh
code --add-mcp '{"name":"shiro","type":"http","url":"https://api.meetshiro.com/mcp"}'
```

### Codex

```sh
codex mcp add shiro --url https://api.meetshiro.com/mcp
codex mcp login shiro
```

### ChatGPT and other clients

Add `https://api.meetshiro.com/mcp` as a remote MCP server (in ChatGPT, through developer mode connectors) and complete the OAuth sign-in. `.mcp.json` in this repository holds the same declaration. No key and no local process are needed.

### A project on your disk

Shiro's desktop app keeps local projects as plain Markdown folders. The Shiro CLI serves one of them over stdio, with no account and no network:

```sh
npx -y @meetshiro/cli mcp "/path/to/My Book"
```

## The Shiro skill

The skill in `skills/shiro` teaches an agent how to work on a book in Shiro: read the project card and the outline first, take a long book a chapter at a time, and keep the writer's voice. The Claude plugin and the Gemini extension include it. For other agents:

```sh
npx skills add meetshiro/shiro-mcp
```

## What your agent can do

About 85 tools cover what a writer does in Shiro:

- **Read**: the project card, the outline (scene by scene or one line per chapter), scenes, whole chapters a page at a time, World entries, notes, research, comments, history and stats.
- **Write**: edit and insert prose, create chapters and scenes, try another take of a scene as an alternative, fill World entries, file notes and Inbox captures.
- **Shape**: structure, story beats, revision passes, labels, goals and the style sheet.
- **Check and publish**: continuity checks, counts, compile, EPUB and print export.

A tool that both reads and changes the book is offered in two: `<name>_read`, marked read only, and `<name>`. Two more tools, `review_apply` and `review_reject`, are the Apply and Reject buttons of Shiro's view in Claude: they are app-only (`_meta.ui.visibility: ["app"]`), hidden from the model, and refused without the ticket only the view is given. The full list, with each tool's description, is in [docs/agents/tools.md](https://github.com/meetshiro/shiro-desktop/blob/main/docs/agents/tools.md).

## How changes are kept

Your agent works on the book as you would. Every call is one entry in the project's History, named for the agent, and each scene it changes keeps a version from before and after, so you can restore the text of any scene from its History. Scenes and notes you hide from Shiro stay out of its reach.

Some changes cannot be undone, or reach other people, so they wait for your own yes: deleting something for good from the trash, the stash or a scene's snapshots, deleting a skill, accepting or rejecting every suggestion at once, sharing the book with someone, and publishing or taking down an author page. Your client asks you first, or, where it cannot ask, the change waits in Shiro until you apply it. Once you say yes, deleting from the trash, the stash or the snapshots cannot be undone, and History cannot take back what someone you shared the book with has seen.

The agent can also choose to suggest a change instead of making it, with the `suggest` tool: the suggestion waits in Shiro until you apply or reject it, change by change. Only you apply or reject: the Apply and Reject buttons in Shiro's view in Claude are yours alone, and the agent cannot press them. In Shiro's settings you can limit an agent to suggesting only; it then gets no tool that changes the book. An agent connected by someone who may only suggest on a shared book is limited the same way.

If a tool fails or none fits, the agent tells you and offers to send a note to Shiro's team; nothing is sent unless you say yes.

## Example prompts

- Where does Mara last appear before chapter 12, and what is she carrying?
- List every scene set at night in part two, with its word count.
- Tighten the opening scene of chapter 3 and keep my voice.
- Check that the ages in my World entries match the timeline.
- Export the book as an EPUB.

## Documentation and support

- [Connection guide](https://meetshiro.com/agents/)
- [llms.txt](https://meetshiro.com/llms.txt)
- [Support](https://meetshiro.com/support/)
- [Privacy](https://meetshiro.com/privacy/)
- [Terms](https://meetshiro.com/terms/)
- Email: hello@meetshiro.com

## License

The connection configuration, the skill and the documentation in this repository are MIT licensed. The hosted Shiro service is governed by its own [terms](https://meetshiro.com/terms/). See `NOTICE` for the name and logo.
