# Moulds plugins for Claude Code and Codex

This repository is the plugin marketplace of Moulds, for Claude Code and for Codex. It holds one plugin, `moulds`: your assistant puts a Python AI agent you already built into production on Moulds. See [plugins/moulds/README.md](plugins/moulds/README.md).

In a terminal, in your agent's folder, with Claude Code:

    claude plugin install moulds --marketplace moulds-ai/claude-plugins && claude "Put this agent into production"

With Codex:

    codex plugin marketplace add moulds-ai/claude-plugins && codex plugin add moulds@moulds && codex "Put this agent into production"

Or inside Claude Code:

    /plugin marketplace add moulds-ai/claude-plugins
    /plugin install moulds@moulds

License: MIT.
