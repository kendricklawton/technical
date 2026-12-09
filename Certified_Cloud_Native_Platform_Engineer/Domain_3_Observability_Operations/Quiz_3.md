# Domain 3 — Quiz 3: Observability and Operations — Incident Diagnosis and Operational Efficiency

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 20%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Finding Pods Evicted Under Memory Pressure

Nodes in the production pool ran into memory pressure overnight. The morning stand-up wants a dashboard panel that lists pods in namespace `production` that the kubelet evicted (they remain as `Failed` pods), so that their owners can right-size memory requests. kube-state-metrics v2 is installed, and the panel will use the namespace variable of the dashboard.

**Which metric selects exactly the evicted pods?**

- **A.** `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1`
- **B.** `kube_node_status_condition{condition="MemoryPressure", status="true"} == 1`
- **C.** `kube_pod_status_reason{reason="Evicted", namespace="production"} == 1`
- **D.** `kube_pod_status_phase{phase="Failed", namespace="production"} == 1`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When the kubelet evicts a pod under node pressure, it sets the pod's status reason to `Evicted` and its phase to `Failed`. kube-state-metrics exposes the reason as `kube_pod_status_reason`, so filtering on `reason="Evicted"` returns exactly the evicted pods with their names and namespaces.

#### Distractor Analysis
- **Why A is incorrect**: `OOMKilled` means a container exceeded its own memory limit and was killed by the kernel; that is not a kubelet eviction, and the pod is usually restarted in place.
- **Why B is incorrect**: It identifies nodes under memory pressure, not the pods that were evicted from them.
- **Why D is incorrect**: `Failed` also covers pods whose containers exited with errors under `restartPolicy: Never`, such as failed Jobs, so it is not specific to evictions.
</details>

---

### Question 2: The Wrong Service Name on Every Span

Traces from the `orders-api` canary appear in Jaeger under the service `orders-api-canary` instead of `orders-api`, which splits the service's dashboards. The canary pod template sets `OTEL_RESOURCE_ATTRIBUTES=service.name=orders-api,deployment.environment.name=prod` and also `OTEL_SERVICE_NAME=orders-api-canary`, which an older template added. All spans must report `service.name=orders-api` and keep the environment attribute.

**Which change achieves this?**

- **A.** Move `service.name=orders-api` to the end of `OTEL_RESOURCE_ATTRIBUTES` so the last value wins
- **B.** Remove `OTEL_SERVICE_NAME` from the canary template, or set it to `orders-api` there instead
- **C.** Add a collector `resource` processor that uses `insert` to set `service.name` to `orders-api`
- **D.** Order the container `env` list so `OTEL_RESOURCE_ATTRIBUTES` comes after `OTEL_SERVICE_NAME`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The OpenTelemetry specification gives `OTEL_SERVICE_NAME` precedence over a `service.name` entry in `OTEL_RESOURCE_ATTRIBUTES`. As long as the canary template sets `OTEL_SERVICE_NAME=orders-api-canary`, every SDK reports that name. Removing it (or setting it to `orders-api`) lets the resource attributes apply, and `deployment.environment.name` is unaffected.

#### Distractor Analysis
- **Why A is incorrect**: The position inside `OTEL_RESOURCE_ATTRIBUTES` does not matter, because `OTEL_SERVICE_NAME` still overrides `service.name`.
- **Why C is incorrect**: The `insert` action only adds an attribute that is missing; `service.name` is already present, so nothing changes. Rewriting it in the collector would also hide the misconfiguration.
- **Why D is incorrect**: The order of environment variables in the pod spec has no effect on the specification's precedence rule.
</details>

---

### Question 3: Collecting Kubelet Statistics Efficiently

The platform wants per-pod CPU, memory, network and filesystem statistics from every node's kubelet in its OpenTelemetry pipeline, using the `kubeletstats` receiver. Each kubelet must be scraped exactly once, no collector may call kubelets on other nodes, and coverage must grow automatically as nodes join the cluster.

