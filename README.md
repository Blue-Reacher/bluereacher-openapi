# Blue Reacher OpenAPI: iMessage API with webhooks for AI agents

The public OpenAPI 3.1 spec for the iMessage API of [Blue Reacher](https://bluereacher.com), the iMessage platform for sales teams and AI agents. It describes every route an app or AI agent calls to send iMessage over a dedicated line, and the webhook events it receives when a contact replies.

- Browsable reference: https://blue-reacher.github.io/bluereacher-openapi/
- Full documentation: https://docs.bluereacher.com
- Canonical spec (always current): https://docs.bluereacher.com/openapi.json
- API base URL: `https://api.bluereacher.com/v1`

This repository mirrors the canonical spec so you can diff it, generate a client from it, or feed it to an AI agent. The version in `openapi.json` is stamped in `info.version`; the copy served from `docs.bluereacher.com` is the source of truth.

## Quickstart

Test keys start with `brk_test_`, live keys with `brk_live_`.

```bash
curl https://api.bluereacher.com/v1/messages \
  -H "Authorization: Bearer brk_test_your_key" \
  -H "Content-Type: application/json" \
  -d '{ "to": "+15551234567", "text": "Hey Sam, want me to send that quote over?" }'
```

## Webhook events

The spec's `webhooks` section lists the events Blue Reacher can post to your endpoint, so an agent hears about a reply without polling. They include `message.received`, `reaction.received`, `contact.created`, `contact.opted_out` and `contact.resubscribed`. The full list and payloads are in `openapi.json`.

## Generate a client

The spec is standard OpenAPI 3.1, so any generator works. For example:

```bash
npx @openapitools/openapi-generator-cli generate \
  -i https://docs.bluereacher.com/openapi.json \
  -g typescript-fetch -o ./bluereacher-client
```

## For AI agents

The API is also available as an MCP server at https://bluereacher.com/mcp, and an agent-readable index lives at https://bluereacher.com/llms.txt.

---

Blue Reacher is an independent product and is not affiliated with, endorsed by, or sponsored by Apple Inc. Apple and iMessage are trademarks of Apple Inc.
