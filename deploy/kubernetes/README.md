# ARTEX on the current k3s cluster

This deployment runs the panel, PostgreSQL, and the Kubernetes sandbox runner in
the `artex` namespace. It uses the local `billy-k3s` node, image tag `b84e6695`,
and retained local-path volumes. Task workers and their egress proxies are created
on demand by the runner. The panel's Traefik Ingress and existing Cloudflare
tunnel are configured for <https://artex.x-lab.hk>. PostgreSQL and the runner
remain internal ClusterIP services.

The Argo CD Application is `artex`, in project `artex`, with source
`https://github.com/billysyt/ARTEX.git`, branch `main`, path `deploy/kubernetes`.
Its Application and AppProject definitions are in `deploy/argocd`; the cluster
repository's `clusters/home` parent application also tracks these definitions.
Kubernetes credentials remain in the existing `artex-secrets` Secret outside Git.

Build the four images from this checkout and import them into k3s containerd.
The commands below use Buildah because this host has no Docker CLI; the chroot
isolation flag works without a separate OCI runtime. Run them from the repo root.
The image tags must match `resources.yaml`.

```sh
for spec in artex:Dockerfile artex-runner:Dockerfile.runner \
  artex-worker:Dockerfile.worker artex-egress-proxy:Dockerfile.egress-proxy; do
  name="${spec%%:*}"
  file="${spec#*:}"
  sudo env CONTAINERS_REGISTRIES_CONF="$PWD/deploy/kubernetes/buildah-registries.conf" \
    buildah bud --isolation chroot --layers \
    --build-arg ARTEX_VERSION=v0.7.1-494-gb84e6695 \
    --build-arg ARTEX_REVISION=b84e6695e1f28c69d6a23b1c80b7c6139680734a \
    -t "localhost/$name:b84e6695" -f "$file" .
  sudo buildah push "localhost/$name:b84e6695" \
    "docker-archive:/tmp/$name-b84e6695.tar:localhost/$name:b84e6695"
  sudo k3s ctr -n k8s.io images import "/tmp/$name-b84e6695.tar"
  sudo rm "/tmp/$name-b84e6695.tar"
done
```

These local images persist across ordinary pod restarts, but a replacement node
needs them imported again. The image-cache pod keeps the worker and proxy images
in use so kubelet's image garbage collection does not discard them between tasks.
Create the credentials once:

```sh
kubectl apply -f deploy/kubernetes/namespace.yaml
kubectl -n artex create secret generic artex-secrets \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 32)" \
  --from-literal=ARTEX_RUNNER_TOKEN="$(openssl rand -hex 32)"
kubectl apply -k deploy/kubernetes
kubectl -n artex rollout status deployment/artex-postgres
kubectl -n artex rollout status deployment/artex-runner
kubectl -n artex rollout status deployment/artex
kubectl -n artex port-forward svc/artex 8787:8787
```

Open <https://artex.x-lab.hk/setup> (or <http://127.0.0.1:8787> with the optional
port-forward above). The initial setup token is in the panel logs:

```sh
kubectl -n artex logs deployment/artex -c artex | rg 'Setup token'
```

The remaining DNS step is to add a proxied CNAME named `artex` in the `x-lab.hk`
zone, targeting `f670e3bd-1ee4-4b87-b803-fb3c8ef35b70.cfargotunnel.com` with
automatic TTL. The available local origin certificate only manages `heycfu.com`;
use an authenticated Cloudflare session with access to `x-lab.hk` for this record.
The tunnel's hostname route to Traefik is maintained
in the cluster repository at `platform/networking/resources.yaml`; the
`checksum/config` annotation rolls the connector when routes change.

The runner has a namespace-scoped Role and uses Kubernetes pods and NetworkPolicies
for task isolation. The namespace uses Pod Security Admission `baseline` because
the panel must start as root to drop agent privileges; each task pod uses a
restricted security context. The panel's init container secures the new data
volume before the server's isolation self test. The data, keys, and database volumes use
`local-path-retain`, but backing them up is still required.