**Which collector deployment meets these requirements?**

- **A.** `daemonset` mode, with `kubeletstats` calling `https://${env:K8S_NODE_NAME}:10250` from the Downward API
- **B.** `deployment` mode with 3 replicas, each running `kubeletstats` against every node it can discover
- **C.** `statefulset` mode, with the Target Allocator spreading the kubelet endpoints across the replicas
- **D.** `sidecar` mode in every pod, so each workload reports its own kubelet statistics to the gateway

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
A DaemonSet runs exactly one collector per node and scales with the node count. Injecting the node name through the Downward API (`spec.nodeName` into `K8S_NODE_NAME`) and pointing `kubeletstats` at `https://${env:K8S_NODE_NAME}:10250` with `auth_type: serviceAccount` makes each collector scrape only its local kubelet, so there is no duplication and no cross-node traffic.

#### Distractor Analysis
- **Why B is incorrect**: Every replica would scrape every kubelet, tripling the data and sending traffic across nodes.
- **Why C is incorrect**: The Target Allocator distributes Prometheus receiver scrape targets; it does not shard the `kubeletstats` receiver, and its replicas would still reach kubelets on other nodes.
- **Why D is incorrect**: One collector per pod means many collectors per node scraping the same kubelet, with large overhead and duplicated data.
</details>

---

### Question 4: Showing Production Deployments on Each Commit

The platform runs Flux. Leadership wants to compute lead time from GitHub data: every commit in the application configuration repository should show in GitHub when it was successfully applied to production. The Kustomization `apps-prod` reconciles from the GitRepository `apps`, which points at that GitHub repository. The team does not want to run a custom webhook receiver.

**Which notification-controller configuration meets this requirement?**

- **A.** A `Receiver` of type `github`, so GitHub push events trigger an immediate reconcile of `apps-prod`
- **B.** A `Provider` of type `generic` posting `apps-prod` events to an internal service that stores them
- **C.** A `Provider` of type `slack` with an `Alert` for `apps-prod`, so deployments appear in a channel
- **D.** A `Provider` of type `github` with an `Alert` for `apps-prod` at `eventSeverity: info` (commit status)

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
With a `github` Provider (`notification.toolkit.fluxcd.io/v1beta3`) whose address is the repository URL and a token in `secretRef`, an `Alert` with `eventSources` for `apps-prod` makes notification-controller set a commit status on the exact revision that Kustomization applied, including success. Each commit in GitHub then shows when it reached production, and lead time can be read from GitHub data without any custom service.

#### Distractor Analysis
- **Why A is incorrect**: A Receiver handles inbound webhooks to trigger reconciliation; it reports nothing back to GitHub.
- **Why B is incorrect**: It needs a custom service to receive and store the events, which the team does not want to run.
- **Why C is incorrect**: Chat messages are not attached to commits in GitHub, so lead time would have to be reconstructed by hand.
</details>

---

### Question 5: A 30-Day SLO Panel That Times Out

An SLO dashboard panel runs `sum(rate(http_requests_total{service="checkout",code=~"5.."}[30d])) / sum(rate(http_requests_total{service="checkout"}[30d]))` across 220 pods. It times out after 2 minutes and loads Prometheus heavily on every refresh. The panel must load quickly and stay accurate at 5-minute resolution, without reducing retention or scrape frequency.

**Which change meets these requirements?**

- **A.** Raise the query timeout to 10 minutes and the dashboard refresh interval to 15 minutes
- **B.** Lower Prometheus retention to 15 days so less raw data is read for the 30-day panel query
- **C.** Record `sum by (service, code) (rate(http_requests_total[5m]))` and query the recorded series
- **D.** Raise the ServiceMonitor `interval` to 5 minutes so fewer samples are stored for every series

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A PrometheusRule recording rule evaluates the expensive aggregation every evaluation interval and stores a handful of pre-aggregated series per service and status code. The panel then averages those series over 30 days (for example with `avg_over_time` on the recorded series), reading thousands of samples instead of raw counters from 220 pods, so it loads quickly with 5-minute accuracy.

