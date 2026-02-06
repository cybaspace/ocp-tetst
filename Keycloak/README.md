# Keycloak & Keycloak Operator
--------------------
Basierend auf [diesem](https://www.keycloak.org/operator/basic-deployment) und [diesem](https://www.keycloak.org/operator/installation) Tutorial.

## 1. Keycloak Operator

### Prerequisites

Custom Resource definitions:
```
kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/keycloaks.k8s.keycloak.org-v1.yml --server-side
```
```
kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/keycloakrealmimports.k8s.keycloak.org-v1.yml --server-side
```

### Installation

Create a `namespace` for your operator:
```
kubectl create namespace keycloak
```
>[!Warning]
>You can change the name of the namespace, but then you will have to adapt the new namespace name in the .yml in the following step, like so:
>```
>kubectl create namespace custom-namespace
>kubectl -n custom-namespace apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/kubernetes.yml
>kubectl patch clusterrolebinding keycloak-operator-clusterrole-binding --type='json' -p='[{"op": "replace", "path": "/subjects/0/namespace", "value":"custom-namespace"}]'
>\# if you have existing keycloaks, restart the operator after patching the clusterrolebinding
>kubectl rollout restart -n custom-namespace Deployment/keycloak-operator
>```

Install the operator in the `keycloak` namespace:
```
kubectl -n keycloak apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/kubernetes.yml --server-side
```

### Ingress

### TLS Certificate and Key

## 2. Keycloak Setup

### Hostname Configuration