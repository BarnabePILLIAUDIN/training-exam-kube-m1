# Training Kubernetes class

## Topics to study

- Namespaces
- Pods
- Services
- Deployments
- Ingress
- Secrets
- Storage
- ConfigMaps
- Helm

## Objectives

- Deploy a fully functional wordpress instance
- Add the possibility to self host a mariadb
- Add the possibility to use an external database
- Add an ingress and use ingres controller
- Use secrets to store sensitive data (Not the best I know but required for the exam)
- Make the Helm Chart configurable using values.yaml
- Add a custom nginx instance with a custom html page from a configmap

## Prerequisites

- A kubernetes cluster (Minikube, K3s, K3d, Kind, GKE, EKS, AKS...). For local I use `orbstack`.
- Helm installed

## Deployment

### Step 1: Deploy Ingress Controller

- Run this command

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

### Step 2: Deploy Helm Chart

- Customize the `values.yaml` file to your needs
- Run this command

```bash
helm upgrade --install wp-mdb-release . \
  --values values.yaml \
  --namespace wp-mdb-helm \
  --create-namespace
```

## Tips

You can use `helm lint .` to check your chart for errors if you customize helm chart.
