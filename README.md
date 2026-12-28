# Custom Kubernetes Controllers in Go

Two small controllers built with [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime), written to learn how the reconcile loop works.

| Controller | Watches | What it does |
|---|---|---|
| `main.go` | Pods | Logs each Pod's phase when it changes, and logs when it is deleted |
| `examples/namespace-configmap` | Namespaces and the ConfigMaps it owns | Keeps a `welcome` ConfigMap in every Namespace labelled `demo.io/welcome=true` |

## Run

You need Go 1.26+ and a cluster that your current `kubectl` context points to, such as minikube or kind. Both controllers run on your machine and connect through your kubeconfig.

```bash
go run .                                # Pod logger
go run ./examples/namespace-configmap   # Namespace controller
```

Run one at a time: both use the default metrics port, 8080.

## Try the Namespace controller

With it running, use a second terminal:

```bash
kubectl create namespace demo
kubectl label namespace demo demo.io/welcome=true
kubectl get configmap welcome -n demo -o yaml

# Delete it, and the controller creates it again
kubectl delete configmap welcome -n demo
kubectl get configmap welcome -n demo
```

## What it demonstrates

- **Level-based reconciling:** `CreateOrUpdate` compares desired and actual state, and only writes when they differ.
- **Owner references:** the ConfigMap is owned by its Namespace, so editing or deleting it triggers a reconcile through `Owns()`.
- **Opt-in by label:** Namespaces without the label are ignored. Removing the label later does not delete an existing ConfigMap.
