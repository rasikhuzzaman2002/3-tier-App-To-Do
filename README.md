# 🚀 Highly Available Three-Tier Application on AWS EKS with End-to-End DevSecOps CI/CD & Monitoring

[![AWS](https://shields.io)](https://amazon.com)
[![Kubernetes](https://shields.io)](https://kubernetes.io)
[![Jenkins](https://shields.io)](https://jenkins.io)
[![SonarQube](https://shields.io)](https://sonarsource.com)
[![Prometheus & Grafana](https://shields.io)](https://grafana.com)

## 📌 Project Overview
This project demonstrates an end-to-end **DevSecOps CI/CD pipeline** and production-grade deployment of a containerized **Three-Tier Web Application (React, Node.js, MongoDB)** on **Amazon EKS (Kubernetes)**. It covers secure infrastructure setup, multi-stage Docker optimization, automated code quality gates, persistent EBS storage, HTTPS domain routing, and real-time cluster observability.

---

## 🏗️ Architecture & Workflow
```text
Developer (Git/GitHub) 
       │
       ▼ (Webhook Trigger)
Jenkins CI/CD Pipeline (EC2 Control Server with Least-Privilege IAM Role)
  ├── 1. Git Checkout
  ├── 2. SonarQube Static Code Analysis & Quality Gate
  ├── 3. NPM Build & Multi-Stage Docker Image Build (~60% Size Reduction)
  ├── 4. Push Versioned Images to DockerHub
  └── 5. Zero-Downtime Rolling Deployment to AWS EKS
             │
             ▼
AWS EKS Cluster (Managed Node Group)
  ├── Frontend Tier: React + Nginx Reverse Proxy
  ├── Backend Tier: Node.js REST API
  └── Database Tier: MongoDB + AWS EBS CSI Driver (gp3 StorageClass & PVC)
             │
             ├──► Monitoring: Prometheus & Grafana (via Helm in monitoring namespace)
             └──► Traffic & SSL: Classic Load Balancer (ELB) + AWS ACM (HTTPS 443) + Route 53 Alias
```

---

## 🛠️ Tech Stack & Tools
* **Cloud & Networking:** AWS EC2, VPC, AWS EKS, Classic Load Balancer (ELB), Route 53, AWS Certificate Manager (ACM), IAM OIDC
* **Containerization & Storage:** Docker (Multi-Stage Builds), DockerHub, Kubernetes, Helm, AWS EBS CSI Driver (`gp3`)
* **CI/CD & DevSecOps:** Git, GitHub (Webhooks), Jenkins, SonarQube
* **Application Stack:** React (Frontend + Nginx), Node.js (Backend), MongoDB (Database)
* **Observability:** Prometheus, Grafana

---

## ✨ Key Implementation Highlights
1. **Hardened Control Server & IAM Security:** Provisioned an Ubuntu EC2 control server configured with a least-privilege IAM role and strict Security Groups for SSH, HTTP/HTTPS, Jenkins, SonarQube, Prometheus, and Grafana.
2. **Container Optimization (~60% Size Reduction):** Authored custom multi-stage Dockerfiles for the React frontend (using Nginx as a reverse proxy), Node.js backend, and MongoDB to streamline internal API routing and reduce attack surface.
3. **Persistent Stateful Storage on EKS:** Configured IAM OIDC provider and deployed the **AWS EBS CSI Driver** with a custom `gp3` `StorageClass` and Persistent Volume Claims (`PVC`) to ensure durable MongoDB data across pod restarts.
4. **5-Stage Automated DevSecOps Pipeline:** Built a declarative Jenkins pipeline triggered via GitHub webhooks enforcing SonarQube Quality Gates before building, pushing to DockerHub, and executing zero-downtime EKS rollouts.
5. **HTTPS Security & Observability:** Secured custom domain traffic via Route 53 Alias records and an AWS ACM SSL/TLS certificate on the ELB HTTPS (Port 443) listener, while deploying Prometheus and Grafana via Helm for live cluster metrics.

---

## 📂 Repository Structure
```text
├── frontend/               # React source code & Multi-stage Dockerfile + Nginx config
├── backend/                # Node.js API source code & Dockerfile
├── k8s-manifests/          # Kubernetes Deployments, Services, StorageClass, PVCs
├── Jenkinsfile             # 5-stage DevSecOps CI/CD pipeline script
└── README.md               # Project documentation
```

---

## 👤 Author
**Rasikhuz Zaman**  
* **LinkedIn:** [linkedin.com/in/rasikhuz-zaman](https://linkedin.com)  
* **GitHub:** [github.com/rasikhuzzaman2002](https://github.com)
