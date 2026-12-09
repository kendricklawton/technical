# Domain 3 — Quiz 1: Observability and Operations — Telemetry Pipelines and Alerting

**Exam:** Certified Cloud Native Platform Engineer (CNPE)
**Domain weight:** 20%
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Collector OOMKills During Traffic Spikes

A gateway collector is managed by the OpenTelemetry Operator with a 2Gi memory limit:

```yaml
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: gateway
  namespace: observability
spec:
  mode: deployment
  config:
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
    processors:
      batch:
        send_batch_size: 8192
      memory_limiter:
        check_interval: 1s
        limit_percentage: 80
        spike_limit_percentage: 25
    exporters:
      otlp:
        endpoint: jaeger-collector.observability:4317
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [batch, memory_limiter]
          exporters: [otlp]
```

During traffic spikes the pod is OOMKilled. The team wants the collector to refuse incoming data under memory pressure, so that SDKs back off and retry, instead of being killed.

**Which change achieves this?**

- **A.** Move `batch` to the front and raise `send_batch_size` so data leaves the collector in fewer, larger requests
- **B.** Keep the processor order and set `GOMEMLIMIT` to `1600MiB` on the collector container's environment
- **C.** Keep the processor order and add a second `memory_limiter` at the end of the pipeline, before export
- **D.** Put `memory_limiter` first in the `processors` list of the pipeline, ahead of the `batch` processor

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
`memory_limiter` must be the first processor in a pipeline. When usage crosses the soft limit (limit minus spike), it refuses new data, so the OTLP receiver returns a retryable error and SDKs or agents back off and retry; at the hard limit it also forces garbage collection. Placed after `batch`, the data has already been accepted and buffered, so the limiter cannot protect the process.

#### Distractor Analysis
- **Why A is incorrect**: Larger batches hold more data in memory at once, and nothing refuses data under pressure, so spikes still exhaust memory.
- **Why B is incorrect**: `GOMEMLIMIT` only makes the Go garbage collector work harder near the limit; it never rejects incoming data, so a sustained spike still ends in an OOMKill. It complements `memory_limiter` but does not replace it.
- **Why C is incorrect**: By the time data reaches the end of the pipeline it is already accepted and buffered by `batch`; a limiter there cannot apply backpressure at ingest.
</details>

---

### Question 2: A ServiceMonitor That Prometheus Ignores

The platform's `Prometheus` resource in namespace `monitoring` contains:

```yaml
spec:
  serviceMonitorSelector:
    matchLabels:
      release: platform-prom
  serviceMonitorNamespaceSelector:
    matchLabels:
      monitoring: enabled
```

The payments team created a ServiceMonitor in namespace `payments` with the label `release: platform-prom`; it selects Service `payments-api` on port name `metrics`, and the Service really exposes a port named `metrics`. The Prometheus targets page shows nothing for `payments`, and Prometheus logs no errors. The `payments` namespace carries only the labels `kubernetes.io/metadata.name: payments` and `team: payments`; the `monitoring` namespace has no extra labels either. The operator's ClusterRole already grants cluster-wide discovery.

**Which change makes Prometheus discover the `payments-api` targets?**

- **A.** Label the `payments` namespace with `monitoring: enabled` so its ServiceMonitors are selected
- **B.** Rename the Service port from `metrics` to `http-metrics` to match the Prometheus default name
- **C.** Move the ServiceMonitor into the `monitoring` namespace next to the `Prometheus` resource
- **D.** Grant the Prometheus ServiceAccount `list` on EndpointSlices in `payments` with a RoleBinding

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
The Prometheus Operator selects a ServiceMonitor only when both selectors match: its labels must match `serviceMonitorSelector`, and its namespace's labels must match `serviceMonitorNamespaceSelector`. The ServiceMonitor label is correct, but `payments` lacks `monitoring: enabled`, so the operator never adds it to the generated scrape configuration, which is why there are no targets and no errors.

#### Distractor Analysis
- **Why B is incorrect**: There is no required port name; the ServiceMonitor already references `metrics`, which matches the Service.
- **Why C is incorrect**: The `monitoring` namespace lacks the label as well, so a ServiceMonitor there would also be ignored, and it would additionally need a `namespaceSelector` to find a Service in `payments`.
- **Why D is incorrect**: Discovery permissions already exist cluster-wide, and missing RBAC would show up as errors, not as a configuration that silently omits the target.
</details>

---

### Question 3: A Fast-Burn Page for a 99.9% SLO

