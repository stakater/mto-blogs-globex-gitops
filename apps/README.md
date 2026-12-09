# apps

Globex's Argo CD Applications. Add one YAML file per Application here, with
`metadata.namespace: globex-argocd` and `spec.project: globex`.

The root app `globex-apps` in `globex-argocd` reads this folder, and Argo CD
creates each Application it finds. The platform team makes that root app for
every team whose `-argocd` namespace has the label
`argocd.tenantoperator.stakater.com/root-app: "true"`.
