<a href="https://reachsocial.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <img src="assets/logo-light.svg" alt="ReachSocial" width="72" height="72">
  </picture>
</a>

# ReachSocial

[![Verified on n8n Cloud](https://img.shields.io/badge/n8n_Cloud-verified-cc4535)](https://reachsocial.dev/integrations/n8n)
[![Glama MCP connector](https://img.shields.io/badge/Glama-MCP%20connector-6D4AFF)](https://glama.ai/mcp/connectors/dev.reachsocial/reach-social-one-api-for-social-media-data)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-0f766e)](https://registry.modelcontextprotocol.io/?q=dev.reachsocial%2Fsocial-data)

**One API for social media data.**

Get public profiles, posts, feeds, transcripts, comments, and search results from Instagram, X, TikTok, YouTube, Facebook, Reddit, Bluesky, Pinterest, Threads, and Twitch.
Connect once and get JSON your app or AI agent can use.

**Verify your email for 100 free successful calls, once.** No card or wallet needed. Your email-verified ReachSocial account can access 87 public APIs using a scoped API key.

| Option | Price | Successful calls | Price per call | Discount vs Pay per Call |
|---|---:|---:|---:|---:|
| Starter | $10 | 2,500 | $0.004 | 60% |
| Growth | $50 | 15,000 | $0.00333 | 66% |
| Scale | $100 | 35,000 | $0.00286 | 71% |
| Pay per Call | $0.01 | 1 | $0.01 | — |

Prepaid packs accept card or native USDC on Base. Purchased credits never expire.
No subscriptions or automatic top-ups. Pay per Call uses keyless x402 on Base
at **0.01 USDC per successful call**, with no account or API key.

[**Start free**](https://reachsocial.dev/app?utm_source=github&utm_campaign=docs) | [Available APIs](https://reachsocial.dev/catalog) | [Pricing](https://reachsocial.dev/pricing) | [API docs](https://reachsocial.dev/docs/api)

### Install the Python SDK

Requires Python 3.12 or later. Install the [alpha release on PyPI](https://pypi.org/project/reachsocial-client/0.1.0a1/) in your virtual environment.

```sh
python -m pip install reachsocial-client==0.1.0a1
```

[Fetch a public profile and recover a request](docs/usage.md#python-sdk) · [Copy the Python example](https://reachsocial.dev/docs/api#python-sdk)

### Find a moment in a video

Use `tiktok.transcript` with a numeric video ID as text or `youtube.chapters` with an 11-character video ID. Use `start_ms` to link back to the original video. [Inputs and examples](docs/usage.md).

### Research and readership

[Explore 24 operations](docs/open-data.md) for research publications and audience trends. The live catalog determines availability.

### Automate with n8n

On n8n Cloud, select **+** on the canvas and search for **ReachSocial**. New actions may reach Cloud after npm. Install [n8n-nodes-reachsocial](https://www.npmjs.com/package/n8n-nodes-reachsocial) on self-hosted n8n or [download the workflow bundle](https://github.com/INSTAGET-INC/n8n-nodes-reachsocial/releases/download/v0.7.0/reachsocial-n8n-workflows.zip) for five examples using built-in nodes. [Setup and key scopes](docs/usage.md#use-n8n).

[Download 108 workflows for v0.7.0](https://github.com/INSTAGET-INC/n8n-nodes-reachsocial/releases/download/v0.7.0/ReachSocial-n8n-108.zip). The 24 research actions require node 0.7.0. For TikTok Transcript and YouTube Chapters, use REST or MCP until your installed node offers them.

### Use ReachSocial with an agent

Install the [ReachSocial skill](skills/reachsocial/SKILL.md) in a compatible agent:

```sh
npx skills add INSTAGET-INC/ReachSocial.dev --skill reachsocial
```

Then connect the server below. Try asking your agent to read five recent posts
from a public channel you choose, deduplicate them and return a source-linked
brief using free calls only.

### Connect an MCP client

Add `https://reachsocial.dev/mcp/` as a remote Streamable HTTP server.
Sign in through the client's OAuth flow and choose **Use Free calls only**.
API-key clients can use a scoped ReachSocial key in their protected
authentication settings. [Setup for Codex, Claude Code and Cursor](https://reachsocial.dev/docs/api#other-agents)

Wallet-based HTTP clients can discover the public Pay per Call routes through
the [x402 directory](https://reachsocial.dev/.well-known/x402) and read each
route's request format in [OpenAPI](https://reachsocial.dev/openapi.json).

### Give your HTTP agent the link

Copy this into your AI agent:

```text
Read https://reachsocial.dev/agent.txt and help me get public social data.
Check signup availability first. Reuse my existing access, or guide me through
email verification when available and save my API key securely without showing it.
Ask for my email only if needed, and ask which URL/data I need. Use Free credits only.
Briefly explain current credit packs and optional USDC pay-per-call access.
Get my approval before spending paid credits or USDC. Keep replies short,
preserve request keys for recovery, and keep secrets out of chat.
```

Email-first setup needs HTTP tools and private credential storage. Agents check
current signup availability and offers at `/v1/billing/packs`.
A compatible wallet/signer is needed only for keyless USDC payments.
REST and MCP support managed API keys; OAuth prepaid spending requires explicit consent.

[API tutorial](docs/usage.md) | [OpenAPI](https://reachsocial.dev/openapi.json) | [Documentation license](LICENSE)
