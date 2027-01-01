# Using ReachSocial

Base URL: `https://reachsocial.dev`

## Start free

Open the [workspace](https://reachsocial.dev/app), enter your email, and paste
the verification code on the same page. Save the API key when it appears.
Your email-verified ReachSocial account gets 100 free successful calls once, shared across all 87 public APIs.
No wallet or card is required.

To let an agent set this up, give it the [agent guide](https://reachsocial.dev/agent.txt).
It needs HTTP tools and private credential storage. Never put keys in chat.

## Python SDK

Requires Python 3.12 or later. Install the [alpha release on PyPI](https://pypi.org/project/reachsocial-client/0.1.0a1/) in your virtual environment.

```sh
python -m pip install reachsocial-client==0.1.0a1
```

[Create an API key](https://reachsocial.dev/app#keys) with Instagram Profile access.
Set it privately as `REACHSOCIAL_API_KEY` and run the example in a private folder.
Each successful lookup uses one free call. The SDK blocks paid credits by default.

```python
import os
from pathlib import Path

import reachsocial_client as rs

client = rs.ReachSocial(
    os.environ["REACHSOCIAL_API_KEY"]
)
base = "https://www.instagram.com"
url = f"{base}/instagram/"
key = client.new_key()
path = Path("profile.key")
with path.open("x") as saved:
    saved.write(key)

result = client.execute(
    "instagram.profile",
    {"url": url},
    key=key,
)
print(result["status"])
```

If the request times out or remains pending, run this in the same folder with the original API key to recover the result at no extra cost.

```python
import os
from pathlib import Path

import reachsocial_client as rs

client = rs.ReachSocial(
    os.environ["REACHSOCIAL_API_KEY"]
)
key = Path("profile.key").read_text()
result = client.recover(key)
print(result["status"])
```

Keep `profile.key` private and out of version control. The example stops if the file already exists.
Use a different filename for a new request and keep each key with its original input.

## Use n8n

[Create a scoped key](https://reachsocial.dev/app#keys) for the APIs you need.

- **Community node** — On n8n Cloud, search for **ReachSocial** on the canvas. Ask an admin to enable **Verified Community Nodes** if needed. In self-hosted n8n, install [`n8n-nodes-reachsocial`](https://www.npmjs.com/package/n8n-nodes-reachsocial). Paste the key alone into **ReachSocial API** and test **Account → Get Balance**. Paid credits are off by default.
- **Built-in workflows** — Import a JSON file below. In **Header Auth**, set `Authorization` to `Bearer YOUR_API_KEY`. Edit the inputs and run. These templates use free calls only.

[See the 24 metadata operations and their inputs](open-data.md). Check live availability before creating a key.

### Choose a workflow and scope

| Import JSON | Key scope | Output |
| --- | --- | --- |
| [Instagram Competitor Tracker](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/instagram-competitor-tracker.json) | `instagram.profile` | Profiles sorted by follower count |
| [TikTok Viral Video Finder](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/tiktok-viral-video-finder.json) | `tiktok.feed` | Recent videos compared with the creator’s median |
| [Reddit Lead Finder](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/reddit-lead-finder.json) | `reddit.search` | Public discussions for manual review |
| [YouTube to SEO Blog Post](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/youtube-to-seo-blog-post.json) | `youtube.transcript` | Markdown draft with timestamped excerpts |
| [UGC Campaign Performance](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/ugc-campaign-performance.json) | `instagram.post` | Engagement metrics for Instagram posts and reels |

Keep keys in n8n credentials. If interrupted, use **Account → Recover Request**
or [account recovery](#recover-results) with the original request key from **Generate request keys**.
Restarting creates new keys. For batches, the API key must cover every operation.

## Use your API key

Discover APIs and inputs with `GET /v1/services` and `GET /v1/services/{service_id}`.
Use `Authorization: Bearer YOUR_API_KEY` in your client's protected settings.
For curl, the examples use an owner-only config file containing that header:

```text
header = "Authorization: Bearer YOUR_API_KEY"
```

Keep the file private and replace the path below. Generate and save a random
request key before each new task:

```bash
REACHSOCIAL_REQUEST_KEY="$(python3 -c 'import uuid; print(uuid.uuid4())')"

curl --config /path/to/private/reachsocial-curl.conf \
  https://reachsocial.dev/v1/account/execute/instagram.profile \
  -H 'Content-Type: application/json' \
  -H 'X-Maximum-Credits: 0' \
  -H "Idempotency-Key: $REACHSOCIAL_REQUEST_KEY" \
  --data '{"url":"https://www.instagram.com/nasa/"}'
```

`X-Maximum-Credits: 0` allows Free calls and stops before spending purchased
credits. After approving paid usage, set it to `1` for a single request.
One successful call uses one credit, including a cache hit or a bounded feed.
Invalid inputs, definite failures, and recovery consume no additional credit.

Check the key's scopes against the [live catalog](https://reachsocial.dev/v1/services). Existing keys retain their previous scopes. Choose the additional operations when creating a new key.

The following operations return one page in `data.items`. Use the exact input names below and send IDs as strings. If capacity runs out, wait for availability before making a new request. Recover any previous paid request with its original key.

| Operation | Required fields |
| --- | --- |
| `bluesky.feed` | `handle` |
| `bluesky.profile` | `handle` |
| `bluesky.trending` | None. Send `{}` |
| `bluesky.user_search` | `query` |
| `instagram.location` | `id` |
| `instagram.reels_audio` | `id` |
| `pinterest.pin` | `id` |
| `pinterest.profile` | `handle` |
| `pinterest.user_boards` | `handle` |
| `reddit.comment_search` | `query` |
| `reddit.popular` | None. Send `{}` |
| `reddit.subreddit_comments` | `community` |
| `reddit.subreddit_feed` | `community` |
| `reddit.subreddit_rules` | `community` |
| `reddit.subreddit_search` | `query` |
| `reddit.subreddit` | `community` |
| `reddit.user_comments` | `handle` |
| `reddit.user_posts` | `handle` |
| `threads.feed` | `handle` |
| `threads.media` | `handle` without @ |
| `threads.post` | `handle`, `code` |
| `threads.profile` | `handle` |
| `threads.search` | `query` |
| `tiktok.transcript` | `id` (numeric video ID as text) |
| `tiktok.collections` | `id` (numeric user ID) |
| `tiktok.comment_replies` | `id` (video ID), `comment` (parent comment ID) |
| `tiktok.hashtag_search` | `query` |
| `tiktok.search` | `query` |
| `tiktok.trending_hashtags` | `country` |
| `tiktok.trending_videos` | `country` (two uppercase letters, e.g. `JP`) |
| `tiktok.user_search` | `query` |
| `twitch.clips` | `handle` |
| `twitch.games` | None. Send `{}` |
| `twitch.profile` | `handle` |
| `twitch.team` | `slug` |
| `twitch.videos` | `handle` |
| `youtube.chapters` | `video` (11-character video ID) |
| `youtube.channel_search` | `channel`, `query` |
| `youtube.comments` | `video` |
| `youtube.hashtag` | `tag` |
| `youtube.playlists` | `channel` |
| `youtube.search` | `query` |
| `youtube.suggestions` | `query` |

Supply a public handle without `@` for Reddit and Twitch. Twitch profiles include a numeric ID as a string. The display name may be null. Twitch clips return the public clip slug in `platform_id`. For TikTok, use `tiktok.search` to find videos and `tiktok.user_search` to find accounts.

For `youtube.playlists`, supply a channel ID beginning with `UC`. Read each playlist ID from `data.items[].platform_id` and its title from `data.items[].title`.

For Threads posts, take the handle and code from the same post URL.
Instagram Reels by Audio returns references to Reels. It does not deliver audio.

Private and on-hold services are excluded. Manage key scopes, limits, rotation,
and revocation in the workspace.

## Credit packs and batches

Buy Starter ($10 for 2,500 calls, $0.004/call), Growth ($50 for 15,000,
about $0.00333/call, 66% off), or Scale ($100 for 35,000, about $0.00286/call, 71% off)
inside the workspace. Discounts are compared with Pay per Call at $0.01/call.
Packs accept card or native USDC on Base. Card payments are
processed by InstaGet. Purchased credit never expires; no automatic top-ups.
Anonymous USDC packs save a private spending/recovery capability before payment
and work across APIs without signup.

Mixed batches support 1–1,000 items within a 1 MiB request. Quote with
`POST /v1/batches/quote`, submit with `POST /v1/batches`, then poll progress,
paginate results or download NDJSON. Set `maximum_credits=0` for Free-only batches.
Direct keyless USDC batches cost 0.01 USDC per item with one quoted payment.
Cancellation stops undispatched items and preserves reusable unused value.
See [typed batch contracts](https://reachsocial.dev/openapi.json).

## Keyless USDC calls

An x402-compatible client and wallet can pay **0.01 native USDC on Base** per call,
without an account or API key. Save a different request key for each new task:

```bash
REACHSOCIAL_REQUEST_KEY="$(python3 -c 'import uuid; print(uuid.uuid4())')"

curl -i https://reachsocial.dev/v1/services/instagram.profile/execute \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $REACHSOCIAL_REQUEST_KEY" \
  --data '{"input":{"url":"https://www.instagram.com/nasa/"}}'
```

This unsigned request does not pay. When available, the service returns HTTP
402 with a `PAYMENT-REQUIRED` header. Your x402 client checks the service, exact
amount, recipient, network, and token before authorizing payment, then resends
the unchanged input and key with its payment proof. Keep wallet secrets private.

## Recover results

Account-key calls use `POST /v1/account/requests/recover`, authenticated with the
same API key and original `Idempotency-Key`. Batches use `POST /v1/batches/recover`.
For keyless single calls, use `POST /v1/payments/recover/{service_id}` with the
original key and unchanged `{"input":{...}}` body.

Recovery never starts another payment. Keep original keys and anonymous credit
capabilities private. If settlement or dispatch is uncertain, recover the
original task or contact support before authorizing another payment.
Results are retained for 30 days; unused credit outlives result expiry.

Results contain provider-accessible public metadata and source media links.
Cache windows vary; data is not guaranteed real-time and media URLs can expire.
X feeds are not guaranteed chronological. ReachSocial does not host media files.

[Full API docs](https://reachsocial.dev/docs/api) | [Support](https://reachsocial.dev/contact)
