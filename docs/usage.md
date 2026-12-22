# Using ReachSocial

Base URL: `https://reachsocial.dev`

## Start free

Open the [workspace](https://reachsocial.dev/app), enter your email, and paste
the verification code on the same page. Save the API key when it appears.
Your email-verified ReachSocial account gets 100 free successful calls once, shared across all 20 public APIs.
No wallet or card is required.

To let an agent set this up, give it the [agent guide](https://reachsocial.dev/agent.txt).
It needs HTTP tools and private credential storage. Never put keys in chat.

## Use n8n

1. Create a dedicated key in [Keys](https://reachsocial.dev/app#keys).
   Open **Scopes & limits**, clear all and select the operation below.
   Set a daily cap if needed. Both free and paid calls count toward the cap.
2. Download a [workflow JSON](https://github.com/INSTAGET-INC/n8n-nodes-reachsocial#workflows).
   In n8n choose **Import from File** and edit **Edit inputs**. Start with one item.
3. On the HTTP Request node select **Header Auth**. Save the name
   `Authorization` and value `Bearer YOUR_API_KEY` in an n8n credential.
   Keep secrets out of the workflow JSON.
4. Click **Execute Workflow** and download the CSV or Markdown file.
   Each successful request uses your free allowance. The templates stop
   before spending purchased credits.
5. If interrupted, retrieve the original key from **Generate request keys**.
   Use account recovery below before restarting. A new run creates new keys.

If you have installed the [ReachSocial node](https://github.com/INSTAGET-INC/n8n-nodes-reachsocial#installation),
enter only the key in **ReachSocial API**. Test with **Account → Get Balance**.
Leave **Allow Paid Credits** off. **Account → Recover Request** takes the
original key and retrieves the existing request.

### Choose a workflow and scope

| Import JSON | Key scope | Output |
| --- | --- | --- |
| [Instagram Competitor Tracker](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/instagram-competitor-tracker.json) | `instagram.profile` | Profiles sorted by follower count |
| [TikTok Viral Video Finder](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/tiktok-viral-video-finder.json) | `tiktok.feed` | Recent videos compared with the creator’s median |
| [Reddit Lead Finder](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/reddit-lead-finder.json) | `reddit.search` | Public discussions for manual review |
| [YouTube to SEO Blog Post](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/youtube-to-seo-blog-post.json) | `youtube.transcript` | Markdown draft with timestamped excerpts |
| [UGC Campaign Performance](https://raw.githubusercontent.com/INSTAGET-INC/n8n-nodes-reachsocial/main/workflows/ugc-campaign-performance.json) | `instagram.post` | Engagement metrics for Instagram posts and reels |

For the Instagram workflow, try one handle first. Check the CSV before adding
more. Each new observation needs a fresh request key. A repeat run can consume
another free call. Keep the original key for interrupted runs and use a
credential scoped to the same API for recovery. For a mixed batch, the key
must cover every operation in the batch.

When rotating a key, update the saved n8n credential before resuming scheduled
runs. Rotation preserves the key’s scopes, expiry and credit counters. Keep
the new secret out of workflow exports, code and screenshots.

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

Depending on its scopes, a key can access Instagram profiles, posts, feeds, highlights and comments, X profiles, posts and feeds, TikTok profiles, feeds, videos and comments, YouTube channels, feeds, videos and transcripts, Facebook profiles, and Reddit posts, search and comments.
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
