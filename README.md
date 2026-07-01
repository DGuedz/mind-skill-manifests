# MIND Skill Manifests

This repo is the fork target for MIND Protocol's marketplace ([mindprotocol.xyz](https://mindprotocol.xyz)).

When you buy a skill on the MIND marketplace and pay with your wallet, you can
either download the skill's manifest directly, or connect GitHub to fork this
repo and get a personalized copy pushed into `skills/<skillId>/manifest.json`
in your own fork — watermarked with your wallet address and payment
transaction signature (`_provenance` field).

## What's in here

Each `skills/<skillId>/manifest.json` is a descriptive agent-card — pricing,
capabilities, endpoints. It does **not** contain the skill's executable logic
or any credentials. The real skill runs server-side at
`api.mindprotocol.xyz`, gated behind real on-chain payment verification.

## Using a manifest in your own project

Drop `skills/<skillId>/manifest.json` into your project (e.g. as a Claude
Code / A2A agent-card reference), or add MIND as an MCP server:

```json
{ "mcpServers": { "mind": { "url": "https://api.mindprotocol.xyz/mcp" } } }
```

See [mindprotocol.xyz](https://mindprotocol.xyz) for the marketplace and
[the dashboard "How to implement" panel](https://mindprotocol.xyz/dashboard)
for per-skill call examples.
