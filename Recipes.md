## App-of-apps
```
argocd app create apps --repo https://github.com/argoproj/argocd-example-apps.git --path apps --revision HEAD --dest-server https://kubernetes.default.svc --dest-namespace default --upsert --sync-policy automated
argocd app sync -l app.kubernetes.io/instance --async
```

## Prometheus Operator
```
argocd app create prometheus-operator --repo https://kubernetes-charts.storage.googleapis.com --helm-chart prometheus-operator --revision '*' --dest-server https://kubernetes.default.svc --dest-namespace default --upsert --sync-policy automated
```

## Sealed Secrets

```
argocd app create sealed-secrets --repo https://kubernetes-charts.storage.googleapis.com --helm-chart sealed-secrets --revision '*' --dest-server https://kubernetes.default.svc --dest-namespace kube-system --upsert --sync-policy automated
```

## Jaeger

```
argocd app create jaeger-operator --repo https://kubernetes-charts.storage.googleapis.com --helm-chart jaeger-operator --revision '*' --dest-server https://kubernetes.default.svc --dest-namespace kube-system --upsert --sync-policy automated --helm-set rbac.create=false
kubectl apply -f - <<EOF
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: simplest
EOF
```