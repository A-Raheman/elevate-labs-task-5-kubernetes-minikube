# Elevate Labs Task 5 - Kubernetes with Minikube

## Objective
Deploy and manage applications in Kubernetes using Minikube.

## Tools Used
- Minikube
- kubectl
- Docker

## Project Overview
This project demonstrates deploying an Nginx application in a local Kubernetes cluster using YAML configuration files.

## Files
- deployment.yaml
- service.yaml
- README.md

## Deployment

```bash
kubectl apply -f deployment.yaml
```

## Service

```bash
kubectl apply -f service.yaml
```

## Verification

```bash
kubectl get pods
kubectl get svc
```

## Scaling

```bash
kubectl scale deployment nginx-deployment --replicas=4
```

## Access Application

```bash
minikube service nginx-service
```

## Learning Outcome
- learned Kubernetes basics
- deployed application using YAML
- exposed service using NodePort
- scaled deployments dynamically

## Author
Abdul Raheman
