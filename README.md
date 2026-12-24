# self-healing-gitops

GitOps CD repository watched by **ArgoCD** for the **Enterprise Self-Healing GitOps Platform on Azure AKS**.

## Contents
- `argocd/application.yaml` — ArgoCD Application with `selfHeal: true` and `prune: true`
- `k8s-manifests/` — Ordered Kubernetes manifests (`01-namespace.yaml` through `14-servicemonitor.yaml`)

## Deploy with ArgoCD
```bash
kubectl apply -f argocd/application.yaml

