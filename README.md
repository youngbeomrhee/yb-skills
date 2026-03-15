# yb-skills

> Claude Code Plugin marketplace

Claude Code plugins & skills by youngbeomrhee

## Installation

```bash
# Add marketplace (one-time)
/plugin marketplace add youngbeomrhee/yb-skills

# Install a plugin
/plugin install claude-md-creator@yb-skills
```

## Available Plugins

| Plugin Name | Description | Skills | Command |
|---|---|---|---|
| claude-md-creator | Create, evaluate, and improve CLAUDE.md files. Claude-native evaluation using Read/Glob/Grep — no external scripts required. | 3 | `/plugin install claude-md-creator@yb-skills` |

## Adding New Plugins

Place new plugins under the `plugins/` directory and register them in `.claude-plugin/marketplace.json`.

Each plugin should contain its own `README.md`, skill definitions, and any supporting agents or evaluation assets.

## Structure

```
yb-skills/
├── .claude-plugin/
│   └── marketplace.json          # Plugin registry
├── plugins/
│   ├── claude-md-creator/        # CLAUDE.md evaluation plugin
│   └── your-next-plugin/         # Future plugins here
└── README.md
```

## License

MIT
