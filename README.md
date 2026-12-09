# mto-blogs-globex-gitops

The GitOps repository of tenant `globex`.

```
apps/            Argo CD Applications. The root app globex-apps reads this folder.
  hello.yaml     Application hello: deploys manifests/hello into globex-dev.
manifests/
  hello/         The hello app: a small web server with a Route. Its page
                 says "Hello from tenant globex".
```

When the platform team creates tenant `globex`, Argo CD creates the root app
`globex-apps`. The root app creates the Application `hello`, and `hello`
deploys the web server. Nobody clicks Sync.

The tutorial
[Hands-on: tenants on OpenShift, carried into Argo CD](https://github.com/stakater/mto-blogs/tree/main/06-try-it-tenants-and-argocd)
also uses this repository: tenant `acme` tries to deploy from it, and Argo CD
refuses, because this is not acme's repository.
