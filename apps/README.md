# apps

Globex's Argo CD Applications, one YAML file each. Each file has
`metadata.namespace: globex-argocd` and `spec.project: globex`, and points
to a folder under [`manifests/`](../manifests/).

The root app `globex-apps` in `globex-argocd` reads this folder, and Argo CD
creates each Application it finds. The platform team makes that root app for
every team whose `-argocd` namespace has the label
`argocd.tenantoperator.stakater.com/root-app: "true"`.

To add an app: put its files in `manifests/<app>/`, and add `apps/<app>.yaml`.
