# Architecture Kubernetes – Hello App

## Diagramme

Client → Ingress → Service → Deployment → Pods → Application (Flask)

Le Deployment inclut :

* probes (liveness/readiness)
* autoscaling HPA
* configMap & secret
* 2 replicas minimum

## Flux

1. Client → Ingress
2. Ingress → Service
3. Service → Pods
4. HPA ajuste selon CPU
