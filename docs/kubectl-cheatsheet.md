# Kubectl CheatSheet

## Deploiement

kubectl apply -f k8s/

## Etat

kubectl get pods -n hello-app
kubectl get svc -n hello-app
kubectl get ingress -n hello-app

## Logs

kubectl logs -n hello-app <pod>

## Debug

kubectl exec -it -n hello-app <pod> -- sh
