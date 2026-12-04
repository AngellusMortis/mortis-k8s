# mcp-memory-service

Shared agent memory ([doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service)) as a
single MCP endpoint (`/mcp`, stateless streamable HTTP) for Zed and any other MCP client.

## Deploy

```sh
kubectl apply -k k8s/mcp-memory-service
kubectl -n mcp-memory get ingress mcp-memory-service
```

- Set `MCP_API_KEY` in `secret.yaml` (`openssl rand -hex 32`) and seal it before committing. The pod
  starts with whatever value the secret holds, so don't apply the placeholder. To rotate, replace the value
  and restart the deployment.
- `/mcp` requires `Authorization: Bearer <key>` (or `X-API-Key`). Only `/health` is open.
- First start downloads the ONNX embedding model, so the pod needs egress to Hugging Face once.
  Startup probes allow up to 10 minutes. The model is cached on the volume afterwards.
- The service is `ClusterIP`. External access is through ingress-nginx (its own controller Service is the
  MetalLB `LoadBalancer`). Set the host in `ingress.yaml`, and provide the `mcp-memory-tls` secret (or
  uncomment the cert-manager annotation).

## Zed

```json
{
  "context_servers": {
    "memory": {
      "url": "https://memory.example.internal/mcp",
      "headers": { "Authorization": "Bearer <key>" }
    }
  }
}
```

Other agents use the same URL and header. Send `X-Agent-ID: <name>` to attribute writes per agent.

## Caveats

- TLS ends at ingress-nginx; ingress to pod traffic inside the cluster is plain HTTP. Without a valid
  `mcp-memory-tls` secret nginx serves its default certificate, which clients will reject.
- The container runs as root (its data paths are root-owned and I haven't tested a non-root user).
  Capabilities are dropped, privilege escalation is off, and the seccomp profile is `RuntimeDefault`.
- Single replica by design (SQLite on a ReadWriteOnce volume).
- Add a NetworkPolicy if your CNI enforces them and you want to restrict who reaches port 8765.

## Sizing

Estimates, not measurements: I couldn't run the container to profile it. Measure with
`kubectl -n mcp-memory top pod` after some real use and adjust.

| Container | CPU request / limit | Memory request / limit | Ephemeral request / limit |
|---|---|---|---|
| mcp-memory-service | 100m / 1 | 512Mi / 1Gi | 256Mi / 1Gi |

Expected behavior: idle is mostly Python plus onnxruntime and the loaded model (roughly 300-500Mi
resident). Embedding a memory bursts up to about one core for a short time. No torch in the image
(onnxruntime only), so there's no GPU or large-memory need.

Node headroom to reserve: about 0.25 CPU steady, 1 core burst, 1 GiB RAM, and 10Gi persistent disk
(the PVC: SQLite store, backups and the model cache; the image itself is about 720MB on the node).
Any small node (2 vCPU / 4 GiB) is plenty alongside other workloads.
