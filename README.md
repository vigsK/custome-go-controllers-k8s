<h1 align="center">
  <img src=".github/banner.svg" alt="Kubernetes Controllers in Go: Learning the reconcile loop by building it" width="100%">
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/controller--runtime-0F766E?style=for-the-badge" alt="controller-runtime">
</p>

Two small controllers built with [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime), written to learn how the reconcile loop works.

| Controller | Watches | What it does |
|---|---|---|
| `main.go` | Pods | Logs each Pod's phase when it changes, and logs when it is deleted |
| `examples/namespace-configmap` | Namespaces and the ConfigMaps it owns | Keeps a `welcome` ConfigMap in every Namespace labelled `demo.io/welcome=true` |

## 💻 Run

You need Go 1.26+ and a cluster that your current `kubectl` context points to, such as minikube or kind. Both controllers run on your machine and connect through your kubeconfig.

```bash
go run .                                # Pod logger
go run ./examples/namespace-configmap   # Namespace controller
```

Run one at a time: both use the default metrics port, 8080.

## 💻 Try the Namespace controller

```mermaid
flowchart LR
    E["Namespace or<br/>ConfigMap changes"]:::a --> R["Reconcile"]:::b --> L{"Label<br/>demo.io/welcome<br/>is true?"}:::b
    L -- no --> N["Do nothing"]:::d
    L -- yes --> C["Create or update<br/>welcome ConfigMap"]:::c
    classDef a fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef b fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef c fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef d fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef e fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

With it running, use a second terminal:

```bash
kubectl create namespace demo
kubectl label namespace demo demo.io/welcome=true
kubectl get configmap welcome -n demo -o yaml

# Delete it, and the controller creates it again
kubectl delete configmap welcome -n demo
kubectl get configmap welcome -n demo
```

## 🧠 What it demonstrates

- **Level-based reconciling:** `CreateOrUpdate` compares desired and actual state, and only writes when they differ.
- **Owner references:** the ConfigMap is owned by its Namespace, so editing or deleting it triggers a reconcile through `Owns()`.
- **Opt-in by label:** Namespaces without the label are ignored. Removing the label later does not delete an existing ConfigMap.