The `checkout` service has an SLO of 99.9% successful requests over 30 days. Recording rules already provide the error ratio over several windows, for example `slo:sli_error:ratio_rate5m`, `slo:sli_error:ratio_rate30m` and `slo:sli_error:ratio_rate1h` (label matchers omitted below). The team wants a page that fires when 2% of the monthly error budget is being consumed within one hour, and that stops firing within minutes once an error spike ends.

**Which alert expression implements this?**

- **A.** `slo:sli_error:ratio_rate1h > (14.4 * 0.001)` on its own, evaluated with `for: 5m`
- **B.** `slo:sli_error:ratio_rate1h > (14.4 * 0.999) and slo:sli_error:ratio_rate5m > (14.4 * 0.999)`
- **C.** `slo:sli_error:ratio_rate1h > (14.4 * 0.001) and slo:sli_error:ratio_rate5m > (14.4 * 0.001)`
- **D.** `slo:sli_error:ratio_rate1h > (6 * 0.001) and slo:sli_error:ratio_rate30m > (6 * 0.001)`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
A 30-day window has 720 hours, so consuming 2% of the budget in one hour is a burn rate of 0.02 × 720 = 14.4. With an error budget of 1 − 0.999 = 0.001, the error-ratio threshold is 14.4 × 0.001 = 0.0144. Requiring both the 1-hour window and a short 5-minute window above the threshold keeps the alert precise, and because the 5-minute ratio drops quickly after a spike, the alert resets within minutes.

#### Distractor Analysis
- **Why A is incorrect**: Without a short window, the 1-hour ratio stays above the threshold for up to an hour after the spike ends, so the page keeps firing long after recovery.
- **Why B is incorrect**: It multiplies by the SLO target instead of the error budget, producing a threshold above 1 that an error ratio can never exceed, so the alert never fires.
- **Why D is incorrect**: A burn rate of 6 sustained for one hour consumes only about 0.8% of the budget, so it pages on a much slower burn than the requested 2% per hour.
</details>

---

### Question 4: Auto-Instrumentation That Never Happens

The OpenTelemetry Operator is installed, and an `Instrumentation` resource named `java-auto` exists in namespace `orders`, configured to export OTLP to the gateway collector. The `orders-api` Deployment runs on Java 21, and its image and Dockerfile cannot change. An engineer added `instrumentation.opentelemetry.io/inject-java: "true"` to the Deployment's `metadata.annotations` and restarted it, but no traces appear and the new pods have no injected init container.

**Which change enables auto-instrumentation?**

- **A.** Add `sidecar.opentelemetry.io/inject: "true"` so a Collector sidecar runs next to each orders pod
- **B.** Move the annotation to the Deployment's `spec.template.metadata.annotations` and roll the pods
- **C.** Change the annotation to `instrumentation.opentelemetry.io/inject-sdk: "true"` on the Deployment
- **D.** Add `OTEL_EXPORTER_OTLP_ENDPOINT` to the container so the JVM starts exporting spans on its own

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
The operator's mutating webhook acts on Pod creation and reads the injection annotation from the Pod (or its namespace). Annotations on the Deployment object itself are not copied to pods, so the webhook never saw the request. With the annotation in the pod template, new pods get an init container that copies the Java agent into a shared volume and a `JAVA_TOOL_OPTIONS` setting that loads it, configured from `java-auto`.

#### Distractor Analysis
- **Why A is incorrect**: The sidecar annotation injects an OpenTelemetry Collector container, not the Java agent, so the JVM still produces no spans.
- **Why C is incorrect**: `inject-sdk` only injects `OTEL_*` configuration for applications that already embed the SDK, and placing it on the Deployment metadata has the same problem as before.
- **Why D is incorrect**: An exporter endpoint configures where telemetry goes, but without an agent or SDK the JVM produces no telemetry to export.
</details>

---

### Question 5: An Alert Storm from a Single Failed Node

When a node becomes `NotReady`, on-call receives `KubeNodeNotReady` plus dozens of `KubePodNotReady` and `KubeContainerWaiting` alerts for pods on that node. Every alert carries a `node` label. The team wants pod-level alerts for that node suppressed while the node alert is firing, while pod-level alerts for all other nodes must still be delivered.

**Which Alertmanager configuration achieves this?**

