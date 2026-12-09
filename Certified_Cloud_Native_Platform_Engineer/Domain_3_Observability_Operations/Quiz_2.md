# Domain 3 — Quiz 2: Observability and Operations — Metrics, Traces and Delivery Performance

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 20%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Service-Wide p99 Latency Alert

The `checkout` service runs 12 pods. Each exposes a histogram `http_req_seconds` with the labels `service`, `pod`, `route` and `le`. The team needs an alert that fires when the p99 request latency of the whole service, computed over 5 minutes, exceeds 750 ms. It must produce a single alert for the service, not one per pod or route.

**Which PromQL expression implements this alert?**

- **A.** `histogram_quantile(0.99, sum by (le) (rate(http_req_seconds_bucket{service="checkout"}[5m]))) > 0.75`
- **B.** `histogram_quantile(0.99, sum by (le, pod) (rate(http_req_seconds_bucket{service="checkout"}[5m]))) > 0.75`
- **C.** `max by (service) (histogram_quantile(0.99, rate(http_req_seconds_bucket{service="checkout"}[5m]))) > 0.75`
- **D.** `sum(rate(http_req_seconds_sum{service="checkout"}[5m])) / sum(rate(http_req_seconds_count{service="checkout"}[5m])) > 0.75`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`histogram_quantile` must receive bucket rates aggregated across every dimension except `le`. `sum by (le)` merges all pods and routes into one service-wide distribution, so the 0.99 quantile is the true p99 of the service, and the comparison with 0.75 seconds yields a single alert series.

#### Distractor Analysis
- **Why B is incorrect**: Keeping `pod` in the aggregation computes one p99 per pod, which produces up to 12 separate alerts and can miss a service-wide regression that is spread evenly.
- **Why C is incorrect**: Without aggregation, a quantile is computed for every pod and route series, and `max` of those is not the service p99; one rarely used route can trigger the alert.
- **Why D is incorrect**: Sum divided by count is the mean latency, which can stay well below 750 ms while the slowest 1% of requests are far above it.
</details>

---

### Question 2: Exporting to Jaeger v2

The platform migrated to Jaeger v2, deployed as `jaeger-collector` in the `observability` namespace with its default OTLP ingestion. The gateway OpenTelemetry Collector, upgraded to a current release, now fails to start with `unknown type: "jaeger"` in its exporters section, because its configuration still uses the exporter that older pipelines used. Traces must reach Jaeger through its native ingestion protocol with a current collector release and without enabling extra receivers in Jaeger.

**Which exporter configuration meets these requirements?**

- **A.** Pin the gateway to an older collector release that still ships the `jaeger` exporter for now
- **B.** Use the `zipkin` exporter to port 9411 and enable a Zipkin receiver in the Jaeger v2 config
- **C.** Use the `otlp` exporter to `jaeger-collector.observability:4317`, which Jaeger v2 receives natively
- **D.** Use the `otlphttp` exporter to `jaeger-collector.observability:14268`, Jaeger's HTTP port

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Jaeger v2 is built on the OpenTelemetry Collector and ingests OTLP natively on the standard ports, 4317 for gRPC and 4318 for HTTP. The dedicated `jaeger` exporter was removed from collector distributions once Jaeger accepted OTLP, so the `otlp` exporter pointed at port 4317 is the supported path with no extra configuration on the Jaeger side.

#### Distractor Analysis
- **Why A is incorrect**: Pinning an old, unsupported collector release violates the requirement to run a current release and only postpones the migration.
- **Why B is incorrect**: It requires enabling an additional Zipkin receiver in Jaeger and converts spans through a non-native format.
- **Why D is incorrect**: Port 14268 is the legacy Jaeger Thrift-over-HTTP endpoint, not OTLP/HTTP, which listens on 4318.
</details>

---

### Question 3: Synthetic Checks of a Partner API

The platform team must check `https://api.partner.example/healthz` every 30 seconds from inside the cluster, alerting on non-200 responses and on TLS certificates that expire within 14 days. A Blackbox Exporter runs at `blackbox-exporter.monitoring:9115` with an `http_2xx` module. The checks must be declared with Prometheus Operator resources from `monitoring.coreos.com/v1`.

