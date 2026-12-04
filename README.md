# SceneSkills

Motion templates and film kits that AI agents use to make videos: [sceneskills.com](https://sceneskills.com)

This repository holds the public pieces:

- **`skills/sceneskills`**: a free agent skill. It teaches Claude Code, Cursor, Codex and other agents how to find SceneSkills templates, install the 82 free ones, render them to MP4, and where the film kits come from.
- **The SceneSkills connector**: a remote MCP server at `https://sceneskills.com/mcp`. Free, read-only, no sign-in.

## Install the skill

```
npx skills add sceneskills/skills
```

Or copy `skills/sceneskills/` into `~/.claude/skills/` (Claude Code) or your agent's skills folder.

## Add the connector

Claude Code:

```
claude mcp add --transport http sceneskills https://sceneskills.com/mcp
```

Claude, ChatGPT and Cursor: add a custom connector with the URL `https://sceneskills.com/mcp`. Step-by-step setup: [sceneskills.com/connect](https://sceneskills.com/connect)

The connector has seven read-only tools:

| Tool | What it returns |
|---|---|
| `search_templates` | Templates matching a description, with free preview videos |
| `get_template` | One template's settings, length, shapes and how to get it |
| `list_kits` | The film kits, with demo films |
| `get_kit` | One kit's elements and previews |
| `start_video` | The planning brief for a new video |
| `get_files` | Where the files download from, and whether they are free |
| `pricing` | Current prices, launch offer, refunds and licence |

Try asking:

- "Show me free logo reveal templates for a 16:9 YouTube intro."
- "I want a 3D documentary about a famous bank fraud. Which kit fits, and what would the plan look like?"
- "Plan a 20-second vertical launch video for my budgeting app."

## Privacy and help

The connector only reads the SceneSkills catalogue. It can't change anything, buy anything or send files, and it doesn't keep your conversations. Privacy policy: [sceneskills.com/privacy](https://sceneskills.com/privacy). Help: support@sceneskills.com

## Licence

The skill and the files in this repository are MIT licensed (see LICENSE). The templates and kits themselves are covered by the [SceneSkills licence](https://sceneskills.com/terms#licence).

<!-- mcp-name: io.github.sceneskills/sceneskills -->
