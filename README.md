# Kubernetes Helm Autoscaling Project

## Project Overview

This project demonstrates how to deploy and manage a containerized Nginx application on Kubernetes using Helm and Horizontal Pod Autoscaler (HPA).

The project includes two practical implementations:

- **Local Kubernetes:** KIND cluster with Helm-based deployment and autoscaling.
- **Cloud Kubernetes:** Amazon EKS deployment with CPU-based autoscaling.

The main objective is to understand Kubernetes deployments, Helm charts, resource management, cloud-based Kubernetes, and automatic scaling.

## Architecture

### Part 1: KIND + Helm Architecture

```text
Developer
    |
 Helm Chart
    |
    v
KIND Kubernetes Cluster
    |
 Deployment
    |
 Nginx Application
    |
 Kubernetes Service
    |
 NodePort 30081
    |
 Application Access

HPA --> CPU Monitoring --> Automatic Pod Scaling
                              (2 to 5 replicas)
```

### Part 2: AWS EKS Architecture

```text
Developer
    |
  eksctl
    |
    v
Amazon EKS Cluster
    |
Managed Node Group
    |
EC2 Worker Node
    |
Nginx Deployment
    |
Nginx Pods
    |
NodePort Service
    |
Application Access

Metrics Server
    |
    v
HPA --> CPU Monitoring
          |
    Automatic Pod Scaling
       (1 to 3 replicas)
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| KIND | Local Kubernetes cluster |
| Amazon EKS | Managed Kubernetes service |
| Helm | Kubernetes package management |
| Docker | Container runtime |
| Nginx | Web application |
| Metrics Server | Collects resource metrics |
| HPA | Automatic pod scaling |
| kubectl | Kubernetes management CLI |
| eksctl | EKS cluster management |
| AWS EC2 | Kubernetes worker node |
| YAML | Configuration files |

## Project Structure

```text
kubernetes-helm-autoscaling/
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── myapp/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── hpa.yaml
│
└── README.md
```

## Part 1: Local Kubernetes Deployment Using KIND and Helm

### 1. Create KIND Cluster

Created a local Kubernetes cluster using KIND.

```bash
kind create cluster --name devops-cluster
```

Verify the cluster:

```bash
kubectl get nodes
```

### 2. Create Kubernetes Deployment

Created a Deployment to run Nginx application pods.

Configuration:
- Container image: nginx:1.27
- Initial replicas: 2
- CPU request: 100m
- CPU limit: 500m
- Memory request: 64Mi
- Memory limit: 128Mi

### 3. Configure Kubernetes Service

Created a NodePort Service to expose the Nginx application.

```yaml
type: NodePort
nodePort: 30081
```

### 4. Create Helm Chart

Created a Helm chart named `myapp` to manage Kubernetes resources.

Helm chart includes:
- Deployment template
- Service template
- HPA template
- Configurable values through values.yaml

Installed the application using:

```bash
helm upgrade --install myapp-release ./myapp
```

Verify Helm release:

```bash
helm list
```

### 5. Install Metrics Server

Installed Metrics Server to collect CPU and memory usage from Kubernetes nodes and pods.

For the local KIND lab, the kubelet TLS verification workaround was used:

```text
--kubelet-insecure-tls
```

This setting was used only for the local learning environment.

Verify metrics:

```bash
kubectl top nodes
kubectl top pods
```

### 6. Configure Horizontal Pod Autoscaler

| Configuration | Value |
|---|---|
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| Target CPU utilization | 50% |

### 7. Test Automatic Scaling

Generated CPU load to test autoscaling.

**Scaling results:**

| Test | Replicas |
|---|---:|
| Initial deployment | 2 |
| During CPU load | 4 |
| Maximum scaling | 5 |
| After stopping CPU load | 2 |

Successfully tested scale-up and scale-down behavior.

## Part 2: AWS EKS Deployment and Autoscaling

### 1. Create Amazon EKS Cluster

Created an AWS EKS cluster using eksctl.

Configuration:
- Cluster name: neha-eks-cluster
- AWS Region: us-east-1
- Kubernetes version: 1.37
- Managed node group: neha-worker-group
- EC2 instance type: t3.small
- Worker nodes: 1

### 2. Verify Worker Node

Verified the worker node status using:

```bash
kubectl get nodes -o wide
```

Successfully connected to the EKS cluster and verified that the worker node was Ready.

### 3. Deploy Nginx Application

Created an Nginx Deployment:

```bash
kubectl create deployment nginx --image=nginx:1.27
```

Verified the pods:

```bash
kubectl get pods
```

### 4. Expose Application

Created a NodePort Service:

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

Accessed the application using Kubernetes port forwarding:

```bash
kubectl port-forward service/nginx 8081:80
```

Opened the application at:

```text
http://localhost:8081
```

Successfully accessed the Nginx welcome page.

### 5. Configure Resource Requests and Limits

Configured CPU and memory requests and limits:

```bash
kubectl set resources deployment nginx --requests=cpu=100m,memory=128Mi --limits=cpu=500m,memory=256Mi
```

### 6. Configure HPA

Created a Horizontal Pod Autoscaler:

```bash
kubectl autoscale deployment nginx --cpu-percent=50 --min=1 --max=3
```

HPA configuration:

| Configuration | Value |
|---|---|
| Minimum replicas | 1 |
| Maximum replicas | 3 |
| Target CPU utilization | 50% |

### 7. Test EKS Autoscaling

Generated application traffic using a BusyBox load generator.

Monitored autoscaling:

```bash
kubectl get hpa -w
```

**Observed results:**

| Test | Replicas |
|---|---:|
| Initial deployment | 1 |
| During CPU load | 2 |
| Maximum configured replicas | 3 |
| After stopping load | 1 |

Successfully verified automatic scale-up and scale-down on Amazon EKS.

### 8. AWS Resource Cleanup

After completing the practical, deleted the EKS cluster and managed node group to avoid unnecessary AWS charges.

```bash
eksctl delete cluster --region us-east-1 --name neha-eks-cluster
```

Verified cluster deletion and checked for remaining EC2 instances.

## Challenges Faced

1. KIND cluster setup and configuration.
2. Metrics Server kubelet TLS verification in the local environment.
3. Understanding CPU requests and limits for HPA.
4. Helm templates and configurable values.
5. EKS cluster and managed node group configuration.
6. Monitoring CPU utilization and observing automatic pod scaling.
7. AWS resource cleanup and cost management.

## Key Learnings

- Kubernetes cluster management using KIND and Amazon EKS.
- Creating and managing Deployments and Services.
- Helm chart structure and template management.
- Kubernetes resource requests and limits.
- Configuring Horizontal Pod Autoscaler.
- Monitoring CPU utilization using Metrics Server.
- Testing automatic scaling under CPU load.
- Understanding the difference between local Kubernetes and managed Kubernetes services.
- AWS EKS cluster creation and cleanup.

## Future Improvements

- Configure an Ingress Controller.
- Integrate Prometheus and Grafana.
- Implement CI/CD using GitHub Actions.
- Add application health checks and monitoring.

## Conclusion

Successfully implemented and tested Kubernetes application deployment and CPU-based autoscaling using Helm, KIND, and Amazon EKS.

This project provided practical experience with local and cloud-based Kubernetes environments, container orchestration, resource monitoring, and automatic pod scaling.

**Project Type:** DevOps / Kubernetes / Cloud Infrastructure

**Environment:** KIND and Amazon EKS

**Cloud Provider:** AWS

**Application:** Nginx

## Project Screenshots

### EKS Worker Nodes
![EKS Nodes](screenshots/eks-nodes.png)

### HPA Scale Up
![HPA Scale Up](screenshots/scale-up.png)

### HPA Scale Down
![HPA Scale Down](screenshots/scale-down.png)
