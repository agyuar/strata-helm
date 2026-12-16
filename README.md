# strata-helm

Helm chart for **[Strata](https://github.com/niko1221/strata)** — an LLM inference
server with an OpenAI + Anthropic compatible API, multi-GPU tensor split, and
conversation parking. This chart packages the deployment that served
`qwen4-35b-a3b-balanced` (Qwen4-35B-A3B) on a dual-GPU node:

- **RTX 5070 Ti** as main engine, **RTX 4060 Ti** as helper (`GPU_ROLES=1=main,0=helper`)
- 256k context with int8 KV cache
- 16Gi memory request / 24Gi limit (the engine sizes its disk cache to the cgroup limit)
- hostPath data dir, `Recreate` strategy, nginx ingress tuned for long LLM streams

Born from an empirical migration log: [De 34 a 103 tok/s: la migración accidentada de mi cerebro](https://agyuar.github.io/qwen4-migracion-accidentada) — including the benchmark numbers that justify the memory limits below.

## Requirements

| Requirement | Notes |
|---|---|
| Kubernetes ≥ 1.27 | tested on MicroK8s (v1.35.x) |
| NVIDIA GPU Operator / container runtime | `runtimeClassName: nvidia` |
| hostPath data dir on the node | default `/var/lib/strata-data`, `type: Directory` (must exist; override `dataDir` if your data lives elsewhere) |
| nginx ingress | any class; annotations tuned for LLM streaming |

## Quick start

### From the fermosit chartrepo (the route indexed by ArtifactHub)

```bash
helm repo add fermosit https://harbor.fermosit.es/chartrepo/library
helm repo update
helm install my-strata fermosit/strata -n strata --create-namespace
```

### From the fermosit OCI registry (Harbor)

```bash
helm install my-strata oci://harbor.fermosit.es/library/fermosit/strata -n strata --create-namespace
```

### From source

```bash
# 1. Create the API key secret out-of-band (never commit the key)
kubectl create namespace strata
kubectl -n strata create secret generic strata-api-key --from-literal=API_KEY='***'

# 2. Install (--create-namespace: the chart does NOT ship a Namespace object)
helm install strata ./strata-helm -n strata --create-namespace

# 3. Watch the model load (minutes; startupProbe allows up to 60 min)
kubectl -n strata rollout status deploy/strata

# 4. Smoke test
curl -H "Authorization: Bearer $(kubectl -n strata get secret strata-api-key \
  -o jsonpath='{.data.API_KEY}' | base64 -d)" \
  http://strata.192-168-21-31.nip.io/v1/models
```

Alternatively, let the chart create the secret at install time (value passed at
runtime, not committed):

```bash
helm install strata ./strata-helm -n strata --create-namespace \
  --set secret.create=true \
  --set-file secret.apiKey=/path/to/api-key.txt
```

## Adopting an existing raw deployment

If the resources already exist (created with plain `kubectl apply`) and you want
helm to take over **without any downtime**, annotate them first:

```bash
NS=strata
for kind_resource in "deployment/strata" "service/strata" "ingress/strata-forward"; do
  kubectl -n $NS annotate $kind_resource \
    meta.helm.sh/release-name=strata \
    meta.helm.sh/release-namespace=$NS \
    app.kubernetes.io/managed-by=Helm --overwrite
done
helm upgrade --install strata ./strata-helm -n $NS --create-namespace
```

If the chart defaults match the live spec, helm adopts the resources and triggers
**no rollout** (check: the pod keeps its age). If they differ, a `Recreate` rollout
runs — expect a short outage while the model reloads.

## Storage backends

The model data lives in one directory mounted at `/data` (currently ~60 GiB on the reference box: weights + conversion + component cache). Two backends:

### 1. hostPath (default — single physical node)

```yaml
# values.yaml (default)
persistence:
  enabled: false
dataDir: /var/lib/strata-data   # must exist on the node
```

The default is the clean, engine-named path. Deployments whose data already
lives elsewhere override it — e.g. production `her` keeps its data under the
legacy ollama directory and installs with `--set dataDir=/var/lib/ollama/strata-data`.

Fast, zero-setup, correct for a homelab box — but it pins the pod to one machine: if the node dies or is replaced, the data (and the brain) go with it.

### 2. PVC (public clouds — EKS/GKE/AKS/anywhere with a CSI driver)

```yaml
persistence:
  enabled: true
  size: 80Gi            # >= model data (~60 GiB) + headroom
  storageClass: gp3     # gp3 (EKS) | pd-ssd (GKE) | default (AKS) | ... — "" = cluster default
  accessModes: [ReadWriteOnce]
```

The chart renders a `PersistentVolumeClaim` and mounts it instead of the hostPath. The pod can then be rescheduled to any node (in the volume's zone) and keeps its data across node replacements — the portable option for ephemeral cloud nodes. You can also point at a pre-provisioned volume with `persistence.existingClaim: <name>`.

**First boot on an empty volume** re-downloads/re-converts the model from scratch. The startupProbe allows up to 60 min (`360 × 10s`); on slow cloud disks consider raising `probes.startup.failureThreshold`.

## Values

| Key | Default | Description |
|---|---|---|
| `image.repository` | `ghcr.io/niko1221/strata` | Image repo |
| `image.tag` | `0.2.31-cuda13` | Image tag |
| `replicaCount` | `1` | **Keep at 1** — hostPath + single GPU |
| `updateStrategy` | `Recreate` | Keep: two pods would OOM the GPU |
| `runtimeClassName` | `nvidia` | GPU runtime class |
| `gpu.roles` | `1=main,0=helper` | GPU role map (container PCI numbering) |
| `gpu.visibleDevices` | `0,1` | `NVIDIA_VISIBLE_DEVICES` |
| `engine.qwen4OnMain` | `true` | `STRATA_QWEN4_ON_MAIN=1` |
| `engine.kv` | `int8` | KV cache dtype |
| `engine.context` | `256k` | Model context window |
| `service.port` | `8080` | API port |
| `resources` | `16Gi` req / `24Gi` lim | See memory note below |
| `probes.*` | tuned for slow first load | startupProbe gates liveness/readiness |
| `dataDir` | `/var/lib/strata-data` | hostPath holding model data (only when `persistence.enabled=false`) |
| `persistence.enabled` | `false` | `true` = PVC instead of hostPath (public clouds) |
| `persistence.size` | `80Gi` | PVC size (model data ≈ 60 GiB + headroom) |
| `persistence.storageClass` | `""` | StorageClass ("" = cluster default) |
| `persistence.accessModes` | `[ReadWriteOnce]` | PVC access modes |
| `persistence.existingClaim` | `""` | Bind a pre-provisioned PVC instead of creating one |
| `secret.create` | `false` | Render a Secret from `secret.apiKey` (set at install time) |
| `secret.name` / `secret.key` | `strata-api-key` / `API_KEY` | Existing secret to use |
| `ingress.enabled` | `true` | nginx ingress for long LLM streams |
| `ingress.className` | `public` | Ingress class |
| `ingress.hosts` | two nip.io hosts + `strata.in.fermosit.es` | Change to your DNS |

### Why these memory limits

The engine reads the cgroup limit (`memory.max`) and sizes its conversation cache
and pinned memory to it. MoE experts that don't fit in VRAM (~9 GB on the
reference setup) are served from an NVMe disk cache **that counts against the
limit**. Benchmark (2026-12-15, suite standard-v1):

| limits | decode tok/s | prefill tok/s | TTFT 16k |
|---|---|---|---|
| 12Gi | 45 / 45 / 54 | 486 / 553 | 29.6 s |
| 24Gi | 88–103 (dual GPU) | 1395–2002 | 8.2 s |

With 12Gi the pod re-read 627 GB from NVMe per benchmark run (2.9M major page
faults). Don't lower the limit below what keeps the hot expert cache in RAM.

## Operational notes

- **One node, one pod.** The hostPath ties the pod to a node that has the model
  data. Never scale to 2 replicas; never move nodes without copying the data dir.
- **Outages are by design.** `Recreate` + slow model load = minutes of downtime
  on any pod-template change. Plan migrations as *reboots*, not surgeries:
  run the whole sequence from an external script (`nohup migrate.sh`) so the
  operator doesn't need to be alive mid-flight.
- **API key rotation**: change the secret, then update every client
  (OpenClaw `baseUrl` auth, VS Code, ...). A `401` from strata usually means the
  server is busy (it serves one request at a time) — retry with `--parallel 1`
  before touching keys.
- **Rollback**: `helm rollback strata <rev> -n strata`, or delete the release and
  re-apply the raw YAMLs (`helm uninstall strata -n strata` keeps the hostPath data).

## Maintaining this chart (fermosit infra)

Two distribution routes, same as the rest of the `library/fermosit` charts:

1. **OCI (Harbor)** — published: `harbor.fermosit.es/library/fermosit/strata:0.1.1`
   (digest `sha256:bca16f18…`). Push with `helm push strata-0.1.0.tgz oci://harbor.fermosit.es/library/fermosit`
   (helm appends the chart name — pushing to `…/library/fermosit/strata` would create a duplicate `strata/strata`);
   pull as `oci://harbor.fermosit.es/library/fermosit/strata`.
2. **HTTP chartrepo (this is what ArtifactHub indexes)**: the `chartmuseum-bridge` deployment
   in k8s32 serves `https://harbor.fermosit.es/chartrepo/library` from a local PVC.
   Charts are loaded by copying the `.tgz` into the pod storage and restarting the pod
   (chartmuseum keeps the index cached in memory):

   ```bash
   export KUBECONFIG=/home/agent/.kube/config.k8s32
   kubectl -n harbor cp strata-X.Y.Z.tgz <bridge-pod>:/chart_storage/strata-X.Y.Z.tgz
   kubectl -n harbor rollout restart deploy/chartmuseum-bridge
   # verify:
   helm repo add fermosit https://harbor.fermosit.es/chartrepo/library
   helm search repo fermosit --versions
   ```

   ArtifactHub picks the chart up on its next scan of the repo (it scans the chartrepo
   URL, not the OCI registry — last scan 2026-12-10, appears to run daily).

## License

MIT (chart). The Strata engine itself is governed by its upstream project.
