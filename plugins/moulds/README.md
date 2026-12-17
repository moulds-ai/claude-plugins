# Moulds for Claude Code

Your team built the agent. We keep it running.

This plugin has one skill, which tells Claude how to put a Python AI agent you already built into production on Moulds, from the agent's own repository. Ask Claude "put this agent into production", or type `/moulds:deploy`.

The skill uses the `moulds` command line, from PyPI, in four steps:

1. `moulds init` adds two files to your repository, a small server that wraps your agent and a Dockerfile. It changes nothing else.
2. `moulds audit` reads your code and lists the model providers, web addresses and environment variables written in it. It runs nothing.
3. `moulds check` builds the agent from your last commit, starts it, calls it twice (once at /invoke, once as an A2A message) and stops it. The skill tells Claude to ask you first, naming the input and the environment variables it will pass.
4. `moulds deploy` sends it to Moulds and waits until it is live. The skill tells Claude to run it only after you say yes.

On Moulds, every outbound call your agent makes goes through one proxy. In the Moulds dashboard you choose the addresses it may reach, set a daily spend cap, and mark addresses that need approval. A host that needs approval can be reached only while a run started by an approval is running. Moulds does not check what that run sends or how many calls it makes; the run's page lists every call it made to that host. Moulds records every call your agent makes, and the cost of the OpenAI, Anthropic and Gemini model calls it prices.

## What you need

- An agent written in Python: a LangGraph graph, a LangChain runnable, a CrewAI crew, or a function that takes a dict.
- Python 3.11 or newer, git, and Docker running on your machine.
- The `moulds` command: `uv tool install moulds`, or `pipx install moulds`. The skill tells Claude to offer to install it and to ask you first.
- For the deploy step only, a Moulds account. Moulds is in early access: ask for access at https://app.moulds.ai/waitlist. Steps 1 to 3 need no account.

## What runs, and what is sent

The plugin is one skill: instructions Claude follows. It runs nothing by itself. Each command Claude runs for it goes through your Claude Code permission settings, as any other command does.

- `moulds init` and `moulds audit` read and write files in your repository and in `~/.moulds/audits` on your machine. They send nothing.
- `moulds check` runs `docker build`, which downloads the Python base image and the packages your agent lists, and then runs your agent twice on your machine, with the input you confirmed and the variables you named, or every variable in the file you named.
- `moulds login`, which you run yourself, checks your token with the Moulds API, saves it in `~/.moulds/credentials.json` on your machine and logs Docker in to the Moulds registry with it, so Docker keeps a copy too.
- `moulds deploy` sends your agent's container image to the Moulds registry and its version to the Moulds API, `https://api.moulds.ai`, with the token saved by `moulds login`. `moulds logs` reads your agent's logs from the same API.

The skill tells Claude never to ask for your token or read it. You make it on your Profile page in the Moulds dashboard and paste it into `moulds login` in a terminal of your own.

## Install

In Claude Code:

```
/plugin marketplace add moulds-ai/claude-plugins
/plugin install moulds@moulds
```

## License

MIT. See the LICENSE file in this repository.
