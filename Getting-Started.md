Welcome to the api2 docs.

Here are the instructions for setting up your instance, 

Deploy With Helm (Kubernetes)
This repo also includes a Helm chart at helm/api2.

Current defaults in helm/api2/values.yaml:

namespace: api2
api.image: api2studio/canopus-api:1.0.1
Prerequisites:

Kubernetes cluster access (kubectl configured)
Helm 3 installed
Install or upgrade:

helm upgrade --install api2 ./helm/api2 -n api2 --create-namespace
Check resources:

kubectl get pods -n api2
kubectl get svc -n api2
kubectl get ingress -n api2
View release status:

helm status api2 -n api2
helm list -n api2
Upgrade API image without editing files:

helm upgrade --install api2 ./helm/api2 -n api2 \
  --set api.image=api2studio/canopus-api:1.0.1
Rollback:

helm history api2 -n api2
helm rollback api2 <REVISION> -n api2
Uninstall:

helm uninstall api2 -n api2
