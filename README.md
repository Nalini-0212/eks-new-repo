## 🚀 Production-Grade Three-Tier Application on AWS EKS

A production-grade cloud-native application deployed on Amazon EKS using Terraform, Docker, Kubernetes, Cilium, Hubble, PostgreSQL, AWS Load Balancer Controller, HPA, VPA, KEDA, and Cluster Autoscaler.
This project demonstrates real-world DevOps practices including Infrastructure as Code (IaC), containerization, Kubernetes orchestration, networking, security, observability, storage management, high availability, and autoscaling.

## 🔗 Repository
https://github.com/Nalini-0212/eks-new-repo

## 🌟 Project Highlights
# End-to-End Production AWS EKS Platform
# Infrastructure as Code using Terraform
# React + Node.js + PostgreSQL Three-Tier Application
# Docker & Amazon ECR Integration
# Cilium eBPF Networking
# Hubble Network Observability
# AWS Application Load Balancer
# Kubernetes Network Policies
# Horizontal Pod Autoscaler (HPA)
# Vertical Pod Autoscaler (VPA)
# KEDA Event-Driven Autoscaling
# Cluster Autoscaler
# Pod Anti-Affinity
# Pod Disruption Budgets
# Stateful PostgreSQL Workloads
# Persistent Storage using EBS CSI Driver
# Production Troubleshooting Scenarios

## 📋 Project Overview
The application consists of:

Frontend (React + Nginx)
Backend API (Node.js + Express)
PostgreSQL Database
Background Worker Service
The entire infrastructure and application stack is deployed on AWS using industry-standard DevOps tools and best practices.

## 🏗️ Architecture
                     Internet Users
                            │
                            ▼
                AWS Application Load Balancer
                            │
                            ▼
                  Frontend (React + Nginx)
                            │
                            ▼
                  Backend API (Node.js)
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
     PostgreSQL Database             Worker Service
            │
            ▼
       AWS EBS Storage
## 🛠 Technology Stack
Cloud
AWS
Infrastructure as Code
Terraform
S3 Remote Backend
DynamoDB State Locking
Containerization
Docker
Amazon ECR
Kubernetes
Amazon EKS
Deployments
Services
StatefulSets
Ingress
ConfigMaps
Secrets
Networking & Security
Cilium
Hubble
AWS Load Balancer Controller
AWS Application Load Balancer
Cilium Network Policies
Database
PostgreSQL
Storage
AWS EBS CSI Driver
Persistent Volumes
Persistent Volume Claims
Autoscaling
Horizontal Pod Autoscaler (HPA)
Vertical Pod Autoscaler (VPA)
KEDA
Cluster Autoscaler
Monitoring & Observability
Hubble
Metrics Server
# ☁️ Infrastructure Provisioned Using Terraform
The following resources are created using Terraform:

Networking
VPC
Public Subnets
Private Subnets
Route Tables
Internet Gateway
NAT Gateway
EKS
Amazon EKS Cluster
Managed Node Groups
IAM Roles
OIDC Provider
Container Registry
Amazon ECR Repositories
Terraform Backend
S3 Bucket
DynamoDB Table
# 📦 Application Components
Frontend
Technology:

React
Nginx
Features:

Single Page Application
Dockerized Deployment
Readiness Probes
Liveness Probes
HPA Enabled
Pod Anti-Affinity
Backend
Technology:

Node.js
Express.js
Features:

REST APIs
Database Connectivity
Readiness Probes
Liveness Probes
HPA Enabled
Pod Anti-Affinity
Worker
Technology:

Node.js
Features:

Background Processing
Queue Driven Workloads
KEDA Autoscaling
PostgreSQL
Features:

StatefulSet Deployment
Persistent Storage
EBS Volumes
Kubernetes Secrets
# 🚢 Containerization
Docker images are built for:

Frontend
Backend
Worker
Images are pushed to Amazon ECR and deployed into Amazon EKS.

## ☸ Kubernetes Features Implemented
Workloads
Deployments
StatefulSets
Services
ClusterIP
NodePort
Storage
Storage Classes
Persistent Volumes
Persistent Volume Claims
Application Health
Readiness Probes
Liveness Probes
High Availability
Pod Anti-Affinity
Pod Disruption Budgets
## 🌐 Cilium Networking
Cilium is deployed as the Kubernetes CNI.

Features:

eBPF-Based Networking
Advanced Security
High Performance
Network Policy Enforcement
Deep Network Visibility
## 🔍 Hubble Observability
Hubble is deployed for visualization and troubleshooting of network traffic.

Capabilities:

Pod-to-Pod Traffic Visibility
Network Flow Monitoring
Security Policy Validation
Troubleshooting Connectivity Issues
Example Communication Flows:

Frontend → Backend

