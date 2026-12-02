---
title: Linear Webhook Integration
keywords: "Linear webhook integration,Linear CDEvents,Linear issue events,cdviz-collector Linear"
description: |
  Collect Linear issue events (via webhooks), transform them to CDEvents.
  <ul>
  <li>Linear notifies a webhook when an issue is created, updated, or removed.</li>
  <li>cdviz-collector transforms these events to <code>ticket</code> CDEvents, and sends them to the database, listeners,...</li>
  </ul>
references:
  - title: Linear Webhooks documentation
    url: https://linear.app/developers/webhooks
  - title: Examples of CDEvents converted from Linear's events
    url: https://github.com/cdviz-dev/transformers-community/tree/main/linear_webhook/outputs
  - title: Linear GraphQL API Integration (polling, backfill)
    url: /docs/integrations/linear-graphql-api
---

<script setup>
import IntegrationCard from '../../../components/IntegrationCard.vue'
</script>

<IntegrationCard />

Only `Issue` webhooks are handled. Other types (`Comment`, `Project`, `Cycle`, ...) are ignored.

## Configuration

### Setting Up cdviz-collector

Configure `cdviz-collector.toml` to receive Linear webhook events:

```toml
[sources.linear_webhook]
enabled = true
transformer_refs = ["linear_webhook"]

[sources.linear_webhook.extractor]
type = "webhook"
id = "000-linear" # used as part of the webhook's url
headers_to_keep = []

[sources.linear_webhook.extractor.headers]
# linear signs with HMAC-SHA256, hex encoded, over the raw body, without prefix
# https://linear.app/developers/webhooks#securing-webhooks
"linear-signature" = { type = "signature", signature_encoding = "hex", signature_on = "body", token = "changeme" }

# Transformer from transformers-community repository
[remote.transformers-community]
type = "github://cdviz-dev/transformers-community"

[transformers]
linear_webhook = { type = "vrl", template_rfile = "transformers-community:///linear_webhook/to_v0_5.vrl" }
```

Replace `changeme` with the signing secret of the Linear webhook. For more details on remote transformers, see the [Transformers documentation](../cdviz-collector/transformers.md#using-remote-transformers).

### Setting Up the Linear Webhook

1. In Linear: **Settings > API > Webhooks > New webhook**.
2. **URL**: `https://your-collector-url/webhook/000-linear`
3. Select the **Issues** data change events.
4. Copy the signing secret into the collector config (the `token` of the `linear-signature` header).

To verify webhook reception before transformation:

```toml
[sources.linear_webhook]
transformer_refs = ["log", "discard_all"]  # Log payloads without processing
```

For webhook troubleshooting, see the [Webhook Extractor documentation](../cdviz-collector/sources/webhook.md#testing).

## Event Mapping

Event type detection is performed in VRL based on the `type` and `action` fields:

| Linear `type` / `action`                  | CDEvent Type     | Notes                                                |
| ----------------------------------------- | ---------------- | ---------------------------------------------------- |
| `Issue` / `create`                        | `ticket.created` |                                                      |
| `Issue` / `update`, state moved to closed | `ticket.closed`  | `updatedFrom.stateId` set and `state.type` is closed |
| `Issue` / `update`, other                 | `ticket.updated` | includes edits of an already closed issue            |
| `Issue` / `remove`, issue not closed      | `ticket.closed`  | `resolution = "withdrawn"`                           |
| `Issue` / `remove`, issue already closed  | _(skipped)_      | `ticket.closed` was emitted by the earlier `update`  |

A state is closed when `state.type` is `completed` or `canceled`.

### Ticket Fields

| CDEvent Field        | Linear Source                     | Notes                                                                                                 |
| -------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `subject.id`         | `data.url` without the title slug | `https://linear.app/<workspace>/issue/<identifier>`                                                   |
| `content.summary`    | `data.title`                      |                                                                                                       |
| `content.ticketType` | `"issue"`                         | Linear has no issue type                                                                              |
| `content.priority`   | `data.priorityLabel` (lowercased) | `no priority`, `urgent`, `high`, `medium`, `low`                                                      |
| `content.assignees`  | `[data.assigneeId]`               | empty when unassigned                                                                                 |
| `content.labels`     | `data.labels[].name`              |                                                                                                       |
| `content.milestone`  | `data.projectMilestone.name`      | or null                                                                                               |
| `content.resolution` | `data.state`                      | `completed` → `completed`; `canceled` named `Duplicate` → `duplicate`; other `canceled` → `withdrawn` |

`customData.linear` keeps the webhook envelope (`action`, `type`, `actor`, `updatedFrom`, ...) and the issue identity (`id`, `identifier`, `state`, `team`, `project`, `cycle`).

## Limits

- **Do not run with the [GraphQL API polling](./linear-graphql-api.md) at the same time**: both emit `ticket.created` and `ticket.closed` with different content and timestamps, so each step is stored twice. Use polling to backfill up to a date, then the webhook.
- **Team move**: `subject.id` uses the issue identifier (`ENG-123`). When an issue moves to another team, Linear gives it a new identifier, so later events have a new `subject.id`. `customData.linear.issue.id` stays stable.

The transformer source is [`linear_webhook/to_v0_5.vrl`](https://github.com/cdviz-dev/transformers-community/blob/main/linear_webhook/to_v0_5.vrl).
