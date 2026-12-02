---
title: Google Cloud Build Integration
keywords: "Google Cloud Build CDEvents,Cloud Build Pub/Sub,Cloud Build pipeline events,cdviz-collector GCP"
description: |
  Collect Google Cloud Build build notifications (via a Pub/Sub push subscription), transform them to CDEvents.
  <ul>
  <li>Cloud Build publishes every status change of a build to the <code>cloud-builds</code> Pub/Sub topic.</li>
  <li>cdviz-collector transforms these updates to <code>pipelineRun</code> CDEvents, and sends them to the database, listeners,...</li>
  <li>Without a Pub/Sub push endpoint, poll the Cloud Build REST API instead.</li>
  </ul>
references:
  - title: Cloud Build build notifications
    url: https://cloud.google.com/build/docs/subscribe-build-notifications
  - title: Cloud Build Build resource reference
    url: https://cloud.google.com/build/docs/api/reference/rest/v1/projects.builds#Build
  - title: Pub/Sub push subscription authentication
    url: https://cloud.google.com/pubsub/docs/authenticate-push-subscriptions
  - title: Source code of the REST API (polling) transformer
    url: https://github.com/cdviz-dev/transformers-community/tree/main/gcp_cloudbuild_rest_api
---

<script setup>
import IntegrationCard from '../../../components/IntegrationCard.vue'
</script>

<IntegrationCard />

## How It Works

Cloud Build publishes every update of a `Build` resource to the built-in Pub/Sub topic `cloud-builds`, in the project where the build runs. A push subscription on that topic sends each update as an HTTPS `POST` with the standard Pub/Sub push envelope. The cdviz-collector [`webhook`](../cdviz-collector/sources/webhook.md) source accepts this envelope as is: you need no Pub/Sub client.

The transformer decodes `message.data` and maps the `status` of the build to `pipelineRun` events:

| `Build.status`                                                            | CDEvents emitted                                |
| ------------------------------------------------------------------------- | ----------------------------------------------- |
| `QUEUED`                                                                  | `pipelineRun.queued`                            |
| `WORKING`                                                                 | `pipelineRun.queued` + `pipelineRun.started`    |
| `SUCCESS`, `FAILURE`, `INTERNAL_ERROR`, `TIMEOUT`, `CANCELLED`, `EXPIRED` | `pipelineRun.queued` + `.started` + `.finished` |

A build usually triggers several deliveries. Each delivery rebuilds the lifecycle so far from its `Build` snapshot, with a stable timestamp per phase. So repeated deliveries produce identical events, which the database deduplicates.

## Configuration

### Setting Up cdviz-collector

```toml
[sources.gcp_cloudbuild_webhook]
enabled = true
transformer_refs = ["gcp_cloudbuild_webhook"]

[sources.gcp_cloudbuild_webhook.extractor]
type = "webhook"
id = "000-gcp-cloudbuild" # used as part of the webhook's url

[remote.transformers-community]
type = "github://cdviz-dev/transformers-community"

[transformers]
gcp_cloudbuild_webhook = { type = "vrl", template_rfile = "transformers-community:///gcp_cloudbuild_webhook/to_v0_5.vrl" }
```

For more details on remote transformers, see the [Transformers documentation](../cdviz-collector/transformers.md#using-remote-transformers).

### Setting Up Google Cloud

1. Enable Cloud Build in the project. The first build creates the `cloud-builds` topic.
2. Create a push subscription on `cloud-builds`, with the endpoint `https://your-collector-url/webhook/000-gcp-cloudbuild`.
3. If the collector endpoint is behind IAM (for example Cloud Run ingress), allow the Pub/Sub service agent to call it. See [push subscription authentication](https://cloud.google.com/pubsub/docs/authenticate-push-subscriptions).

## Poll the Cloud Build REST API

Use polling to backfill past builds, or when Pub/Sub cannot reach the collector. The [`gcp_cloudbuild_rest_api`](https://github.com/cdviz-dev/transformers-community/tree/main/gcp_cloudbuild_rest_api) transformer reads the responses of [`builds.list`](https://cloud.google.com/build/docs/api/reference/rest/v1/projects.builds/list). A finished build emits `pipelineRun.queued`, `.started` and `.finished`, each with its own timestamp, so polling the same build again produces identical events.

```toml
[sources.gcp_cloudbuild_rest_builds]
enabled = true
transformer_refs = ["gcp_cloudbuild_rest_builds"]

[sources.gcp_cloudbuild_rest_builds.extractor]
type              = "http_polling"
polling_interval  = "5m"
parser            = "json"
driver_vrl = """
project = "myproject"
reqs = []
if .response == null {
  ts_after = to_string(.metadata.ts_after) ?? ""
  filter_expr = if ts_after != "" { "create_time>\\"" + ts_after + "\\"" } else { "" }
  reqs = [{ "url": "https://cloudbuild.googleapis.com/v1/projects/" + project + "/builds", "query": {"pageSize": "100", "filter": filter_expr}, "route": "both" }]
} else {
  next_token = to_string(.response.body.nextPageToken) ?? ""
  if next_token != "" {
    reqs = [{ "url": string!(.request.url), "query": {"pageSize": "100", "pageToken": next_token}, "route": "both" }]
  }
}
.requests = reqs
"""

[sources.gcp_cloudbuild_rest_builds.extractor.headers]
authorization = { type = "secret", value_file = "/secrets/gcp_token", prefix = "Bearer " }

[transformers]
gcp_cloudbuild_rest_builds = { type = "vrl", template_rfile = "transformers-community:///gcp_cloudbuild_rest_api/builds_to_v0_5.vrl" }
```

Set `project` to your Google Cloud project. The polling identity needs `cloudbuild.builds.list` on the project (role `roles/cloudbuild.builds.viewer` or broader).

> [!WARNING] Access token refresh
> The `http_polling` source has no built-in Google OAuth2 or service account token refresh. Keep `/secrets/gcp_token` filled with a valid access token from an external process, for example a cron job or a sidecar that runs `gcloud auth print-access-token > /secrets/gcp_token`.

See the [HTTP Polling Source reference](../cdviz-collector/sources/http_polling.md) for `ts_after`, `ts_before_limit` and the other options.
