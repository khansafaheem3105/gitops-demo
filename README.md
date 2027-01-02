cd ~/gitops-work/gitops-demo
mkdir -p elk-lab
cat > elk-lab/README.md <<'EOF'
# Elasticsearch + Kibana on Amazon EKS

A single-node search and visualisation stack on EKS Auto Mode, built as a DevOps course lab.

## Architecture
Browser -> AWS Network Load Balancer (IP restricted) -> Kibana -> Elasticsearch -> EBS gp3 volume

## Files
| File | What it creates |
|---|---|
| elasticsearch.yaml | es-gp3 StorageClass, headless Service, StatefulSet with 5Gi volume |
| kibana.yaml | Kibana Deployment and LoadBalancer Service |

## Deploy
Set your public IP in kibana.yaml, then:

```bash
kubectl create namespace khansa-elk
kubectl apply -f elasticsearch.yaml
kubectl rollout status statefulset/elasticsearch -n khansa-elk
kubectl apply -f kibana.yaml
kubectl get svc kibana -n khansa-elk
```

## Verify
```bash
kubectl get pods,pvc,svc -n khansa-elk
kubectl exec -n khansa-elk elasticsearch-0 -- curl -s "http://localhost:9200/_cluster/health?pretty"
```
Yellow is normal on a single node because replicas cannot be assigned.

## My changes for EKS Auto Mode
- Used the ebs.csi.eks.amazonaws.com provisioner
- Used an internet-facing NLB (eks.amazonaws.com/nlb)
- Deployed in my own namespace, khansa-elk

## Problems I solved
- Public IP changed: updated loadBalancerSourceRanges
- Page not loading: a wrong proxy setting on my laptop

## Cleanup
```bash
kubectl delete namespace khansa-elk
kubectl delete storageclass es-gp3
```

## Security note
Lab only: Elasticsearch security is disabled and Kibana uses plain HTTP.
