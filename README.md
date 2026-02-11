# Blue-Green Deployment on Kubernetes using kOps (AWS)

This project demonstrates **Blue-Green Deployment strategy** on a Kubernetes cluster provisioned using **kOps on AWS**.  
The deployment ensures **zero downtime** while switching application versions.

---

## 🚀 Technologies Used

- AWS EC2
- AWS S3 (kOps State Store)
- Kubernetes (v1.32)
- kOps
- Docker
- Kubernetes Services & Deployments
- Blue-Green Deployment Strategy

---

## 🏗 Architecture Overview

- Kubernetes cluster created using **kOps**
- One control plane and two worker nodes
- Application deployed using **Blue and Green Deployments**
- Traffic managed via **Kubernetes LoadBalancer Service**

---

## 📦 Application Versions

| Version | Docker Image | Output |
|-------|-------------|--------|
| Blue  | trainerreyaz/ib-image | Login to HDFC Internet Banking |
| Green| trainerreyaz/mb-image | Login to HDFC Mobile Banking |

---

## ⚙️ Setup Steps

1️⃣ IAM Role Configuration
An IAM role with Admin access was created and attached to the EC2 instance:

Role Name: AdminAccess-K8
Policy: AdministratorAccess

This role allows kOps to create and manage:
EC2 instances
Load Balancers
Auto Scaling Groups
VPC networking
S3 (state store)

2️⃣ EC2 Instance Setup
AMI: Amazon Linux 2
Instance Type: t2.small
Hostname: kops
IAM Role Attached: AdminAccess-K8
sudo -s
hostnamectl set-hostname kops
sudo -i

3️⃣ Kubernetes & kOps Installation
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
wget https://github.com/kubernetes/kops/releases/download/v1.32.0/kops-linux-amd64
chmod +x kubectl kops-linux-amd64
mv kubectl /usr/local/bin/
mv kops-linux-amd64 /usr/local/bin/kops
```

Update PATH:
export PATH=$PATH:/usr/local/bin/
source ~/.bashrc

Verify:
kubectl version --client
kops version

4️⃣ S3 State Store Creation (Mandatory for kOps)
kOps uses S3 to store cluster configuration and state.
aws s3api create-bucket \
--bucket saurabh-kops-testbkt14333.k8s.local \
--region ap-south-1 \
--create-bucket-configuration LocationConstraint=ap-south-1

Enable versioning (very important for recovery):
aws s3api put-bucket-versioning \
--bucket saurabh-kops-testbkt14333.k8s.local \
--versioning-configuration Status=Enabled

Set environment variable:
export KOPS_STATE_STORE=s3://saurabh-kops-testbkt14333.k8s.local

5️⃣ Kubernetes Cluster Creation Using kOps
kops create cluster \
--name saurabh.k8s.local \
--zones ap-south-1a \
--master-count=1 \
--master-size t2.medium \
--node-count=2 \
--node-size t2.micro


Apply configuration:
kops update cluster --name saurabh.k8s.local --yes --admin

Validate cluster:
kops validate cluster --wait 10m

Verify:
kubectl get nodes

6️⃣ Cluster Architecture
Component	Details
Control Plane	1 node (t2.medium)
Worker Nodes	2 nodes (t2.micro)
Networking	AWS VPC
Load Balancer	AWS ELB (via Service type LoadBalancer)

7️⃣ Cluster Cleanup (Cost Saving)
kops delete cluster saurabh.k8s.local --yes