- **A.** Route all alerts with `group_by: [node]` and `group_wait: 10m` so pod alerts wait behind the node alert
- **B.** An inhibit rule with source `alertname="KubeNodeNotReady"`, targets matching the pod alerts, and `equal: [node]`
- **C.** An inhibit rule with the same source and target matchers but no `equal` list, muting the pod alerts
- **D.** A first route for `KubeNodeNotReady` with `continue: false`, so later routes never see the pod alerts

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
An inhibit rule mutes target alerts while a matching source alert is firing, but only when the labels listed in `equal` have identical values on both. With `source_matchers: [alertname="KubeNodeNotReady"]`, `target_matchers: [alertname=~"KubePodNotReady|KubeContainerWaiting"]` and `equal: [node]`, only pod alerts on the failed node are suppressed, and pod alerts on healthy nodes still page.

#### Distractor Analysis
- **Why A is incorrect**: Grouping bundles alerts into fewer notifications but suppresses nothing, and a 10-minute `group_wait` delays every first notification, including genuine pod failures.
- **Why C is incorrect**: Without `equal`, any `NotReady` node mutes pod alerts on every node in the cluster, hiding unrelated failures.
- **Why D is incorrect**: `continue` only controls whether the same alert keeps matching sibling routes; it has no effect on different alerts such as the pod alerts.
</details>

---

### Question 6: Logs Without Kubernetes Context

The platform collects container logs with the OpenTelemetry Collector using the `filelog` receiver on `/var/log/pods/*/*/*.log`. To correlate logs with traces in the backend, every log record must carry `k8s.namespace.name`, `k8s.pod.name` and `k8s.deployment.name`, along with selected pod labels.

**Which collector mode and processor combination provides this?**

- **A.** A `deployment`-mode collector with 3 replicas running `filelog` and the `resourcedetection` processor
- **B.** A `daemonset`-mode collector running `filelog` and `resourcedetection` with the `env` detector
- **C.** A `sidecar`-mode collector in every pod running `filelog` against the application's stdout stream
- **D.** A `daemonset`-mode collector running `filelog` and the `k8sattributes` processor with pod-read RBAC

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Container logs are written to files on each node, so a DaemonSet collector with a hostPath mount can read them all. The `k8sattributes` processor looks up the pod that produced each record through the Kubernetes API (which needs `get`, `list` and `watch` on pods, namespaces and ReplicaSets) and adds namespace, pod, Deployment and label attributes that match the resource attributes on the traces.

#### Distractor Analysis
- **Why A is incorrect**: A Deployment's pods only see log files on the nodes where they run, and `resourcedetection` describes the host or cloud environment, not the pod that emitted a log line.
- **Why B is incorrect**: The `env` detector reads `OTEL_RESOURCE_ATTRIBUTES` of the collector process itself, so every record would carry the collector's attributes, not the source pod's.
- **Why C is incorrect**: A sidecar cannot read another container's stdout, which the container runtime writes to node log files, and injecting it into every pod adds cost and churn.
</details>

---

### Question 7: Cardinality Explosion from a New Histogram

A developer released a histogram `checkout_latency_seconds` with the labels `user_id` and `cart_id`. Within an hour, Prometheus head series grew from 1.2 million to 9 million and memory is near its limit. The application cannot be redeployed until next week. Relief is needed now through the ServiceMonitor, without failing the target's scrapes and without introducing duplicate-sample ingestion errors.

**Which ServiceMonitor change provides immediate relief within these constraints?**

- **A.** A `metricRelabelings` rule with `action: drop` on `__name__` matching `checkout_latency_seconds_.*`
- **B.** A `metricRelabelings` rule with `action: labeldrop` and `regex: user_id|cart_id` for that target
- **C.** A `relabelings` rule with `action: drop` on `__name__` matching `checkout_latency_seconds_.*`
- **D.** A `sampleLimit: 50000` on the ServiceMonitor so the target cannot ingest the exploding series

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
`metricRelabelings` run on every scraped sample before ingestion, so dropping by `__name__` discards the histogram's `_bucket`, `_sum` and `_count` series while all other metrics from the target are ingested normally. Head series stop growing immediately, and the histogram can be reintroduced once the application drops the unbounded labels.

#### Distractor Analysis
- **Why B is incorrect**: Removing the two labels collapses many series into identical label sets within the same scrape, so Prometheus rejects them as duplicate samples and the remaining data is wrong.
- **Why C is incorrect**: `relabelings` act on targets before the scrape, when no metric names exist yet, so the rule cannot drop the histogram.
- **Why D is incorrect**: Exceeding `sampleLimit` fails the whole scrape, so every metric from the target is lost and `up` drops to 0.
</details>

---

### Question 8: Incomplete Traces from Tail Sampling

