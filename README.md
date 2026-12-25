# Ownlink for AI apps

[Ownlink](https://ownlink.f-robo.com) shares files and folders straight from your own Mac or
PC with a link: whoever opens it downloads from your computer, with no upload first. This
repository connects AI apps to your Ownlink account through Ownlink's remote MCP server,

```
https://ownlink.f-robo.com/mcp
```

so you can just ask: "share the Wedding photos folder with Mina for a week", "which of my
links are still open?", "pause the link for the printer". Sign-in is OAuth: you approve each
app on an Ownlink page, and you can disconnect it at any time.

Setup for every app, the tools and example prompts: https://ownlink.f-robo.com/ai/

## What is here

| Path | For |
| --- | --- |
| `.claude-plugin/marketplace.json`, `plugins/ownlink/` | Claude Code plugin (MCP server + skill) |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `server.json` | The official MCP Registry entry (`com.f-robo.ownlink/mcp`) |
| `chatgpt/` | ChatGPT plugin package (zipped for upload) |

## Quick install

- **Claude** (claude.ai, desktop, mobile): Settings › Connectors › *Add custom connector*
  with the address above (or Ownlink in the directory, once it is listed).
- **Claude Code**: `/plugin marketplace add f-robo/ownlink-ai`, then `/plugin install ownlink@ownlink`.
  Or `claude mcp add --transport http ownlink https://ownlink.f-robo.com/mcp`.
- **ChatGPT**: Ownlink in the plugin directory, once it is listed. Until then, add the address in
  developer mode.
- **Gemini CLI**: `gemini extensions install https://github.com/f-robo/ownlink-ai`
- **VS Code, Cursor, LM Studio**: one-click buttons on https://ownlink.f-robo.com/ai/
- **Anything else** that supports remote MCP (Streamable HTTP + OAuth): use the address above.

## Privacy

File contents never go to the AI app. The AI app sees only names,
sizes and paths inside the folders you allowed, and the details of your links.
[Privacy policy](https://ownlink.f-robo.com/privacy) · [Terms](https://ownlink.f-robo.com/terms)

Made by F-ROBO Co., Ltd. · Support: gigasu@gmail.com