**Which resource implements the checks?**

- **A.** A ServiceMonitor that selects an `ExternalName` Service pointing at `api.partner.example`
- **B.** A PrometheusRule that evaluates `probe_success` for the partner URL every 30 seconds
- **C.** A ScrapeConfig that scrapes `https://api.partner.example/healthz` as a static target
- **D.** A `Probe` with `prober.url` set to the Blackbox Exporter, module `http_2xx` and the URL

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
The `Probe` resource is the Prometheus Operator's API for black-box monitoring. Prometheus calls the Blackbox Exporter's `/probe` endpoint with the module and the static target URL, and the exporter returns `probe_success`, `probe_http_status_code` and `probe_ssl_earliest_cert_expiry`, which PrometheusRules can alert on for failures and certificates expiring within 14 days.

#### Distractor Analysis
- **Why A is incorrect**: ExternalName Services have no endpoints, so the ServiceMonitor discovers no targets, and scraping the partner directly would not perform an HTTP probe.
- **Why B is incorrect**: Rules only evaluate metrics that already exist; nothing would generate `probe_success` for the partner URL.
- **Why C is incorrect**: ScrapeConfig is a `v1alpha1` resource, and scraping the health endpoint as if it served Prometheus metrics fails to parse and yields no certificate data.
</details>

---

### Question 4: Alertmanager Timing for an Orders Route

The `orders` route in Alertmanager uses `group_by: [alertname, namespace]`, `group_wait: 30s`, `group_interval: 5m` and `repeat_interval: 5m`. The team has two complaints. When another pod's alert joins a group that has already notified, the updated notification arrives up to 5 minutes later; they want it within 1 minute. Unresolved alerts are re-sent every 5 minutes; they want that every 4 hours.

**Which change addresses both complaints?**

- **A.** `group_interval: 1m` and `repeat_interval: 4h`
- **B.** `group_wait: 1m` and `repeat_interval: 4h`
- **C.** `group_interval: 4h` and `repeat_interval: 1m`
- **D.** `group_wait: 1m` and `group_interval: 4h`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`group_wait` only delays the first notification of a new group. `group_interval` is how long Alertmanager waits before notifying about new alerts added to a group that has already notified, so `1m` delivers updates within a minute. `repeat_interval` is how long it waits before re-sending a notification whose alerts have not changed, so `4h` meets the second request.

#### Distractor Analysis
- **Why B is incorrect**: `group_wait` affects only the first notification of a new group; updates to existing groups still wait 5 minutes.
- **Why C is incorrect**: The values are swapped: updates would wait 4 hours, and repeats would effectively be limited by the 4-hour group interval instead of happening every 4 hours as intended.
- **Why D is incorrect**: Updates to existing groups would wait 4 hours, and the 5-minute repeat interval is left unchanged.
</details>

---

### Question 5: Traces Breaking at a Legacy Service

Services instrumented through the OpenTelemetry Operator use the default propagators, `tracecontext` and `baggage`. They call a legacy `inventory` service instrumented with a Zipkin library that only reads and writes multi-header B3 context (`X-B3-TraceId`, `X-B3-SpanId`, `X-B3-Sampled`). Every request that passes through `inventory` starts a new trace. The legacy service cannot be changed.

**Which change stitches these traces together?**

- **A.** Set `OTEL_TRACES_SAMPLER=parentbased_always_on` so the services honour the sampling decision of parents
- **B.** Set `OTEL_PROPAGATORS=tracecontext,baggage,b3multi` on the OpenTelemetry-instrumented services
- **C.** Set `OTEL_PROPAGATORS=tracecontext,baggage,b3` on the OpenTelemetry-instrumented services
- **D.** Enable the `zipkin` receiver on the gateway collector so spans from `inventory` are also ingested

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Context propagation happens in request headers, so both sides must speak a common format. Adding the `b3multi` propagator makes the OpenTelemetry SDKs inject and extract the multi-header `X-B3-*` format in addition to W3C `traceparent`, so `inventory` continues the incoming trace and the next service picks up the context it forwards. The same list can be set in the `Instrumentation` resource's `propagators` field.

