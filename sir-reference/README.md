# GitOps-by-DevOpsMolvi

## What is GitOps?

GitOps is a DevOps practice where Git is the single source of truth for infrastructure. GitOps stores all project infrastructure in Git repositories. In other words, GitOps is used to manage the entire infrastructure and application lifecycle through Git repositories.

## GitOps tools

There are a number of GitOps tools but I would like to mention the most frequently used tool and it is **ArgoCD**.

## What is ArgoCD?

Argo CD is a Kubernetes-native continuous deployment tool. ArgoCD is also known as the CD [continuous delivery] tool for Kubernetes. ArgoCD is a powerful GitOps tool that synchronizes the Kubernetes resources with the Git repositories. When ArgoCD's automatic sync policy is enabled, as soon as we push the change to the GitHub repository, ArgoCD will detect the update and automatically apply it to our Kubernetes cluster.

## Create a Kubernetes Cluster on AWS using EKS(Auto-mode)

It's pretty easy and straight-forward to create a Kubernetes Cluster on EKS using Auto-mode. Once created, open the Cloud Shell within the AWS console and run the following command:

`aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>`

In my case, I have run the following command:

`aws eks update-kubeconfig --region us-east-1 --name devopsmolvi-eks`

Now I can see the worker nodes of my EKS K8s cluster:

<img width="968" height="85" alt="image" src="https://github.com/user-attachments/assets/a24ef2d0-44a7-4a59-9e7f-8cc071f3578f" />

## How to Install ArgoCD on K8s Cluster?

1. First of all, create a Namespace for ArgoCD

`kubectl create namespace argocd`

2. We can install ArgoCD with the following command using the official installation manifest:

`kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`

The pods are running in the argocd namespace.

<img width="923" height="160" alt="image" src="https://github.com/user-attachments/assets/af80dd00-d64d-4a52-a69d-0dec8b1bc21e" />

By default, ArgoCD service is available internally on ClusterIP, it means it is reachable inside the K8s cluster:

`argocd-server                             ClusterIP   10.100.251.116   <none>        80/TCP,443/TCP               9m35s`

<img width="1080" height="174" alt="image" src="https://github.com/user-attachments/assets/1e096552-c283-49e0-9cd1-6db9ac877fd0" />

3. Now we are going to change it from ClusterIP to Loadbalancer so that we can access it externally over the internet using the following patch service command:

`kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'`

ArgoCD is now running on AWS ELB:

<img width="1468" height="177" alt="image" src="https://github.com/user-attachments/assets/de3a51cb-0182-4170-ba98-a19fb58a4e8e" />

## How to Install ArgoCD CLI?

It is strongly recommended to install the ArgoCD CLI though its optional but DevOps Engineers recommend to have it.

`curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64`
`sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd`
`rm argocd-linux-amd64`

ArgoCD CLI should be installed.

<img width="881" height="158" alt="image" src="https://github.com/user-attachments/assets/2d363c74-4d2b-4712-a6f9-0ffe0853a949" />

## How to access the ArgoCD UI?

We have deployed ArgoCD on our EKS Cluster and its accessible on the AWS loadbalancer. We just need to use the ELB URL to access it in the browser, make sure to have the required ports open in the security group like 8080, 443 etc.

<img width="1776" height="777" alt="image" src="https://github.com/user-attachments/assets/48737ea0-1276-4b37-a60f-adb6147bdd52" />

## How to Set the ArgoCD admin user and password?

We need to run the following command to get the password for our admin user to login to ArgoCD UI.

`kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo`

We should get the password in the plain-text and use it to login in ArgoCD.

<img width="1395" height="739" alt="image" src="https://github.com/user-attachments/assets/cbcac56a-aaa3-43aa-a3e2-5a629d9c3ce1" />