#### Distractor Analysis
- **Why A is incorrect**: The query stays just as heavy; a longer timeout only lets it consume resources for longer.
- **Why B is incorrect**: It reduces retention, which the requirement forbids, and the panel could no longer cover 30 days.
- **Why D is incorrect**: It reduces scrape frequency, which the requirement forbids, and degrades every other query on these metrics.
</details>

---

### Question 6: How Long Until the Error Budget Runs Out

The `search` service has an SLO of 99.95% successful requests over a 30-day window, with steady traffic of 1.2 million requests per day (36 million per window). On day 10 of the window, 12,000 requests have failed. A bad release now makes 0.5% of all requests fail, and baseline failures are negligible by comparison.

**If nothing is fixed, how long until the window's error budget is exhausted?**

- **A.** About 1 day: 6,000 of the 18,000-request budget remain, and failures now accrue at 6,000 per day
- **B.** About 10 days: 6,000 of the 18,000-request budget remain, and failures now accrue at 600 per day
- **C.** About 28 days: 168,000 of a 180,000-request budget remain, and failures accrue at 6,000 per day
- **D.** Already exhausted: the 12,000 failures exceed a daily budget of 600 failed requests per day

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The error budget is 0.05% of 36 million requests, or 18,000 failed requests per window. With 12,000 already used, 6,000 remain. At 0.5% of 1.2 million requests per day, the release causes 6,000 failures per day, so the remaining budget is gone in about one day, which is why it should be rolled back now.

#### Distractor Analysis
- **Why B is incorrect**: It uses 0.05% instead of 0.5% for the new failure rate, underestimating the burn tenfold.
- **Why C is incorrect**: It treats the SLO as 99.5% (a 0.5% budget), inflating the budget tenfold.
- **Why D is incorrect**: The budget applies to the whole 30-day window, not to each day, so it is not yet exhausted.
</details>

---

### Question 7: Inspecting a Hung Distroless Process

A `payments-gateway` pod running a distroless image (no shell, no `tar`) intermittently hangs. On-call needs to inspect the running process in this exact pod, including its open sockets and `/proc` entries, without restarting it and without changing the Deployment in Git.

**Which command meets these requirements?**

- **A.** `kubectl exec -it payments-gateway-7d9f -- sh` to open a shell inside the running container
- **B.** `kubectl debug payments-gateway-7d9f -it --copy-to=pg-debug --image=busybox` to debug a copy
- **C.** `kubectl cp payments-gateway-7d9f:/proc/1/status ./status` to pull the process details locally
- **D.** `kubectl debug -it payments-gateway-7d9f --image=busybox --target=gateway` to debug in place

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`kubectl debug` with `--image` adds an ephemeral container to the existing pod through the `ephemeralcontainers` subresource, so the pod is not restarted and the Deployment is unchanged. `--target=gateway` places the debug container in the process namespace of the `gateway` container, so tools in the busybox image can inspect the hung process's `/proc` entries and sockets.

#### Distractor Analysis
- **Why A is incorrect**: A distroless image contains no shell, so `exec` fails.
- **Why B is incorrect**: `--copy-to` creates a new pod; the copy does not contain the hung process that needs to be inspected.
- **Why C is incorrect**: `kubectl cp` relies on `tar` inside the container, which the distroless image does not include.
</details>

---

### Question 8: Deriving RED Metrics from Traces

The gateway collector already receives all traces. The platform wants request rate, error count and duration histograms per service and span name, derived from those traces inside the collector and exported through a metrics pipeline to Prometheus, without any application changes.

**Which collector wiring is valid?**

