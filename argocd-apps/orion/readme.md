# Orion (Kubernetes Slack Bot)

GitOps manifests for [brar-karamjit/orion](https://github.com/brar-karamjit/orion),
auto-discovered by `argocd/applicationset-all.yaml` and deployed into the `orion`
namespace on `worker1`.

## Architecture

- **Slack Socket Mode** — connects outbound to Slack over WebSocket; no Ingress or
  public endpoint is exposed.
- **Least-privilege RBAC** (`rbac.yaml`) — `ServiceAccount` `orion` bound to
  `ClusterRole` `orion-readonly` (read-only on workloads, events, logs, and
  metrics; no access to `secrets` or `configmaps`).
- **Istio sidecar disabled** — annotated with `sidecar.istio.io/inject: "false"`.

## Prerequisites Before First Sync

1. **Bitwarden Secrets Manager** — create these secrets in your project
   (`gemini-api-key` is reused from `momo`):
   - `orion-slack-bot-token` (`xoxb-...`)
   - `orion-slack-app-token` (`xapp-...`, Socket Mode token with `connections:write`)
2. **GHCR image** — push `orion` to `main` so GitHub Actions builds and publishes
   `ghcr.io/brar-karamjit/orion:latest` (`linux/amd64,linux/arm64`), and ensure
   the GHCR package visibility is public (or configure an `imagePullSecret`).
3. **Slack channel** — invite the bot into your channel with `/invite @orion`.

## Verification

```bash
# Confirm ExternalSecret synced and pod is running on worker1
kubectl -n orion get externalsecret,secret,pods -o wide

# Check Socket Mode startup logs
kubectl -n orion logs -l app=orion -f

# Verify read-only RBAC boundaries
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:orion:orion      # yes
kubectl auth can-i get secrets --all-namespaces --as=system:serviceaccount:orion:orion    # no
kubectl auth can-i delete pods -n home --as=system:serviceaccount:orion:orion             # no
```
