# webapp-gitops

GitOps repository for the `webapp-stack` guestbook (MLOps MENA Kubernetes course, Task 5).
Argo CD watches `main` and applies the chart to the cluster: a push is a release, `git revert` is a rollback.

```text
charts/webapp-stack/         Helm chart: FastAPI app, MySQL write + 2 read replicas, PDB, NetworkPolicy, Ingress
environments/dev/values.yaml only what differs for dev (image tag, readiness path)
argocd/application.yaml      Argo CD Application "webapp" (auto sync, prune, self-heal)
```

Bootstrap (once, as cluster admin): `kubectl apply -f argocd/application.yaml`. After that, change Git, not the cluster.

The Secret values in `values.yaml` are the course's lab passwords. Real projects keep secrets out of Git (Sealed Secrets, External Secrets).
