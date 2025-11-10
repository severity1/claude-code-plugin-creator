# Claude Code Plugin Creator

A comprehensive skill for creating, scaffolding, and developing Claude Code plugins.

## Overview

This plugin provides end-to-end support for Claude Code plugin development, from initial scaffolding to distribution. It includes automation scripts, component templates, reference documentation, and a guided workflow. The skill supports creating all five plugin component types: commands, agents, skills, hooks, and MCP servers.

## Installation

### Local Development Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/severity1/claude-code-plugin-creator.git
   cd claude-code-plugin-creator
   ```

2. Add the local marketplace:
   ```bash
   claude plugin marketplace add /absolute/path/to/claude-code-plugin-creator/.dev-marketplace
   ```

3. Install the plugin:
   ```bash
   claude plugin install plugin-creator@local-dev
   ```

### Marketplace Installation

Once published to a marketplace:

```bash
claude plugin marketplace add severity1/claude-code-marketplace
claude plugin install plugin-creator@claude-code-marketplace
```

## Usage

### Quick Start

Simply ask Claude to create a plugin:

```
"Create a new plugin called my-plugin"
```

Claude will guide you through the process, from gathering requirements to scaffolding the complete structure.

### Testing Your Plugin

The plugin includes a pre-configured local marketplace at `.dev-marketplace/`:

```bash
claude plugin marketplace add /path/to/your-plugin/.dev-marketplace
claude plugin install your-plugin@local-dev
```

Iterate with uninstall/reinstall:
```bash
claude plugin uninstall your-plugin
claude plugin install your-plugin@local-dev
```

### Validate Your Plugin

```bash
claude plugin validate /path/to/your-plugin
```

### Directory Structure

```
your-plugin/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── .dev-marketplace/
│   └── .claude-plugin/
│       └── marketplace.json     # Local testing marketplace
├── commands/                    # Slash commands (optional)
├── agents/                      # Subagents (optional)
├── skills/                      # Skills (optional)
├── hooks/
│   └── hooks.json              # Event hooks (optional)
├── .mcp.json                   # MCP servers (optional)
└── README.md
```

## License

MIT

## Author

severity1