#### Distractor Analysis
- **Why A is incorrect**: A sampler decides whether spans are recorded; it cannot read headers that the SDK never extracts.
- **Why C is incorrect**: `b3` is the single-header B3 format (the `b3` header), which a library that only uses `X-B3-*` headers does not read.
- **Why D is incorrect**: Ingesting spans from `inventory` in the collector does not fix in-band context propagation, so the spans still belong to separate traces.
</details>

---

### Question 6: Measuring Lead Time for Changes

For one change to `cart-api`, the platform recorded these timestamps: the pull request was opened on Monday and merged to `main` on Wednesday at 10:00 (T0); CI finished build and tests and pushed the image at T0+12m; the GitOps update was merged at T0+20m; Argo CD started the production sync at T0+25m; and the canary completed with the Rollout `Healthy` in production at T0+95m.

**Which interval should be reported as this change's lead time under the DORA definition?**

- **A.** From opening the pull request on Monday to merging it, which measures the code review stage
- **B.** From the merge at T0 to the image push at T0+12m, which measures the build stage of CI
- **C.** From the change's commit to it running successfully in production at T0+95m, end to end
- **D.** From the sync start at T0+25m to the Rollout turning `Healthy` at T0+95m in production

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
DORA defines lead time for changes as the time it takes a committed change to be running successfully in production. The measurement therefore spans the whole delivery path, including CI, the GitOps promotion and the progressive rollout, and ends only when the canary finishes with the Rollout `Healthy`.

#### Distractor Analysis
- **Why A is incorrect**: Review time is a useful diagnostic, but it ends before any build or deployment happens.
- **Why B is incorrect**: Build time is only one stage of the pipeline; the change is not yet in production.
- **Why D is incorrect**: Deployment duration excludes CI and the GitOps promotion, so it understates the delivery lead time.
</details>

---

### Question 7: Counting Real Production Deployments

To report deployment frequency, the team tried `increase(argocd_app_sync_total{phase="Succeeded", dest_server="https://prod.example:6443"}[7d])`, but the numbers are inflated by self-heal syncs, manual re-syncs of the same revision and hook re-runs. They need exactly one event per new Git revision that becomes `Healthy` in production, delivered by webhook to an internal DORA service.

**Which approach provides this?**

- **A.** Keep the PromQL query but divide it by the number of Applications to average out repeated syncs
- **B.** An Argo CD Notifications trigger such as `on-deployed`, using `oncePer` on the synced revision
- **C.** Count increases of `kube_deployment_status_observed_generation` for each production Deployment
- **D.** Count merge commits on `main` in the GitOps repository through the Git provider's API each week

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The catalog trigger `on-deployed` fires when a sync operation has `Succeeded` and the application is `Healthy`, and its `oncePer: app.status.operationState.syncResult.revision` deduplicates by revision, so self-heal syncs and re-syncs of the same commit do not fire again. Its template can post to a webhook service, giving the DORA service one event per revision that reached production.

#### Distractor Analysis
- **Why A is incorrect**: Averaging does not remove duplicate syncs; it only produces a different, still inflated number.
- **Why C is incorrect**: `metadata.generation` changes on any spec change, including scaling by an HPA and restarts, so it counts far more than deployments.
- **Why D is incorrect**: A merge is not a successful production deployment; merges can fail to deploy or touch other environments.
</details>

---

### Question 8: Latency Spikes on a Quiet Node

The `pricing` pods show p99 latency spikes every few minutes. Their containers have a CPU request of 500m and a limit of 1 core, the node's CPU utilisation sits around 35%, and `rate(container_cpu_usage_seconds_total[5m])` for the pods averages about 0.4 cores. Engineers suspect a noisy node, while the platform team suspects the CPU limit.

**Which query provides direct evidence that the CPU limit is causing the latency?**