Backend → PostgreSQL

Worker → PostgreSQL
## 🔐 Network Policies
Implemented using Cilium.

Allowed Traffic:

Frontend → Backend

Backend → PostgreSQL

Worker → PostgreSQL
Denied Traffic:

Unauthorized Pod → Any Application
Benefits:

Zero Trust Networking
Traffic Segmentation
Reduced Attack Surface
## 💾 Persistent Storage
Storage is provided using:

AWS EBS CSI Driver
Dynamic Volume Provisioning
Used For:

PostgreSQL StatefulSet
Benefits:

Persistent Data
Automatic Volume Provisioning
Stateful Workload Support
## 🌍 AWS Load Balancer Controller
Implemented:

AWS Load Balancer Controller
AWS Application Load Balancer
Benefits:

Layer 7 Routing
Native AWS Integration
External Application Access
## 🚀 Ingress Configuration
Traffic Flow:

Internet
   ↓
AWS ALB
   ↓
Frontend Service
   ↓
Backend Service
Features:

Path Routing
Health Checks
External Access
## 📈 Horizontal Pod Autoscaler (HPA)
Configured For:

Frontend
Backend
Metric:

CPU Utilization
Load Test Result:

Backend scaled from 2 Pods to 15 Pods automatically.
## 📊 Vertical Pod Autoscaler (VPA)
Generated Resource Recommendations:

CPU    : 63m

Memory : 250Mi
Benefits:

Better Resource Utilization
Cost Optimization
## ⚡ KEDA
Implemented for Worker Service.

Trigger:

PostgreSQL Queue Depth
Benefits:

Event Driven Scaling
Scale to Zero Capability
Efficient Resource Usage
## 📉 Cluster Autoscaler
Capabilities:

Automatic Node Provisioning
Automatic Node Removal
Scale Based On Unschedulable Pods
Benefits:

Reduced Operational Effort
Improved Reliability
Cost Optimization
## ✅ High Availability Features
Pod Anti-Affinity
Ensures application replicas are distributed across worker nodes.

Benefits:

Improved Availability
Better Fault Tolerance
Pod Disruption Budgets
Implemented for:

Frontend
Backend
Worker
PostgreSQL
Benefits:

Safe Maintenance Operations
Controlled Pod Evictions
## 🧪 Challenges Solved
EKS Connectivity Issues
Resolved cluster endpoint accessibility issues and restore kubectl access.

EBS CSI Driver Problems
Fixed storage provisioning failures caused by IAM permission configuration.

Cilium Networking Issues
Resolved pod communication issues caused by networking and security group configuration.

PostgreSQL StatefulSet Challenges
Troubleshot:

PVC Binding
Storage Classes
Volume Provisioning
ALB 504 Gateway Timeout
Issue:

Target Group Unhealthy
Backend Unreachable
Solution:

Changed Target Type from IP to Instance
Converted Services to NodePort
Result:

Healthy Targets
Successful Application Access
## 📸 Screenshots
Add screenshots for:

AWS Architecture Diagram
Terraform Apply Output
EKS Cluster
Managed Node Groups
ECR Repositories
Application Home Page
Backend API Response
PostgreSQL StatefulSet
Cilium Status
Hubble Dashboard
Network Policy Validation
AWS ALB
HPA Scaling
VPA Recommendations
KEDA Scaling
Cluster Autoscaler
Pod Anti-Affinity Validation
Pod Disruption Budget Validation
## 🚀 Future Enhancements
ArgoCD (GitOps)
Istio Service Mesh
Gateway API
Kyverno
Velero
Prometheus
Grafana
Loki
Karpenter
External Secrets Operator
AWS WAF
Falco
Trivy
## 🏆 Key Achievements
✅ Infrastructure as Code using Terraform

✅ Production AWS EKS Platform

✅ Dockerized Three-Tier Application

✅ PostgreSQL Stateful Workloads

✅ Cilium eBPF Networking

✅ Hubble Observability

✅ Cilium Network Policies

✅ AWS ALB Integration

✅ Horizontal Pod Autoscaler

✅ Vertical Pod Autoscaler

✅ KEDA Event-Driven Scaling

✅ Cluster Autoscaler

✅ Pod Anti-Affinity

✅ Pod Disruption Budgets

✅ AWS EBS CSI Storage

✅ Real Production Troubleshooting Experience

## 👤 Author
Nalini Selvaraj

Senior Consultant | DevOps Engineer | Cloud & Kubernetes Enthusiast

Skills Demonstrated
AWS
Terraform
Docker
Kubernetes
Amazon EKS
PostgreSQL
Cilium
Hubble
GitHub
DevOps
Cloud Networking
Security
Autoscaling
Observability
Production Troubleshooting
## ⭐ If you found this project useful, please give the repository a Star.
