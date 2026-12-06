# 03 — Bootstrap the cluster (MetalLB, Traefik, Argo CD)

After this step, Argo CD owns everything in `apps/`, and you stop running `kubectl apply`
by hand.

```bash
export KUBECONFIG=~/.kube/homelab.yaml
```

> Pinned versions (k3s v1.37.3+k3s1): MetalLB **v0.16.2**, Argo CD **v3.6.4**. To upgrade, change
> the URLs below and record it in [log.md](../log.md). "latest" isn't reproducible.

## 1. MetalLB (gives Services LAN IPs)

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
kubectl wait -n metallb-system --for=condition=Available deploy --all --timeout=180s
kubectl apply -f bootstrap/metallb-pool.yaml
```

## 2. Traefik TLS via Cloudflare

k3s ships Traefik already; this just configures it.

```bash
kubectl create secret generic cloudflare-api-token -n kube-system \
  --from-literal=api-token="$(op read 'op://Homelab/cloudflare - dns api token/credential')"
kubectl apply -f bootstrap/traefik-config.yaml
```

## 3. Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml
kubectl wait -n argocd --for=condition=Available deploy --all --timeout=300s
kubectl apply -f bootstrap/argo-server-lb.yaml -f bootstrap/argo-ingress.yaml
# server.insecure is only read at startup — restart so argocd-server serves plain HTTP
# behind Traefik (otherwise: 502 Bad Gateway)
kubectl rollout restart -n argocd deploy/argocd-server
```

Save the initial admin password into 1Password as `argocd - admin`:

```bash
# copies to clipboard: printing it makes zsh append a `%` (no trailing newline) that's easy to copy by mistake
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d | pbcopy
```

## 4. Hand over to GitOps

```bash
kubectl apply -f bootstrap/argocd.yaml
```

## Verify

```bash
kubectl get svc -n kube-system traefik     # EXTERNAL-IP 10.10.10.240
kubectl get applications -n argocd         # all Synced / Healthy
```

- [ ] Traefik has an IP from the MetalLB pool
- [ ] `https://argo.home.kadin.codes` loads with a valid cert
- [ ] Argo CD shows the root app Synced

Next → [04 — Minecraft](04-minecraft.md)