- **A.** `rate(container_cpu_usage_seconds_total{pod=~"pricing-.*"}[5m])` compared with the 1-core limit
- **B.** `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))` for the hosting nodes
- **C.** `increase(kube_pod_container_status_restarts_total{pod=~"pricing-.*"}[1h])` for the pods
- **D.** `rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m])`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
CPU limits are enforced by CFS quota in 100 ms periods. A multi-threaded service can exhaust its quota in a short burst and then be paused for the rest of the period, which shows up as latency even when the average usage is low. The ratio of throttled periods to total periods (filtered to the `pricing` containers) measures exactly that; a high ratio supports raising or removing the CPU limit.

#### Distractor Analysis
- **Why A is incorrect**: A five-minute average of 0.4 cores hides the sub-second bursts that hit the quota, so it suggests there is plenty of headroom.
- **Why B is incorrect**: Node utilisation shows the node is not saturated, but it says nothing about per-container quota enforcement.
- **Why C is incorrect**: Restarts indicate crashes or OOMKills, not throttling; the pods are running but slow.
</details>

---

### Question 9: Scrapes Failing After a Default-Deny Policy

The `billing` namespace adopted a default-deny ingress NetworkPolicy. Since then, its Prometheus targets show `up == 0` with the error `context deadline exceeded`, even though the application pods are healthy and serve user traffic through the ingress gateway, which has its own allow rule. Prometheus runs in namespace `monitoring`, and the pods expose metrics on TCP port 9102.

**Which change restores the scrapes while keeping the namespace default-deny?**

- **A.** Raise `scrapeTimeout` on the ServiceMonitor to `30s` so slow responses from `billing` can finish
- **B.** Add an egress NetworkPolicy in `billing` that lets its pods send traffic to `monitoring`
- **C.** Add an ingress NetworkPolicy in `billing` allowing TCP 9102 from Prometheus pods in `monitoring`
- **D.** Switch the ServiceMonitor to `scheme: https` so scrapes use the mesh's mTLS-protected connections

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A scrape is an inbound connection to the `billing` pods. Under default-deny ingress, the CNI drops the connection attempts, so Prometheus waits until its deadline expires. An ingress rule that selects the application pods and allows TCP 9102 from pods in the namespace with label `kubernetes.io/metadata.name: monitoring` (narrowed further with a pod selector for Prometheus) restores scraping while everything else stays denied.

#### Distractor Analysis
- **Why A is incorrect**: The packets are dropped, not slow; a longer timeout only delays the same failure.
- **Why B is incorrect**: The blocked direction is ingress to `billing`; replies to an allowed inbound connection do not need an egress rule.
- **Why D is incorrect**: NetworkPolicy filters at layers 3 and 4, so changing the scrape scheme does not get past dropped connections.
</details>

---

### Question 10: Team Dashboards That Never Appear

Grafana runs in the `monitoring` namespace from its Helm chart with the dashboard sidecar enabled, looking for ConfigMaps labelled `grafana_dashboard: "1"`. Teams ship dashboards as labelled ConfigMaps through GitOps in their own namespaces. Dashboards stored in `monitoring` load, but none from the team namespaces appear, and the sidecar logs show that it only watches `monitoring`.

**Which change makes the team dashboards load while keeping them in Git?**

- **A.** Add the label `grafana_dashboard: "1"` to the team namespaces so the sidecar includes their ConfigMaps
- **B.** Set `sidecar.dashboards.searchNamespace: ALL` in the chart values, with cluster-wide read RBAC
- **C.** Set `sidecar.dashboards.folderAnnotation` so each team's dashboards land in a separate folder
- **D.** Enable `allowUiUpdates` on the dashboard provider so teams can import their JSON through the UI

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The sidecar selects ConfigMaps by label, but only in the namespaces listed in `searchNamespace`, which defaults to Grafana's own namespace. Setting it to `ALL` (or to a list of team namespaces) with the chart's cluster-wide RBAC lets the sidecar watch every namespace and write matching dashboards into Grafana's provisioning directory, so GitOps-managed ConfigMaps keep working.

#### Distractor Analysis
- **Why A is incorrect**: The sidecar matches labels on ConfigMaps, not on namespaces, and it still would not look outside `monitoring`.
- **Why C is incorrect**: Folder placement only matters for dashboards the sidecar has already found.
- **Why D is incorrect**: UI imports bypass Git and are overwritten or lost, which breaks the GitOps requirement.
</details>

---
