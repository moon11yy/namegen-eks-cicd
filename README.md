# Random Name Generator and Saver on Amazon EKS

## Project Overview

This project demonstrates a complete CI/CD pipeline for deploying a containerized Node.js application to Amazon Elastic Kubernetes Service (EKS).

The application generates random names, stores them in a MongoDB database, and displays all saved names through a web interface.

The infrastructure includes Amazon EKS Auto Mode, Amazon ECR, GitHub Actions, a Network Load Balancer (NLB), MongoDB StatefulSet with persistent storage, and Kubernetes manifests.

---

## Architecture

![Architecture](diagram/diagram.png)

---

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EKS (Auto Mode)
- Amazon ECR
- Amazon EBS
- Network Load Balancer (NLB)
- Kubernetes
- Docker
- GitHub Actions
- Node.js
- MongoDB 3.6
- eksctl

---

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── diagram/
│   ├── architecture.drawio
│   └── architecture.png
│
├── eksctl/
│   └── cluster.yaml
│
├── k8s/
│   ├── namespace.yaml
│   ├── storageclass.yaml
│   ├── mongodb-secret.yaml
│   ├── mongodb-service.yaml
│   ├── mongodb-init-configmap.yaml
│   ├── mongodb-statefulset.yaml
│   ├── app-deployment.yaml
│   └── app-service.yaml
│
├── screenshots/
│
├── Dockerfile
├── package.json
├── README.md
└── ...
```

---

## Infrastructure

The Kubernetes cluster was provisioned using **eksctl** with **Amazon EKS Auto Mode**.

Resources deployed:

- Amazon EKS Cluster
- Amazon ECR Repository
- Amazon EBS Persistent Volume
- Kubernetes Namespace
- MongoDB StatefulSet
- Node.js Deployment
- Kubernetes Services
- Network Load Balancer

---

## Kubernetes Resources

### Application

- Deployment
- 2 Replicas
- LoadBalancer Service

### Database

- MongoDB 3.6
- StatefulSet
- Persistent Volume Claim
- Amazon EBS Storage

---

## CI/CD Pipeline

The project uses GitHub Actions for Continuous Integration and Continuous Deployment.

Pipeline workflow:

1. Developer pushes code to GitHub.
2. Developer manually triggers the GitHub Actions workflow.
3. Docker image is built.
4. Image is pushed to Amazon ECR.
5. kubectl connects to Amazon EKS.
6. Deployment image is updated.
7. Kubernetes performs a rolling update.

The workflow authenticates to AWS using GitHub OIDC without storing long-term AWS credentials.

---

## Secrets Management

### MongoDB Credentials

The `.env` and `k8s/mongodb-secret.yaml` files included in this
repository contain demonstration values only.

These values are provided as configuration templates and must
be replaced with strong, unique credentials before deployment.

Real credentials must never be committed to GitHub.

### Local Environment

Update the local `.env` file with your own MongoDB credentials.

Ensure that any file containing real credentials is excluded
from Git version control.

### Kubernetes Secrets

The application retrieves MongoDB credentials through a
Kubernetes Secret named `mongodb-secret` in the `namegen`
namespace.

Create the namespace:

```bash
kubectl apply -f k8s/namespace.yaml
```

Configure the MongoDB Secret using your own credentials.

The Secret must contain the following keys:

- `MONGO_USERNAME`
- `MONGO_PASSWORD`
- `MONGODB_URL`

Ensure that the MongoDB connection string contains the same
username and password configured for the database.

Apply the configured Secret securely before deploying
the application.

Do not apply the demonstration Secret with its default
credentials to a production environment.

### AWS Authentication

GitHub Actions authenticates to AWS using OpenID Connect (OIDC).

The workflow assumes an AWS IAM Role and obtains temporary
credentials without storing permanent AWS Access Keys
in GitHub.

### Security Best Practices

- Never commit real credentials to GitHub.
- Use strong and unique database passwords.
- Follow the principle of least privilege.
- Rotate credentials periodically.
- Restrict access to Kubernetes Secrets using RBAC.
- Use AWS Secrets Manager for production environments.
- Enable encryption at rest for sensitive data.

Kubernetes Secrets are not a substitute for a dedicated
secrets management solution.

---

## Deployment

Provision the cluster:

```bash
eksctl create cluster -f eksctl/cluster.yaml
```

Deploy Kubernetes resources:

```bash
kubectl apply -f k8s/
```

Verify resources:

```bash
kubectl get pods -n namegen
kubectl get svc -n namegen
kubectl get pvc -n namegen
```

---

## Screenshots

### Amazon EKS

![EKS](screenshots/01-eks-cluster-overview.png)

### Kubernetes Nodes

![Nodes](screenshots/02-kubernetes-nodes.png)

### Running Pods

![Pods](screenshots/03-kubernetes-pods.png)

### Kubernetes Services

![Services](screenshots/04-kubernetes-services.png)

### Persistent Volumes

![PVC](screenshots/05-persistent-volumes.png)

### Amazon EBS

![EBS](screenshots/06-amazon-ebs-volume.png)

### Network Load Balancer

![NLB](screenshots/07-network-load-balancer.png)

### Amazon ECR

![ECR](screenshots/08-amazon-ecr-repository.png)

### GitHub Actions Workflow

![Workflow](screenshots/09-github-actions-workflow.png)

### Successful Deployment

![Success](screenshots/10-github-actions-success.png)

### Running Application

![Application](screenshots/11-running-application.png)

---

## Features

- Fully containerized application
- Automated CI/CD pipeline
- Kubernetes rolling updates
- Persistent MongoDB storage
- Network Load Balancer exposure
- GitHub OIDC authentication
- Infrastructure deployed on Amazon EKS Auto Mode

---

## Result

The application is automatically built and deployed when
the GitHub Actions workflow is manually triggered.

The deployment includes:

- Amazon EKS
- Amazon ECR
- Amazon EBS
- MongoDB StatefulSet
- Kubernetes LoadBalancer Service
- GitHub Actions CI/CD

The application is accessible through an AWS Network Load Balancer and stores data persistently using Amazon EBS.
