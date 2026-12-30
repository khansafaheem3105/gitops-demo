# Important Notes & Runtime Commands

Configure the AWS user credentials:

`aws configure`

We can connect with our EKS using Kubernetes CLI with the help of following command:

`aws eks update-kubeconfig --name mycluster_name --region myregion`

The following command displays which Kubernetes cluster we are connected with:

`kubectl config current-context` 

The following command restarts the running Kubernetes Deployment named metrics-server in the kube-system namespace.

`kubectl rollout restart deployment metrics-server -n kube-system`
