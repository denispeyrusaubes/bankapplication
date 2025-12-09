# Installation dans Kubernetes

## Prérequis 

### Cluster Kubernetes

Vous devez avoir un accès à un cluster Kubernetes.
Cette configuration a été testé sur un cluster Kubernetes déployé dans AWS (EKS)


### Installation Ingress Controller 

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install my-ingress-nginx ingress-nginx/ingress-nginx --version 4.6.0

ADDRESS=$(kubectl get service/my-ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
```

## Déploiement de l'application "banque"

```
helm install mybanque ./bank
```

L'application est alors accessible sur http://$ADDRESS