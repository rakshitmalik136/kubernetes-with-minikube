# 🚀 Kubernetes Deployment with Minikube

## 📌 Project Overview
This project demonstrates deploying and managing a containerized application on a **local Kubernetes cluster** using **Minikube**.  
It covers creating a deployment, exposing it via a service, scaling the application, and verifying the deployment.

---

## 🛠 Tools & Technologies
- **Minikube** – Local Kubernetes cluster
- **kubectl** – Kubernetes CLI
- **Docker** – For container images
- **YAML** – Configuration files

---

## ⚙️ Setup Instructions

### 1️⃣ Start Minikube
```bash
minikube start
```

---

### 2️⃣ Create Deployment
Prepare `deployment.yaml`:
Apply it:
```bash
kubectl apply -f deployment.yaml
```

---

### 3️⃣ Expose the Deployment
Prepare `service.yaml`:
Apply it:
```bash
kubectl apply -f service.yaml
```

---

### 4️⃣ Verify the Deployment
```bash
kubectl get pods
kubectl get svc
```

---

### 5️⃣ Access the Application
Get the service URL:
```bash
minikube service nginx-service
```

---

### 6️⃣ Scale the Deployment
```bash
kubectl scale deployment nginx-deployment --replicas=5
```

---

## 🧹 Cleanup
To stop the cluster:
```bash
minikube stop
```
To delete the cluster completely:
```bash
minikube delete
```

---

## 📸 Screenshots
***Web Browser Output***
![Web Browser Output](screenshots/browser_output.png)

***Pods & Services***
![Pods & Services](screenshots/pods-&-svc.png)


---

## 🎯 Outcome
- Learned Kubernetes basics
- Created deployments & services using YAML
- Scaled applications in real-time
- Managed local Kubernetes clusters with Minikube
