# Local deployment (Minikube)

Runs the app on a local Kubernetes cluster at http://fsl-challenge.me.
For the AWS/ALB deployment, use `overlays/eks` instead.

## Prerequisites

```bash
minikube start
minikube addons enable ingress

# Build the image straight into minikube's Docker daemon
eval $(minikube docker-env)
docker build -t rdicidr:0.1.0 ./codebase/rdicidr-0.1.0
```

## Deploy

```bash
kubectl apply -k k8s_local
kubectl get statefulset,svc,ingress,pods -n production
```

## Reach it on localhost

With the Docker driver on macOS/Windows, the minikube IP can't be reached from the host,
so route the ingress through localhost:

```bash
echo "127.0.0.1 fsl-challenge.me" | sudo tee -a /etc/hosts
minikube tunnel          # keep running in a separate terminal
curl http://fsl-challenge.me/
```

(On Linux, or with a VM driver, you can use `$(minikube ip) fsl-challenge.me` in
`/etc/hosts` instead, and you don't need the tunnel.)
