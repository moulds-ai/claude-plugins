# Moulds for Claude Code and Codex

Your team built the agent. We keep it running.

Moulds is a hosted service: it runs a Python AI agent you already built (LangGraph, LangChain, CrewAI or a plain function) in production, on its own servers, and puts every call it makes through one proxy with an allowlist, a daily spend cap and approvals. This plugin's skill tells Claude Code or Codex how to put your agent on Moulds.

With no account you get the model providers and web addresses your code names, and proof that your agent answers in a container on your machine. Deploying it needs an early-access account: ask for one at https://app.moulds.ai/waitlist; each request is approved by hand. Moulds is free during early access. Pricing will be announced before anything is charged.

To start with Claude Code, in a terminal, in your agent's folder:

    claude plugin install moulds --marketplace moulds-ai/claude-plugins && claude "Put this agent into production"

It needs Claude Code 2.1.292 or later (`claude update`). Already in Claude Code? Run `/plugin marketplace add moulds-ai/claude-plugins` and `/plugin install moulds@moulds`, then ask Claude "put this agent into production" or type `/moulds:deploy`.

To start with Codex:

    codex plugin marketplace add moulds-ai/claude-plugins && codex plugin add moulds@moulds && codex "Put this agent into production"

It needs Codex 0.131.0 or later (`codex update`). Codex finds a new plugin when it starts, so leave a session that is open. With its default settings Codex runs commands in a sandbox and asks before one leaves it: allow the `uv`, `moulds` and `docker` commands, because the sandbox has no Docker and no network, and may write only into your agent's folder: `uv tool install moulds` and the report of `moulds audit` go elsewhere.

To only see what your code names, end the line with `claude "Audit this agent with Moulds"` or `codex "Audit this agent with Moulds"`, or ask for that in an open session: your assistant lists the model providers and web addresses in it and the keys it reads, runs nothing of yours and sends nothing to Moulds.

For a deploy you need Python 3.11 or newer, git and Docker running; for an audit, no Docker and no commit. Your assistant offers to install the `moulds` command: `uv tool install moulds`, or `pipx install moulds`.

## What runs, and what is sent

The plugin runs nothing itself: your assistant asks before it installs `moulds`, runs your agent or deploys it, never asks for your token, and works within the permissions you gave Claude Code or Codex.

| Command | Reads | Writes | Sends |
|---|---|---|---|
| `moulds init` | your repository | `moulds_server.py`, `Dockerfile`, a report in `~/.moulds/audits` | nothing |
| `moulds audit` | your code; runs nothing | a report in `~/.moulds/audits` | nothing |
| `moulds check` | your last commit; the variables you named, or every variable in the file you named | a local image | downloads the base image and your packages, then runs your agent twice (once at /invoke, once as another agent would call it, by the A2A protocol) on your machine |
| `moulds login` (you run it, in your own terminal) | the token you make on your Profile page | `~/.moulds/credentials.json`, a copy in Docker | the token to the Moulds API and registry |
| `moulds deploy` | your last commit, the saved token | nothing | the image to the Moulds registry, its version to `https://api.moulds.ai`; waits until live |
| `moulds logs` | the saved token | nothing | a request for your agent's logs to the Moulds API |
| `moulds credits` | the saved token | nothing | a request for your organisation's credits and use to the Moulds API |

Moulds stores each outbound call's time, address, method, path, proxy decision, status, duration and size; each model call's provider, model, tokens and cost; and each run's input and answer, cut when large. It stores no body of an outbound or model call: no prompts, no completions.

## Good to know

**Your keys.** `moulds deploy` sends none of your keys. Once the first deploy has created the agent, add them on its page under Settings, Secrets; each reaches it when you press Restart now as you save it, deploy a new commit, or run `moulds deploy --agent <name> --restart`. An agent that needs a key to start fails its first deploy: add the key, then run `moulds deploy --agent <name> --restart`.

**The key Moulds provides.** Where Moulds provides an Anthropic key for your organisation, an agent whose image `moulds init` made, with no model provider key among its secrets, uses it, and its calls to Anthropic are paid from your organisation's credits. Calls that carry the agent's own key cost no credits. There, the agent's Settings show a Model key card that says which key it uses. The Credits page and `moulds credits` show what is left and what each agent used.

**Defaults.** Addresses: with none listed, every public address is allowed; once you list addresses, Moulds refuses every address that is not on the list. Daily limit (the daily spend cap): there is none until you set one. It counts the OpenAI, Anthropic and Gemini model calls Moulds prices.

**Approvals.** A host that needs approval can be reached only while a run started by an approval is running. Moulds does not check what that run sends or how many calls it makes; the run's page lists every call it made to that host. For example, your agent returns a drafted post; a person may edit it and approves it on the Approvals page. Moulds then starts a new run with that post, which can reach the posting address you marked Needs approval.

**How Moulds sees the calls.** The proxy opens (decrypts) your agent's HTTPS calls to apply the allowlist and record them: the container starts set to use it and to trust Moulds' root certificate. `moulds_server.py` (about 1,000 lines of standard-library Python that serves your agent) adds an `X-Moulds-Run-Id` header to calls made with httpx, requests, http.client (so urllib.request, urllib3, botocore) or aiohttp, to tie each call to its run.

**Where it runs.** In its own container, on AWS in us-east-1, with 1 CPU and 2 GB of memory by default. Callers use `https://agents.moulds.ai/a/<your organisation>/<name>/invoke` with an API key made under Settings, API keys.

**Removing an agent.** At the end of its Settings (owners only), type the agent's name as it appears in its address and press Remove agent. Moulds removes its container and secrets; its runs stay readable. This cannot be undone.

**Docs.** https://moulds.ai/docs: the quickstart, how agents run and their limits, the controls, calling an agent, and a page each for LangGraph, LangChain, CrewAI and a plain Python function.

**Who makes it.** Moulds AI Inc., https://moulds.ai. MIT licence: see LICENSE.
