## App-of-apps
```
argocd app create apps --repo https://github.com/argoproj/argocd-example-apps.git --path apps --revision HEAD --dest-server https://kubernetes.default.svc --dest-namespace default --upsert --sync-policy automated
argocd app sync -l app.kubernetes.io/instance --async
```

## Prometheus Operator
```
argocd app create prom-op --repo https://kubernetes.default.svc --chart prometheus-operatior --revision '*' --dest-server https://kubernetes.default.svc --dest-namespace default --upsert --sync-policy automated
```