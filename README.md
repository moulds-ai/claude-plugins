# Moulds plugins for Claude Code

This repository is the Claude Code marketplace of Moulds. It holds one plugin, `moulds`: Claude puts a Python AI agent you already built into production on Moulds. See [plugins/moulds/README.md](plugins/moulds/README.md).

In a terminal, in your agent's folder:

    claude plugin install moulds --marketplace moulds-ai/claude-plugins && claude "Put this agent into production"

Or inside Claude Code:

    /plugin marketplace add moulds-ai/claude-plugins
    /plugin install moulds@moulds

License: MIT.
