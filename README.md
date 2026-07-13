# k8s-podinfo

A lightweight, disposable HTTP echo service used to validate networking, routing, and container lifecycle behavior in a local [Kind](https://kind.sigs.k8s.io/) Kubernetes cluster.

This repo intentionally ships **no application code**. It wraps the upstream [`mendhak/http-https-echo`](https://github.com/mendhak/docker-http-https-echo) image, which echoes back request details (headers, method, path, query string, body) and, when `ECHO_INCLUDE_ENV_VARS=true` is set, the container's environment variables too — enough to confirm that traffic is reaching the pod you expect, via the path you expect.

## What it's for

Use this app to answer questions like:

- Does my cluster's internal DNS resolve `k8s-podinfo.<namespace>.svc.cluster.local` correctly?
- Is my Ingress controller actually routing `:80`/`:443` to the right Service/Pod?
- Am I load-balancing across replicas, or hammering the same pod every time?
- Does `kind load docker-image` actually get picked up by the node, or is kubelet silently re-pulling from the registry?

Every echoed response includes an `env` object with `POD_NAME`, `POD_IP`, and `NODE_NAME` (injected via the Downward API) plus `CUSTOM_HEADER_MESSAGE`, so you can visually confirm which pod/node served a given request without needing `kubectl logs`.

## Repo layout

```
.
├── k8s/
│   ├── deployment.yaml   # 2 replicas, probes, resource limits, downward-API env vars
│   ├── service.yaml      # ClusterIP :80 -> containerPort 8080
│   └── ingress.yaml      # routes echo.localtest.me -> k8s-podinfo service
└── README.md
```

## Run it locally in Docker

No build step is required — this uses the upstream image directly.

```bash
docker run --rm -p 8080:8080 -p 8443:8443 \
  -e ECHO_INCLUDE_ENV_VARS=true \
  -e CUSTOM_HEADER_MESSAGE="Hello from local Kind cluster" \
  mendhak/http-https-echo:latest
```

Then hit it:

```bash
curl -s http://localhost:8080/anything | jq
```

You should see your request headers, path, and (under the `env` key, because `ECHO_INCLUDE_ENV_VARS=true`) the container's environment variables, including `CUSTOM_HEADER_MESSAGE`, echoed back as JSON.

## Deploy to a Kind cluster

### 1. Load the image into Kind

Kind nodes run in their own containerized "sandbox" and don't share your local Docker daemon's image cache with the cluster by default. Even though `mendhak/http-https-echo` is a public image the cluster *could* pull straight from Docker Hub, explicitly loading it locally is the whole point of this exercise — it proves out the workflow you'll need for private/internal images later.

```bash
# Pull (or build) the image locally first
docker pull mendhak/http-https-echo:latest

# Load it directly into your Kind cluster's node(s)
kind load docker-image mendhak/http-https-echo:latest --name <your-cluster-name>
```

> **Note:** [`deployment.yaml`](k8s/deployment.yaml) sets `imagePullPolicy: IfNotPresent`. This is required for the load to actually matter — with the default `Always` policy, kubelet ignores the image already sitting on the node and re-pulls from the registry on every pod (re)start.

> **Docker Desktop + containerd image store:** if `kind load docker-image` fails with something like `ctr: content digest ... not found`, your Docker Desktop is using the containerd image store backend (check with `docker info | grep containerd`), which doesn't reliably export multi-arch manifest-list images the way `kind load` expects. Workaround — have each node pull the image directly via its own containerd, bypassing the local Docker export/import path entirely:
> ```bash
> for node in $(kind get nodes --name <your-cluster-name>); do
>   docker exec "$node" ctr --namespace=k8s.io images pull docker.io/mendhak/http-https-echo:latest
> done
> ```

### 2. Apply the manifests

```bash
kubectl apply -f k8s/
```

This creates:

- **Deployment** — 2 replicas of the echo container, each exposing `8080` (HTTP) and `8443` (HTTPS), with liveness/readiness probes against `/` and small resource requests/limits (`50m`/`64Mi` requested, `100m`/`128Mi` limit).
- **Service** — `ClusterIP` on port `80`, forwarding to the pods' `8080`.
- **Ingress** — routes `echo.localtest.me` to the Service via `ingressClassName: nginx`.

`*.localtest.me` is a public wildcard DNS entry that always resolves to `127.0.0.1`, so `echo.localtest.me` works out of the box with no `/etc/hosts` edits. (Note: `localdev.me` does **not** actually wildcard-resolve, despite sometimes being cited as if it does — verify with `dig` before trusting a "magic" DNS domain in any environment.)

If you're using the [`kind-cluster-bootstrap`](../kind-cluster-bootstrap) repo to create your cluster, `bootstrap.sh` already installs and configures ingress-nginx for you (patched to `NodePort` `30080`/`30443` to match that cluster's port mapping) — nothing else to do here. Otherwise, make sure some ingress controller with `ingressClassName: nginx` is installed and reachable on host `80`/`443` before applying `ingress.yaml`.

### 3. Validate

```bash
# Internal DNS / Service routing (from inside the cluster)
kubectl run -it --rm dnsutils --image=busybox:1.36 --restart=Never -- \
  wget -qO- http://k8s-podinfo.default.svc.cluster.local

# Ingress routing (from your host, once the controller above is reachable on 80/443)
curl -s http://echo.localtest.me/hello | jq

# Confirm load-balancing across both replicas
for i in $(seq 1 10); do curl -s http://echo.localtest.me/ | jq -r '.os.hostname, .env.NODE_NAME'; done
```

Watch `.os.hostname` (the pod's own hostname) change across requests to confirm the Service is spreading traffic across both replicas, and check `.env.NODE_NAME` if you're running a multi-node Kind cluster and want to confirm scheduling/routing across nodes too.

### Cleanup

```bash
kubectl delete -f k8s/
```
