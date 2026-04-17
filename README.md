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

## Deployment Verification

The Kubernetes application was successfully deployed and verified using Minikube.

---

### Pods Verification

The following command was used to verify running pods:

```bash
kubectl get pods -l app=nginx
```

### Service Verification

The service was verified using:
```bash
kubectl get svc nginx-service
```

### Application Access

The application was accessed using:
```bash
minikube service nginx-service --url
```
Due to WSL environment limitations, the browser did not open automatically.
The URL was manually accessed in the browser.

### Scaling the Deployment

The deployment was scaled using:
```bash
kubectl scale deployment nginx-deployment --replicas=4
```
This resulted in multiple pods running successfully.

## Screenshots
![Pods](./screenshots/pods.png)
![Service](./screenshots/service.png)
![Browser](./screenshots/browser.png)

## Learning Outcome
- learned Kubernetes basics
- deployed application using YAML
- exposed service using NodePort
- scaled deployments dynamically

## Author
Abdul Raheman
