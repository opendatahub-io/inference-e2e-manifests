# LLM-D Conformance Manifests — RHAIIS 3.6

LLMInferenceService manifests for RHAIIS 3.6 conformance testing.

Based on downstream samples: [red-hat-data-services/kserve (rhoai-3.6)](https://github.com/red-hat-data-services/kserve/tree/rhoai-3.6/docs/samples/llmisvc)

## What's New in 3.6 (from 3.5)

- **Cache-aware token producer** — `cache-aware.yaml` tokenizes prompts before prefix indexing; the EPP plugin chain changes from `precise-prefix-cache-producer` + `prefix-cache-scorer` to `token-producer` + `precise-prefix-cache-producer` + `prefix-cache-scorer`.
- **Tool-calling conformance** — model changes from `Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8` to `Qwen/Qwen3-4B-Instruct-2507`; parser changes from `qwen3_coder` to `hermes`; `--max-model-len` changes to `8192`.
- **P/D scheduler pull secret** — `pd-performance.yaml` adds `rhai-pull-secret` to `router.scheduler.template.imagePullSecrets`; from no scheduler pull secret to `rhai-pull-secret`.
- **MaaS conformance** — `maas-single-gpu.yaml` publishes a single-GPU LLMInferenceService through MaaS; from no MaaS manifest to `maas-single-gpu.yaml`.
- **16 GB T4 compatibility** — `kv-offloading-tiered.yaml` lowers `--max-model-len` from `16000` to `6000`; `tool-calling.yaml` adds `--max-model-len 8192`.

## What's New in 3.5 (from 3.4)

- **v1alpha2 API** — manifests use `serving.kserve.io/v1alpha2` (was `v1alpha1` in 3.4).
- **Scheduler nested under `router`** — the scheduler now lives at `spec.router.scheduler` alongside `router.route` and `router.gateway` (was top-level `spec.scheduler`).
- **No `tokenizer` sidecar in the scheduler** — the 3.5 scheduler preset (`config-llm-scheduler.yaml`) defines only the `main` (EPP) container. The `tokenizer` container stub used in 3.4 has been removed from all manifests.
- **New flow-control manifests** — `flow-control.yaml` and `flow-control-tokens.yaml` exercise the `flowControl` feature gate and saturation detection.
- **Cache-aware routing split into two plugins** — `precise-prefix-cache-producer` (KV event indexer) + `prefix-cache-scorer` (references the producer via `prefixMatchInfoProducerName`), replacing the single `precise-prefix-cache-scorer` used in 3.4.

## Branch Strategy

### Naming Convention

```
main                  ← always points to the latest GA release
├── <version>-GA      ← GA release branch, auto-synced from main via GitHub Actions
├── <version>-ea<N>   ← early access milestones (frozen after next EA or GA)
└── feature branches  ← short-lived, merged to main via PR
```

**Rules:**
1. `main` is the source of truth. All feature branches PR into `main`.
2. The active release branch is auto-synced from `main` on every merge (see `.github/workflows/sync-main.yaml`). The `EA_BRANCH` field selects the branch; it currently points to `3.7-ea1`.
3. EA branches (`<version>-ea1`, `<version>-ea2`) are frozen once the next milestone is cut. Do not push to them after freeze.
4. To backport a fix to an older GA, cherry-pick from `main` into the target `<version>-GA` branch.
5. Delete feature branches after merge.

### Release Branches

| Branch | Version | Pull Secret | API | Status |
|--------|---------|-------------|-----|--------|
| `main` | RHAIIS 3.7 (in development) | `rhai-pull-secret` | `v1alpha2` | Active — PRs merge here |
| `3.7-ea1` | RHAIIS 3.7 EA1 | `rhai-pull-secret` | `v1alpha2` | Auto-synced from main |
| `3.6-GA` | RHAIIS 3.6 GA | `rhai-pull-secret` | `v1alpha2` | Frozen — cherry-pick backports only |
| `3.6-ea1` | RHAIIS 3.6 EA1 | `rhai-pull-secret` | `v1alpha2` | Frozen |

### CI Integration

The e2e test suite uses `--setup <branch>` to clone manifests from this repo:

```bash
uv run llm-d-e2e --setup main          # latest manifests
uv run llm-d-e2e --setup 3.7-ea1       # EA-pinned manifests (current milestone)
uv run llm-d-e2e --setup 3.6-GA        # GA-pinned manifests
```

When cutting a new release (e.g., 3.7):
1. Create `3.7-ea1` from `main` for the first EA milestone
2. When 3.6 GA ships, set `EA_BRANCH` in `.github/workflows/sync-main.yaml` to `3.7-GA`
3. The workflow will auto-create and sync the `3.7-GA` branch

## Key Notes

### Pull secrets

All manifests use `rhai-pull-secret`. This matches the `rhai-on-xks-chart` which creates `rhai-pull-secret` in all namespaces.

### Scheduler template with container stubs

When providing `router.scheduler.template.imagePullSecrets` in the manifest, you **must** also include the container name stub. Otherwise KServe replaces the entire template from `LLMInferenceServiceConfig` and the scheduler deployment fails with `spec.template.spec.containers: Required value`.

The scheduler preset (`config-llm-scheduler.yaml`) defines a single container, `main` (the EPP). In 3.6 there is no `tokenizer` sidecar in the scheduler template, so only the `main` stub is needed:

```yaml
router:
  scheduler:
    template:
      imagePullSecrets:
      - name: rhai-pull-secret
      containers:
      - name: main        # scheduler (EPP)
  route: {}
  gateway: {}
```

### Cache-aware plugin chain

Cache-aware routing uses three cooperating plugins configured via `router.scheduler.config.inline`:

- `token-producer` — supplies tokenization for the model.
- `precise-prefix-cache-producer` — consumes vLLM KV cache events (ZMQ) and builds the block index.
- `prefix-cache-scorer` — scores endpoints, pointing at the producer with `prefixMatchInfoProducerName: precise-prefix-cache-producer`.

The chain also includes the `queue-scorer` and `kv-cache-utilization-scorer` plugins.

## Manifests

| Manifest | Description | Scheduler |
|----------|-------------|-----------|
| `single-gpu.yaml` | 1 GPU with scheduler | template + stubs |
| `single-gpu-smoke.yaml` | 1 GPU, minimal smoke test | template + stubs |
| `single-gpu-no-scheduler.yaml` | 1 GPU, K8s native routing (no EPP) | none |
| `cache-aware.yaml` | Prefix KV cache-aware routing with `token-producer`, 2 replicas | template + stubs + config.inline |
| `flow-control.yaml` | Flow control feature gate, default request TTL | template + stubs + config.inline |
| `flow-control-tokens.yaml` | Flow control with token-based concurrency + saturation detection | template + stubs + config.inline |
| `tool-calling.yaml` | Qwen3 tool calling on 16 GB T4 GPUs | template + stubs |
| `kv-offloading-cpu.yaml` | KV cache offloading, CPU RAM tier only | template + stubs + spec.kvCacheOffloading |
| `kv-offloading-tiered.yaml` | KV cache offloading cascade (GPU→CPU→disk), CPU + emptyDir | template + stubs + spec.kvCacheOffloading |
| `pd.yaml` | P/D disaggregation | template + stubs |
| `pd-performance.yaml` | GPT-OSS-120B P/D performance test | template + stubs |
| `multi-pool.yaml` | Multi-pool VirtualService merge test | template + stubs |
| `moe.yaml` | MoE with DP/EP, 8 GPUs, RDMA/RoCE | template + stubs |
| `lora-single.yaml` | Single LoRA adapter (HF) | template + stubs |
| `lora-multi.yaml` | Multiple LoRA adapters with maxRank/maxAdapters | template + stubs |
| `maas-single-gpu.yaml` | `single-gpu` served through MaaS (see below) | template + stubs |
| `modelexpress-p2p.yaml` | ModelExpress native loading: server + 1-replica service the suite scales out over P2P (see below) | template + stubs |
| `modelexpress-p2p-xks.yaml` | `modelexpress-p2p` for xKS without RDMA: plaintext server, P2P over TCP (see below) | template + stubs |
| `batch-gateway-async-sql.yaml` | vLLM-simulator `LLMInferenceService` + `LLMBatchGateway`, async batches over PostgreSQL (see below) | template + stubs |

### MaaS (RHAIIS 3.6)

`maas-single-gpu.yaml` is the `single-gpu` LLMInferenceService bound to both
`inference-gateway` and `maas-default-gateway` (the MaaS controller only governs
routes on the MaaS gateway), plus:

| Resource | Namespace | Description |
|----------|-----------|-------------|
| `MaaSModelRef` | model namespace | Publishes the LLMInferenceService through MaaS |
| `MaaSAuthPolicy` | `models-as-a-service` | Grants authenticated users access to the model |
| `MaaSSubscription` | `models-as-a-service` | Token rate limit (100 tokens/1m) for authenticated users |

The policy and subscription reference the model in `llm-conformance-test`. The
cluster must have the RHAIIS 3.6 MaaS components (RHCL/Kuadrant, `maas-api`) and
both gateways installed.

### ModelExpress (RHOAI 3.6)

`modelexpress-p2p.yaml` is a `ModelExpressServer` plus a one-replica
LLMInferenceService in ModelExpress native mode. The e2e suite scales the
service to a second replica, which loads its weights from the first over
P2P, and probes the server's TLS, token auth and NetworkPolicy.

| Resource | Configuration |
|----------|---------------|
| `ModelExpressServer` `modelexpress` | Kubernetes metadata backend; TLS from the OpenShift service CA; `security.mode: enforce` with audience `modelexpress` and `tenantIsolation: enforce`; allowlist naming the engine ServiceAccount (`<service>-kserve`); restrictive NetworkPolicy (`allowFrom: [podSelector: {}]`) |
| `LLMInferenceService` `modelexpress-p2p` | `exp-modelexpress-mode: native`, server address and token audience, CA bundle from `openshift-service-ca.crt`; `IPC_LOCK` and `rdma/rdma_shared_device_ib` for NIXL over RDMA; kept off SR-IOV-configured nodes |

The suite rewrites the namespace in the address annotation and the allowlist,
and the allowlisted ServiceAccount, to match the test namespace and service name.

Requirements:
- OpenShift with RHOAI 3.6 and DSC `kserve.modelExpress: Managed`.
- 2 GPUs with an RDMA device. The manifest requests `rdma/rdma_shared_device_ib`;
  the suite's `--rdma-resource` requests the cluster's device-plugin resource instead.
- `aipcc-pull-secret` in the test namespace for the engine image
  `quay.io/aipcc/rhaiis/cuda-ubi9:3.6.0-1793259641`. The default vLLM preset
  image does not include the `modelexpress` client.

`modelexpress-p2p-xks.yaml` is the same test for RHAII on xKS clusters
without RDMA, such as the AKS GPU nightly:

| Resource | Configuration |
|----------|---------------|
| `ModelExpressServer` `modelexpress` | As above, but plaintext gRPC (xKS has no service CA to issue the server certificate), the compatibility NetworkPolicy (no `allowFrom`), and `rhai-pull-secret` for the server image |
| `LLMInferenceService` `modelexpress-p2p-xks` | `exp-modelexpress-mode: native` with an `http://` server address; the RHAII preset vLLM image, which includes the `modelexpress` client; `UCX_TLS=tcp,cuda_copy` and `UCX_PROTO_INFO=y`, so P2P runs over the pod network |

Requirements: RHAII 3.6 installed with
`components.kserve.spec.modelExpress.managementState: Managed`, and 2 GPUs.
The suite's TLS and NetworkPolicy phases skip for this manifest.

### Batch Gateway (`batch-gateway-async-sql.yaml`)

One `LLMInferenceService` plus one `LLMBatchGateway` that serves the OpenAI
Batch API (`/v1/files`, `/v1/batches`), using async dispatch over PostgreSQL SQL
queues — Postgres holds both the control-plane state and the request/result
queues, so no Redis is involved. The documents, in apply order:

| Resource | Description |
|----------|-------------|
| `LLMInferenceServiceConfig` | vLLM inference simulator (`llm-d-inference-sim` v0.12.0, the version RHOAI 3.6 ships): CPU-only, no model weights, TLS from the controller-mounted certificate |
| `LLMInferenceService` | Model under test: the simulator, served via the config's `baseRef`; no GPU |
| `batch-gateway-postgres` Service + StatefulSet | Control-plane state and SQL async queues (`emptyDir`, disposable). The volume is mounted at `/var/lib/postgresql`, not at `PGDATA`: under OpenShift's random UID, `initdb` cannot `chmod` a kubelet-owned volume root and the pod crash-loops. |
| `batch-gateway-seaweedfs` Deployment + Service | S3-compatible file storage for batch input/output files |
| `batch-gateway-secrets` Secret | `postgresql-url`, `s3-secret-access-key`, `inference-api-key` |
| `LLMBatchGateway` | API server, processor (`modelGateways` + `asyncConfig.sql`), GC |

The test suite deletes these in reverse order, so the `LLMBatchGateway` stays
last.

`spec.processor.asyncConfig.inferenceGateway.url` is the one field that does not
port across platforms, so the conformance suite rewrites it at deploy time
(along with any `sql.queuesConfig[].igwBaseURL`) from the gateway Service it
discovers via the `gateway.networking.k8s.io/gateway-name` label:

| Platform | Derived dispatch URL | TLS the suite sets |
|----------|----------------------|--------------------|
| RHOAI 3.6, AIGateway component | `https://data-science-gateway-<class>.<ingress-ns>.svc.cluster.local:443/<test-ns>/<llmisvc>` | `asyncConfig.tls.insecureSkipVerify: true` — the gateway certificate is signed by the OpenShift service CA, which the batch components do not trust |
| Install that still exposes Istio's gateway | `http://inference-gateway-istio.redhat-ods-applications.svc.cluster.local:80/<test-ns>/<llmisvc>` | none (the manifest's `tls` block is left as written) |

The value checked in here is therefore only a starting point for a manual
`kubectl apply`. The suite's own override is
`validation.batchGateway.dispatchUrl` in the test case, which is used verbatim
and skips discovery. Find the gateway Service with:

```bash
kubectl get svc -A -l gateway.networking.k8s.io/gateway-name \
  -o custom-columns=NAME:.metadata.name,NS:.metadata.namespace,PORTS:.spec.ports[*].port
```

Platform requirement: the `batch.llm-d.ai` CRD and the batch gateway operator
must be enabled on the cluster
(`spec.components.aigateway.batchGateway.managementState: Managed` on the
`DataScienceCluster` — see the conformance suite's
`docs/adding-a-batch-test-case.md`). Nothing beyond the backing Postgres and S3
stores is installed by this manifest.
