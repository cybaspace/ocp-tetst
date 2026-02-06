# Keycloak & Keycloak Operator
--------------------
Basierend auf [diesem](https://www.keycloak.org/operator/basic-deployment) und [diesem](https://www.keycloak.org/operator/installation) Tutorial.

## 1. Keycloak Operator

### Voraussetzungen

Notwendige Custom Resource Definitions:
```
kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/keycloaks.k8s.keycloak.org-v1.yml --server-side
```
```
kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/keycloakrealmimports.k8s.keycloak.org-v1.yml --server-side
```

### Installation

Erstelle einen `Namespace` für den Operator:
```
kubectl create namespace keycloak
```

Installiere den Operator in den `keycloak` Namespace:
```
kubectl -n keycloak apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/kubernetes.yml --server-side
```

>⚠️ <span style='color:#DDAA00'>Achtung!</span>
>
>Der Namespace für den Operator kann frei gewählt werden, jedoch verändern sich die notwendigen Befehle für die Installation etwas:
>```
>kubectl create namespace custom-namespace
>
>kubectl -n custom-namespace apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.5.2/kubernetes/kubernetes.yml
>
>kubectl patch clusterrolebinding keycloak-operator-clusterrole-binding --type='json' -p='[{"op": "replace", "path": "/subjects/0/namespace", "value":"custom-namespace"}]'
>
># if you have existing keycloaks, restart the operator after patching the clusterrolebinding
>kubectl rollout restart -n custom-namespace Deployment/keycloak-operator
>```



### Ingress

### TLS Zertifikat und Key

## 2. Keycloak Setup

### Konfiguration des Hostname