- **A.** Declare `spanmetrics` under `processors` and add it to the processor list of the traces pipeline
- **B.** Declare `spanmetrics` under `connectors`, as an exporter in `traces` and a receiver in `metrics`
- **C.** Declare `spanmetrics` under `connectors`, as a receiver in `traces` and an exporter in `metrics`
- **D.** Declare `servicegraph` under `connectors` and wire it into the traces and metrics pipelines

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
A connector joins two pipelines: it acts as an exporter at the end of one pipeline and as a receiver at the start of another. Listing `spanmetrics` in the `exporters` of the traces pipeline and in the `receivers` of the metrics pipeline lets it consume spans and emit calls and duration histograms keyed by service and span name, which the metrics pipeline then exports.

#### Distractor Analysis
- **Why A is incorrect**: Span metrics are produced by a connector; the old span metrics processor was removed, so a `processors` entry is rejected by current collector releases.
- **Why C is incorrect**: The direction is reversed: the connector must consume from the traces pipeline and feed the metrics pipeline.
- **Why D is incorrect**: `servicegraph` produces metrics about calls between pairs of services, not request, error and duration metrics per service and span name.
</details>

---

### Question 9: A Flapping Error-Rate Alert

The rule `CheckoutHighErrorRate` uses `expr: checkout:error_ratio:rate5m > 0.05` with no `for` clause. During incidents the ratio oscillates around 5%, and on-call receives about 30 firing and resolved notifications per hour. The team still wants a page within 2 minutes of the first breach, but no resolve-and-refire churn while an incident is ongoing.

**Which change meets both requirements?**

- **A.** Add `keep_firing_for: 15m` so the alert stays firing for 15 minutes after the condition clears
- **B.** Add `for: 15m` so the condition must hold for 15 minutes before the alert starts firing at all
- **C.** Raise `repeat_interval` to `4h` on the route so fewer repeated notifications are sent per group
- **D.** Lower the rule group's evaluation interval to `5s` so the alert tracks the error ratio closely

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`keep_firing_for` keeps an alert in the firing state for the given duration after its expression stops returning results. The first breach still pages immediately, and short dips below 5% no longer resolve the alert, so the fire-and-resolve churn disappears. The alert resolves only after the condition has stayed clear for 15 minutes.

#### Distractor Analysis
- **Why B is incorrect**: `for: 15m` delays the first page by 15 minutes, which breaks the 2-minute requirement.
- **Why C is incorrect**: `repeat_interval` controls re-sending of unchanged firing alerts; every resolve and new firing is a state change that is still notified.
- **Why D is incorrect**: Evaluating more often makes the alert follow the oscillation even more closely, which increases the flapping.
</details>

---

### Question 10: 503 Errors the Destination Never Sees

Users see intermittent HTTP 503 errors when `checkout` calls `payments` in an Istio mesh. A dashboard built on `istio_requests_total{reporter="destination", destination_workload="payments", response_code="503"}` shows almost nothing. The team suspects that the client-side proxy generates the 503s (no healthy upstream, outlier ejection or connection failures) before requests ever reach the `payments` sidecar.

**Which query confirms or refutes this suspicion?**

- **A.** `istio_requests_total` with `reporter="destination"`, `source_workload="checkout"` and code 503
- **B.** `envoy_cluster_upstream_rq_total` scraped from the `payments` sidecar's statistics endpoint
- **C.** A new application metric in `payments`, added with OpenTelemetry, that counts 503 responses
- **D.** `istio_requests_total` with `reporter="source"`, `destination_workload="payments"` and code 503

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Istio records each request at both ends: `reporter="source"` comes from the client-side proxy and `reporter="destination"` from the server-side proxy. A 503 that the `checkout` sidecar returns because no healthy upstream was available never reaches `payments`, so only the source-reported series contains it. The `response_flags` label (for example `UH` or `UO`) then shows why the proxy returned the error.

#### Distractor Analysis
- **Why A is incorrect**: Filtering by source workload does not change who reported the data; destination-reported series still miss requests that never arrived.
- **Why B is incorrect**: The `payments` sidecar never saw these requests, so its statistics cannot contain them.
- **Why C is incorrect**: The application never receives the failed requests, so it would count nothing, and the change requires a code release.
</details>

---
