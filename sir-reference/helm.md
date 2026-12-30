# Helm

This file contains helm commands and other info about Helm.

`helm repo add prometheus-community https://prometheus-community.github.io/helm-charts`

`helm repo add grafana https://grafana.github.io/helm-charts`

`helm repo update`

`helm repo list`

`helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring`

## Prometheus is Installed

```
root@ip-172-31-7-183:~# kubectl get svc -n monitoring
NAME                                      TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
alertmanager-operated                     ClusterIP   None             <none>        9093/TCP,9094/TCP,9094/UDP   7m43s
prometheus-grafana                        ClusterIP   172.20.103.86    <none>        80/TCP                       7m49s
prometheus-kube-prometheus-alertmanager   ClusterIP   172.20.88.34     <none>        9093/TCP,8080/TCP            7m49s
prometheus-kube-prometheus-operator       ClusterIP   172.20.106.34    <none>        443/TCP                      7m49s
prometheus-kube-prometheus-prometheus     ClusterIP   172.20.120.224   <none>        9090/TCP,8080/TCP            7m49s
prometheus-kube-state-metrics             ClusterIP   172.20.243.51    <none>        8080/TCP                     7m49s
prometheus-operated                       ClusterIP   None             <none>        9090/TCP                     7m43s
prometheus-prometheus-node-exporter       ClusterIP   172.20.137.239   <none>        9100/TCP                     7m49s 
```

## Patch Grafana Service Type to Loadbalancer

`kubectl patch svc prometheus-grafana -n monitoring -p '{"spec": {"type": "LoadBalancer"}}'`

Prom

```
root@ip-172-31-7-183:~# kubectl get svc -n monitoring
NAME                                      TYPE           CLUSTER-IP       EXTERNAL-IP                                                              PORT(S)                      AGE
alertmanager-operated                     ClusterIP      None             <none>                                                                   9093/TCP,9094/TCP,9094/UDP   8m15s
prometheus-grafana                        LoadBalancer   172.20.103.86    aff569173bdba4339a6d695fe0172c15-523679276.us-west-2.elb.amazonaws.com   80:32555/TCP                 8m21s
prometheus-kube-prometheus-alertmanager   ClusterIP      172.20.88.34     <none>                                                                   9093/TCP,8080/TCP            8m21s
prometheus-kube-prometheus-operator       ClusterIP      172.20.106.34    <none>                                                                   443/TCP                      8m21s
prometheus-kube-prometheus-prometheus     ClusterIP      172.20.120.224   <none>                                                                   9090/TCP,8080/TCP            8m21s
prometheus-kube-state-metrics             ClusterIP      172.20.243.51    <none>                                                                   8080/TCP                     8m21s
prometheus-operated                       ClusterIP      None             <none>                                                                   9090/TCP                     8m15s
prometheus-prometheus-node-exporter       ClusterIP      172.20.137.239   <none>                                                                   9100/TCP                     8m21s
```


