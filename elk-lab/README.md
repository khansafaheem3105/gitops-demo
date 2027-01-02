# Elasticsearch + Kibana on Amazon EKS

Single-node search and visualisation stack on EKS Auto Mode (DevOps course lab).

## Files
- elasticsearch.yaml: StorageClass, headless Service, StatefulSet (5Gi volume)
- kibana.yaml: Deployment and IP-restricted LoadBalancer Service

## Deploy
Set your public IP in kibana.yaml, then:

    kubectl create namespace khansa-elk
    kubectl apply -f elasticsearch.yaml
    kubectl apply -f kibana.yaml
    kubectl get pods,pvc,svc -n khansa-elk

## Note
Lab setup only: security is disabled and Kibana uses plain HTTP.

Reference: https://github.com/mohdkamran12/elastic-argocd
