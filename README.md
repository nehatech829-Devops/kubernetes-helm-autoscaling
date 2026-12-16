# Kubernetes Helm Autoscaling Project

## Project Overview

This project demonstrates how to deploy and manage a containerized Nginx application on Kubernetes using Helm.

The application is deployed on a local Kubernetes cluster created with KIND (Kubernetes in Docker). Helm is used to manage Kubernetes resources, and Horizontal Pod Autoscaler (HPA) automatically adjusts the number of application pods based on CPU utilization.

The main objective is to understand Kubernetes deployments, Helm charts, resource management, and automatic scaling.

## Architecture

```text
              Developer
                  |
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
             Kubernetes
               Service
                  |
             NodePort 30081
                  |
              Application

          Horizontal Pod Autoscaler
                  |
             CPU Monitoring
                  |
          Automatic Pod Scaling
             (2 to 5 replicas)
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| KIND | Local Kubernetes cluster |
| Helm | Kubernetes package management |
| Docker | Container runtime |
| Nginx | Web application |
| Metrics Server | Collects resource metrics |
| HPA | Automatic pod scaling |
| kubectl | Kubernetes management CLI |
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

## Implementation Steps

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

Configured HPA with the following settings:

| Configuration | Value |
|---|---|
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| Target CPU utilization | 50% |

Check HPA:

```bash
kubectl get hpa
```

### 7. Test Automatic Scaling

Generated CPU load to test the autoscaling functionality.

Monitored HPA:

```bash
kubectl get hpa
```

Monitored pods:

```bash
kubectl get pods -w
```

**Scaling results:**

| Test | Replicas |
|---|---:|
| Initial deployment | 2 |
| During CPU load | 4 |
| Maximum scaling | 5 |
| After stopping CPU load | 2 |

Successfully tested scale-up and scale-down behavior.

## Challenges Faced

1. **KIND Cluster Setup:** Configured a local Kubernetes environment using Docker.
2. **Metrics Server:** Faced kubelet TLS verification issues and configured the local lab workaround.
3. **HPA Metrics:** Learned that HPA requires resource metrics to calculate CPU utilization.
4. **Helm Templates:** Understood how values.yaml provides configurable values to Kubernetes templates.
5. **Autoscaling:** Tested CPU-based scaling and observed pods increasing and decreasing automatically.
6. **AWS EKS Experiment:** Attempted to create an AWS EKS cluster, but managed nodegroup creation timed out. The incomplete EKS resources were subsequently cleaned up.

## Key Learnings

- Kubernetes cluster management using KIND.
- Creating and managing Deployments and Services.
- Helm chart structure and template management.
- Kubernetes resource requests and limits.
- Configuring Horizontal Pod Autoscaler.
- Monitoring CPU utilization using Metrics Server.
- Testing automatic scaling under CPU load.
- Understanding the difference between local Kubernetes and managed Kubernetes services.

## Future Improvements

- Deploy the application on AWS EKS.
- Configure an Ingress Controller.
- Integrate Prometheus and Grafana.
- Implement CI/CD using GitHub Actions.
- Add application health checks and monitoring.

## Conclusion

Successfully built and tested a Kubernetes application deployment using Helm and Horizontal Pod Autoscaler.

This project provided practical experience with Kubernetes orchestration, Helm-based deployments, resource monitoring, and automatic scaling.

**Project Type:** DevOps / Kubernetes / Container Orchestration

**Environment:** Local Kubernetes using KIND

**Cloud Deployment:** AWS EKS attempted; not completed.
