# webshell-env

Creates a browser-based webshell for trainees in Kubernetes: [code-server](https://github.com/coder/code-server) (VS Code in the browser) with docker, kubectl, helm, trivy, cosign, k8sgpt, kubectl-ai and more, plus a Docker-in-Docker sidecar.

* Authentication is done by the ingress (basic auth), code-server runs with `--auth=none`.
* Ports of the workspace are reachable in the browser through the code-server proxy: `https://<host>/proxy/<port>/`.
* Extensions come from [Open VSX](https://open-vsx.org/) and are installed in the image (`build/Dockerfile`), user settings in `build/code-server/settings.json` (telemetry and AI chat disabled).
* `ide.extraEnv` adds environment variables to the IDE container, e.g. `OLLAMA_HOST` and `OPENAI_BASE_URL` of a shared LLM for k8sgpt and kubectl-ai.
* Releases: pushing to `main` publishes the Helm chart (bump `version` in `Chart.yaml`), a tag `webshell-<version>` builds `ghcr.io/songlaa/webshell:<version>`.

## Docker in Docker

Docker in Docker (dind) can be enabled. If the rootless image is chosen dind.rootless must be set to true as well.

Set `dind.mtu` to the MTU of the pod network (e.g. `1450` with Cilium on Hetzner private networks). Docker uses 1500 by default; with a smaller pod MTU, large packets from containers are dropped and downloads from some hosts (e.g. GitHub) hang.

Persistency for dind can be enabled, with rootless mode an init container fixes ownership of docker data dir (moved from standard dir) to match fsgroup and rootless uid (1000). fsgroup (1000) is aligned to work with dind rootless.

## build.sh

This script can be started locally to build and test.

```bash
pushd build
./build.sh
popd
docker run --rm -p 3000:3000 --name webshell songlaa/webshell
```

To build and push the image to the docker.io registry, use the `push` argument, the deployment however uses ghcr.io by default:

```bash
pushd build
./build.sh push
popd
```

## Deploy using Helm Chart

### Deploy in kind

This will create a kind cluster with the necessary prerequisites

```bash
kind delete cluster || true
kind create cluster
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
# create cert for ingress  
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -out self-signed-tls.crt -keyout self-signed-tls.key \
    -subj "/CN=localhost" \
    -reqexts SAN \
    -extensions SAN \
    -config <(cat /etc/ssl/openssl.cnf \
        <(printf "[SAN]\nsubjectAltName=DNS:localhost,DNS:*.localhost"))
kubectl create ns mystudent        
kubectl create secret -n mystudent tls self-signed-tls --key self-signed-tls.key --cert self-signed-tls.crt
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443 &

```
With a working cluster you can deploy the webshell.

For running the last public version on your local env:

```bash
pushd deploy/charts/webshell
helm repo add songlaa-webshell https://songlaa.github.io/webshell-env/
helm repo update songlaa-webshell
helm upgrade --install --namespace mystudent webshell songlaa-webshell/webshell -f values-local-dev.yaml
popd
````

or if you want to use the locally build image and template with `kind` :

```bash
kind load docker-image songlaa/webshell
pushd deploy/charts/webshell
helm upgrade --install --namespace mystudent webshell . -f values.yaml -f values-local-dev.yaml --set ide.image.repository=songlaa/webshell --set ide.image.tag=latest
popd
```

For rootfull node change image name (remove -rootless) and set dind.rootless=false:

```bash
kind load docker-image songlaa/webshell
pushd deploy/charts/webshell
helm upgrade --install --namespace mystudent webshell . -f values.yaml -f values-local-dev.yaml --set ide.image.repository=songlaa/webshell --set ide.image.tag=latest --set dind.image.tag=29.0.1-dind --set dind.rootless=false
popd
```

Now use the hostname or the port-forwarding with https://localhost:8443

## Release a new Chart Version

When changing `version` in `deploy/charts/webshell/Chart.yaml` a new chart version is automaticly released and available in the chart repositoy `https://songlaa.github.io/webshell-env/`

## workflow

Edit the amount of student you need and run the setup.sh script against a kubernetes cluster

If everthing is deployed you will have file in your home dir which contains all the different urls with the login informations

The student can use docker und kubectl directly against their namespace where the webshell is deployed (e.g. student1)

The downloadable `kubeconfig.yaml` connects to the Kubernetes API on port 443. It contains a snapshot of the webshell pod's projected service-account token, so it is not a permanent credential and can become invalid. If it stops working, run `~/create_kubeconfig.sh` in the webshell terminal and download the newly generated `kubeconfig.yaml` again.
