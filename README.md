# AI Science Tracker plugins

Agent plugins for [AI Science Tracker](https://aisciencetracker.org/), an open catalog of AI-enabled scientific discoveries, each linked to its original source with an evidence level, plus open research questions and a global vulnerability dataset.

This small repository holds only the installable plugins. The catalog, data and MCP server source live in [marcello-pichini/ai-science-tracker](https://github.com/marcello-pichini/ai-science-tracker).

## What is included

- `ai-science-tracker`: skill for recent AI-enabled discoveries, model releases and vulnerabilities, plus the remote MCP server.
- `ai-vulnerability-tracker`: skill for known exploited and recent critical vulnerabilities, plus the remote MCP server.
- `gemini-extension.json`: Gemini CLI extension for the same MCP server.

All of them are read-only and need no API key. The MCP server is `https://mcp.aisciencetracker.org/mcp` (Streamable HTTP).

## Install

Claude Code:

```
/plugin marketplace add marcello-pichini/ai-science-tracker-plugin
/plugin install ai-science-tracker@ai-science-tracker
```

Gemini CLI:

```
gemini extensions install https://github.com/marcello-pichini/ai-science-tracker-plugin
```

Any MCP client: add `https://mcp.aisciencetracker.org/mcp` as a remote server.

## License

Code MIT. Catalog data CC BY 4.0, attribute "AI Science Tracker, https://aisciencetracker.org/".
