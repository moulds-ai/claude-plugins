# Moulds for Claude Code

Your team built the agent. We keep it running.

Moulds is a hosted service: it runs a Python AI agent you already built, in production, on its own servers. This plugin's one skill tells Claude how to put your agent on Moulds from its own repository. Preparing and checking the agent on your machine needs no account. Deploying it needs an early-access account: ask for one at https://app.moulds.ai/waitlist; each request is approved by hand. Moulds is free during early access. Pricing will be announced before anything is charged. Ask Claude "put this agent into production", or type `/moulds:deploy`.

With no account you still get the list of the model providers and web addresses your code names, and proof that your agent answers in a container on your machine.

The skill uses the `moulds` command line, from PyPI, in four steps:

1. `moulds init` adds two files to your repository, `moulds_server.py` (about 1,000 lines of standard-library Python that serves your agent over HTTP) and a Dockerfile. It changes nothing else.
2. `moulds audit` reads your code and lists the model providers, web addresses and environment variables written in it. It runs nothing.
3. `moulds check` builds the agent from your last commit, starts it, calls it twice (once at /invoke, once as another agent would call it, by the A2A protocol) and stops it. The skill tells Claude to ask you first, naming the input and the environment variables it will pass.
4. `moulds deploy` sends it to Moulds and waits until it is live. The skill tells Claude to run it only after you say yes.

Your agent's keys: `moulds deploy` sends none of your keys. Once the first deploy has created the agent, add each key it reads on the agent's page in the Moulds dashboard, under Settings, Secrets. A key you add or change reaches the agent when you press Restart now there, at the next deploy, or with `moulds deploy --agent <name> --restart`. An agent that needs a key to start fails its first deploy: add the key, then deploy again.

## On Moulds

Every outbound call your agent makes goes through one proxy, and Moulds records every call and the cost of the OpenAI, Anthropic and Gemini model calls it prices. On the agent's page in the Moulds dashboard:

- Addresses: with none listed, every public address is allowed. Once you list addresses, Moulds refuses every address you have not allowed.
- Daily spend cap: there is none until you set one. The cap counts the OpenAI, Anthropic and Gemini model calls Moulds prices.
- Needs approval. A host that needs approval can be reached only while a run started by an approval is running. Moulds does not check what that run sends or how many calls it makes; the run's page lists every call it made to that host. For example, your agent drafts a post and returns it as an item waiting for approval; a person reads it on the Approvals page, may edit it, and approves it. Moulds then starts a new run of your agent with the approved post, which can reach the posting address you marked Needs approval.
- Remove this agent, at the end of Settings (owners only): type the agent's name and press Remove agent. Moulds stops and removes its container and deletes its secrets; its runs stay readable. It cannot be undone.

## What you need

- An agent written in Python: a LangGraph graph, a LangChain runnable, a CrewAI crew, or a function that takes a dict.
- Python 3.11 or newer, git, and Docker running on your machine.
- The `moulds` command: `uv tool install moulds`, or `pipx install moulds`. The skill tells Claude to offer to install it and to ask you first.

## What runs, and what is sent

The plugin is one skill: instructions Claude follows. It runs nothing by itself. Each command Claude runs for it goes through your Claude Code permission settings, as any other command does.

- `moulds init` and `moulds audit` read and write files in your repository and in `~/.moulds/audits` on your machine. They send nothing.
- `moulds check` runs `docker build`, which downloads the Python base image and the packages your agent lists, and then runs your agent twice on your machine, with the input you confirmed and the variables you named, or every variable in the file you named.
- `moulds login`, which you run yourself, checks your token with the Moulds API, saves it in `~/.moulds/credentials.json` on your machine and logs Docker in to the Moulds registry with it, so Docker keeps a copy too.
- `moulds deploy` sends your agent's container image to the Moulds registry and its version to the Moulds API, `https://api.moulds.ai`, with the token saved by `moulds login`. `moulds logs` reads your agent's logs from the same API.
- On Moulds, your agent runs in its own container on Moulds' servers, on AWS in us-east-1, with 1 CPU and 2 GB of memory by default. Callers reach it at `https://agents.moulds.ai/a/<your organisation>/<name>/invoke` with an API key made on the agent's page, under Settings, API keys.
- `moulds_server.py` adds a header, `X-Moulds-Run-Id`, with the run's id to the outbound calls your agent makes with httpx, requests, http.client (and so urllib.request, urllib3 and botocore) or aiohttp, so that Moulds can tie each call to its run.
- Moulds' proxy opens (decrypts) your agent's HTTPS calls, so that it can apply the allowlist and record each call: when the container starts, Moulds sends its calls through the proxy and has it trust Moulds' own root certificate. So Moulds' proxy can see those calls; what Moulds stores of them is the next item.
- Moulds stores, for each outbound call your agent makes, its time, address, method and path, the proxy's decision, status, duration and bytes each way, and for each model call its provider, model, tokens and cost, but not what the call sends or receives: no prompts, no completions. For each run of your agent, it stores the input it was given and the answer it returned, cut when large.

The skill tells Claude never to ask for your token or read it. You make it on your Profile page in the Moulds dashboard and paste it into `moulds login` in a terminal of your own.

## Install

In Claude Code:

```
/plugin marketplace add moulds-ai/claude-plugins
/plugin install moulds@moulds
```

## License

MIT. See the LICENSE file in this repository.

Moulds is made by Moulds AI Inc., https://moulds.ai.
