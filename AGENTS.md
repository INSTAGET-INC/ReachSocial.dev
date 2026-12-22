# Maintaining ReachSocial client documentation

This public repository contains client docs and the installable skill. Keep
application code, private history, credentials and customer data out of it.

For each API addition, change or retirement, compare [public services](https://reachsocial.dev/v1/services)
and [OpenAPI](https://reachsocial.dev/openapi.json) with the following files.

- Update README coverage, setup links, and affected examples in [usage](docs/usage.md).
  Check prices and Free eligibility against [offers](https://reachsocial.dev/v1/billing/packs).
- Review [the skill](skills/reachsocial/SKILL.md) for input selection, consent,
  untrusted content and original-key recovery. Use the client's available tools.
  Preserve Free-only defaults. Never run paid examples as documentation tests.
- Coordinate with [the n8n maintainers](https://github.com/INSTAGET-INC/n8n-nodes-reachsocial).
  Compare operation IDs, parameters and workflow output fields. Verify versioned
  download links. Track npm availability and n8n review separately.
- When the skill changes, report the full published Git commit and
  `sha256sum skills/reachsocial/SKILL.md` for the website's pinned discovery
  index. Check [the index](https://reachsocial.dev/.well-known/agent-skills/index.json)
  after rollout. Hash the exact file bytes at its pinned URL.

Check Markdown links and the skill installation command. Include the related
release links or explain any differences in the change summary.