A gateway of 6 collector replicas behind a regular Kubernetes Service receives OTLP from every application, and each replica runs the `tail_sampling` processor (contrib distribution image) with policies to keep traces with an `ERROR` status, traces slower than 2 seconds, and a 5% probabilistic sample of the rest. Error traces in Jaeger frequently miss spans, and parts of the same trace receive different sampling decisions.

**Which change keeps every error and slow trace complete while still sampling 5% of the rest?**

- **A.** Increase `decision_wait` from 10s to 60s so each replica waits longer for the rest of the spans
- **B.** Replace tail sampling with 5% head sampling in each application's SDK through a ratio sampler
- **C.** Add a first tier whose `loadbalancing` exporter routes by `traceID` to the sampling replicas
- **D.** Enable `sessionAffinity: ClientIP` on the gateway Service so each client sticks to one replica

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Tail sampling needs every span of a trace in the same collector. A first tier using the `loadbalancing` exporter with `routing_key: traceID` and a Kubernetes or DNS resolver for a headless Service hashes each trace ID onto one sampling replica, so each sampling replica sees complete traces and applies its policies consistently.

#### Distractor Analysis
- **Why A is incorrect**: Spans of the same trace still land on different replicas through the Service; waiting longer does not bring them together and only increases memory use.
- **Why B is incorrect**: Head sampling decides at the start of a trace, before errors or latency are known, so most error and slow traces are discarded.
- **Why D is incorrect**: A trace spans many services, which are different clients, so its spans still arrive at different replicas.
</details>

---

### Question 9: Calculating Change Failure Rate

In November, the `payments` service had 40 deployments to production. Six of them degraded the service and needed remediation: three rollbacks, two hotfixes and one feature flag being turned off. Two further production incidents were caused by a cloud provider outage unrelated to any deployment. Separately, 4 deployments to staging failed their automated tests and never reached production.

**What is the change failure rate for November under the DORA definition?**

- **A.** 15%, because 6 of the 40 production deployments caused a failure that needed remediation
- **B.** 20%, because 8 of the 40 production deployments coincided with an incident during the month
- **C.** 23%, because 10 of the 44 staging and production deployments failed during the month
- **D.** 14%, because 6 failures are divided by all 44 deployments, including the failed staging ones

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
DORA defines change failure rate as the percentage of deployments to production that cause a failure requiring remediation, such as a rollback, hotfix or flag change. Here that is 6 out of 40 production deployments, or 15%. Incidents not caused by a deployment do not count, and neither do changes that failed before reaching production.

#### Distractor Analysis
- **Why B is incorrect**: The two provider-outage incidents were not caused by deployments, so counting them inflates the rate.
- **Why C is incorrect**: Staging failures never reached production, so they belong to neither the numerator nor the denominator.
- **Why D is incorrect**: The denominator must contain only production deployments; adding the staging attempts dilutes the rate.
</details>

---

### Question 10: Restoring Service Without Breaking GitOps

At 14:05, commit `7c1e2f9` changed the `orders` ConfigMap, reducing the database connection pool from 20 to 2. Argo CD, with automated sync and self-heal, applied it and the pods restarted. p99 latency is now 8 seconds and the error budget is burning 30 times faster than allowed. On-call must restore service quickly, keep Git as the source of truth, and keep automated sync with self-heal enabled.

**Which action meets all three requirements?**

- **A.** Run `argocd app rollback orders <history-id>` to redeploy the last healthy sync from the history
- **B.** Fix the ConfigMap with `kubectl edit` and restart the pods with `kubectl rollout restart deploy/orders`
- **C.** Disable automated sync, roll back in the UI, then re-enable automated sync once the incident ends
- **D.** Run `git revert 7c1e2f9`, push to `main`, and trigger an immediate refresh and sync of the Application

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Reverting the commit restores the known-good configuration in Git, which remains the source of truth, and the revert itself is an auditable record of the remediation. A webhook or a manual refresh makes Argo CD sync the reverted revision immediately, with automated sync and self-heal untouched, and the pods roll back to the working pool size.

#### Distractor Analysis
- **Why A is incorrect**: Argo CD refuses to roll back an Application that has automated sync enabled, and Git would still contain the bad commit.
- **Why B is incorrect**: Self-heal detects the live edit as drift from Git and re-applies the broken value within seconds.
- **Why C is incorrect**: It disables automated sync, which the requirement forbids, and re-enabling it later re-applies the bad commit that is still in Git.
</details>

---
