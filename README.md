# 🚀 Kubernetes Project

This project shows how to deploy a complete application on **Kubernetes** using different YAML files.  
It covers all key resources — Pod, Deployment, Service, Ingress, and Persistent Storage. ⚙️☁️

---

## 📂 Files Overview

- **pod.yaml** → Runs a single container of the app.  
- **deployment.yaml** → Manages multiple pods (scaling & updates).  
- **service.yaml** → Exposes the app internally or externally.  
- **persistent-volume.yaml** → Defines cluster storage.  
- **persistent-volume-claim.yaml** → Requests storage for the app.  
- **ingress.yaml** → Routes external traffic to the app.  

---

## ⚡ Apply Order
kubectl apply -f persistent-volume.yaml
kubectl apply -f persistent-volume-claim.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
