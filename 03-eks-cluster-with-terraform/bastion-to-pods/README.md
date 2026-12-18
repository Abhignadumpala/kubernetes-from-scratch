# Bastion → Cluster → Pods: How It All Connects

[← EKS cluster with Terraform](../README.md) · [Kubernetes from scratch](../../README.md)

> **In short:** The bastion talks to the cluster using 4 things: an **IAM role** (ID card), a place on the cluster's **guest list** (access entry), an **open door** (port 443) and the cluster's **address** (kubeconfig). Your code never goes into the cluster directly. It goes into an **image in ECR**. You send the cluster only a **YAML file**, and the worker nodes pull the image and run the pods.

## About this page

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Workstation vs bastion · the 4 links · guest list (access entries) · code vs YAML | How the bastion is allowed to talk to EKS |
| **Part 2: Lab** | Connect → build + push image → deploy → watch pods → clean up | Run your own app in pods on EKS |

## Table of Contents

**Part 1: Concepts**
1. [The big picture](#1-the-big-picture)
2. [Workstation vs bastion](#2-workstation-vs-bastion)
3. [How the bastion talks to the cluster (4 links)](#3-how-the-bastion-talks-to-the-cluster-4-links)
4. [The guest list: EKS access entries](#4-the-guest-list-eks-access-entries)
5. [You send YAML, not code](#5-you-send-yaml-not-code)
6. [How the cluster runs your pods](#6-how-the-cluster-runs-your-pods)

**Part 2: Lab**
- [Step 1: Create the cluster and bastion](#step-1-create-the-cluster-and-bastion)
- [Step 2: Build your app and push it to ECR](#step-2-build-your-app-and-push-it-to-ecr)
- [Step 3: Log in to the bastion and check the connection](#step-3-log-in-to-the-bastion-and-check-the-connection)
- [Step 4: Deploy the app](#step-4-deploy-the-app)
- [Step 5: Watch the pods](#step-5-watch-the-pods)
- [Step 6: Open the app](#step-6-open-the-app)
- [Step 7: Clean up](#step-7-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. The big picture

```
 💻 LAPTOP                                   AWS
 ─────────                                   ─────────────────────────────────────────
 terraform apply ──────────────────────────▶ VPC + EKS + worker nodes + BASTION
 docker build + push ──────────────────────▶ ECR (your app image)
 ssh ubuntu@bastion ───▶ 🖥️ BASTION
                         kubectl apply ────▶ EKS API server ──▶ nodes pull image from ECR ──▶ PODS ✅
```

| What | Where it goes | Command |
|---|---|---|
| Your **code** | Built into an image, pushed to **ECR** | `docker build` + `docker push` |
| Your **connection** | `~/.kube/config` on the bastion | `aws eks update-kubeconfig` |
| Your **instructions** (YAML) | **EKS API server** | `kubectl apply -f app.yaml` |

## 2. Workstation vs bastion

**Definition:** A **workstation** is one EC2 with all the DevOps tools (`kubectl`, `helm`, AWS CLI) installed, used as your admin machine. A **bastion** is an EC2 in a public subnet that you SSH into to reach private resources.

- In small setups **one EC2 does both jobs**, so people use the two names for the same thing.
- You **SSH only to the bastion** (port 22). You never SSH into the control plane.
- From the bastion, `kubectl` talks to the cluster over **HTTPS (port 443)**, not SSH.

**Analogy:** the bastion is your **desk inside the office building**. You walk to your desk (SSH), then use the phone on it (kubectl) to call the manager (API server).

| EKS endpoint access | Laptop can connect directly? | Need a bastion? |
|---|---|---|
| Public (EKS default) | ✅ Yes, with IAM access | Optional, for convenience |
| Private only (common in production) | ❌ No | ✅ Yes (or VPN / SSM) |

> **One-liner:** The bastion is an EC2 we SSH into; kubectl on it talks to the EKS API server over HTTPS 443, not SSH.

## 3. How the bastion talks to the cluster (4 links)

**Definition:** The bastion can use the cluster only when 4 links are in place: **who it is**, **whether it's allowed in**, **whether the network is open** and **where the cluster is**.

| # | Link | Simple meaning | Where in my code |
|---|---|---|---|
| 1 | **IAM role** on the EC2 | The bastion's **ID card** | `bastion.tf`: `aws_iam_role.bastion` + instance profile |
| 2 | **Access entry** | The bastion is on the cluster's **guest list** as admin | `eks.tf`: `access_entries.bastion-admin` |
| 3 | **Port 443 rule** | The **door** is open for the bastion | `eks.tf`: `ingress_from_bastion` |
| 4 | **kubeconfig** | The cluster's **address** + how to log in | `bastion_bootstrap.sh.tpl`: `aws eks update-kubeconfig` |

Terraform sets up all 4, so `kubectl` just works when you log in.

**What happens when you type `kubectl get nodes`:**

```
🖥️ BASTION
 │ 1. kubectl reads ~/.kube/config        → cluster address
 │ 2. runs "aws eks get-token"            → uses the IAM role (ID card) → 15-min token
 │ 3. HTTPS 443 + token                   → through the open door
 ▼
EKS API SERVER
 │ 4. token → "this is bastion-role"
 │    guest list → bastion-role = admin ✅
 ▼
 sends back the node list
```

**Analogy:** ID card (IAM role) + office address (kubeconfig) + open gate (443) + name on the guest list (access entry) = you get in.

> **One-liner:** The bastion's IAM role gets a short-lived token through `aws eks get-token`, kubectl sends it over HTTPS 443, and an EKS access entry maps that role to cluster-admin.

## 4. The guest list: EKS access entries

**Definition:** An **EKS access entry** is the cluster's **guest list**: which IAM users and roles may use the cluster, and what they're allowed to do.

- If your IAM role isn't on the list, kubectl says **Unauthorized**, even if you're an AWS admin.
- It's stored in EKS itself: Console → EKS → cluster → **Access** tab.
- The old way was the **`aws-auth` ConfigMap**. Access entries replace it.

```
Guest list (access entries)
┌────────────────────────────────┬─────────────┐
│ Who (IAM role / user)          │ Can do      │
├────────────────────────────────┼─────────────┤
│ me (the user who ran terraform)│ Admin       │
│ bastion-role                   │ Admin       │
└────────────────────────────────┴─────────────┘
```

**In my Terraform (`eks.tf`):**

```hcl
enable_cluster_creator_admin_permissions = true   # adds ME (who ran terraform) as admin

access_entries = {
  bastion-admin = {
    principal_arn     = aws_iam_role.bastion.arn  # WHO: the bastion's IAM role
    type              = "STANDARD"
    kubernetes_groups = ["bastion-admin"]         # put it in this Kubernetes group
  }
}
```

A ClusterRoleBinding then gives the group `bastion-admin` the `cluster-admin` role. In short: **bastion role → group bastion-admin → admin.**

**The same thing with the AWS CLI** (if you're not using Terraform):

Add the bastion role to the guest list:

```bash
aws eks create-access-entry --cluster-name abhigna-cluster --region us-east-1 \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/abhigna-cluster-bastion-server-role-eks
```

Give it admin rights on the whole cluster:

```bash
aws eks associate-access-policy --cluster-name abhigna-cluster --region us-east-1 \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/abhigna-cluster-bastion-server-role-eks \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
```

| Access policy | Can do |
|---|---|
| `AmazonEKSClusterAdminPolicy` | Everything |
| `AmazonEKSAdminPolicy` | Admin inside namespaces |
| `AmazonEKSEditPolicy` | Create and edit apps |
| `AmazonEKSViewPolicy` | Read only |

> **One-liner:** EKS access entries are the cluster's guest list; they map an IAM role or user to Kubernetes permissions.

## 5. You send YAML, not code

**Definition:** Your app reaches the cluster as a **container image** in a registry (ECR). The cluster only receives a **YAML file** that says which image to run.

- `docker build` packs your code into an image; `docker push` stores it in **ECR**.
- `app.yaml` says *"run 3 pods of image `myapp:v1`"*.
- `kubectl apply` sends only the YAML. The **worker nodes pull the image** from ECR themselves.

**Analogy:** the image in ECR is a **packed meal in a warehouse**. The YAML is the **order slip** ("deliver 3 of meal X"). The worker nodes are **kitchens** that fetch the meal and serve it.

> **One-liner:** We push the image to ECR and apply a YAML that points to it; the nodes pull the image and run it.

## 6. How the cluster runs your pods

**Definition:** After `kubectl apply`, the control plane decides **what** should run and **where**, and the kubelet on each node **runs** it.

| Step | Who | What happens |
|---|---|---|
| 1 | **API server** | Receives the YAML and saves it in etcd |
| 2 | **Controller** | Sees "need 3 pods" and creates 3 pod records (Deployment → ReplicaSet → Pods) |
| 3 | **Scheduler** | Picks a worker node for each pod |
| 4 | **kubelet** (on the node) | Pulls the image from ECR |
| 5 | **containerd** (on the node) | Starts the container, and your app is running ✅ |

```
kubectl apply ─▶ API server ─▶ Controller ─▶ Scheduler ─▶ kubelet (node) ─▶ pull from ECR ─▶ POD ✅
```

> **One-liner:** The scheduler places the pods on nodes, and the kubelet pulls the image from ECR and starts the containers.

---

# Part 2: Lab

| Item | Value |
|---|---|
| Code | [k8s-eks-projects/01-eks-terraform](https://github.com/Abhignadumpala/k8s-eks-projects/tree/main/01-eks-terraform) (VPC + EKS + bastion) |
| Laptop | Terraform, Docker, AWS CLI with your credentials |
| Region | `us-east-1` (change `aws_region`, `azs` and `bastion_ami_id` in `terraform.tfvars` for another region) |

## Step 1: Create the cluster and bastion

💻 **Laptop.** If you followed [topic 3](../README.md#7-steps-create-the-cluster), the cluster is already up; skip to Step 2.

Go into the Terraform folder:

```bash
cd k8s-eks-projects/01-eks-terraform
```

Download the modules and providers:

```bash
terraform init
```

Create the VPC, EKS cluster, worker nodes and bastion:

```bash
terraform apply
```

**What it does:** builds everything, including the 4 links from [section 3](#3-how-the-bastion-talks-to-the-cluster-4-links). The bastion installs its tools and writes its kubeconfig on first boot.
**Expected:** `Apply complete!` after about 15–20 minutes.

---

## Step 2: Build your app and push it to ECR

💻 **Laptop** (Docker is here; the bastion role can only *read* ECR).

Save your ECR address in a variable:

```bash
ECR=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.us-east-1.amazonaws.com
```

Create an ECR repository for the app:

```bash
aws ecr create-repository --repository-name myapp --region us-east-1
```

Make a folder for the app:

```bash
mkdir -p ~/myapp && cd ~/myapp
```

Create the web page:

```bash
echo "<h1>Hello from my EKS pod!</h1>" > index.html
```

Create the Dockerfile:

```bash
printf 'FROM nginx:alpine\nCOPY index.html /usr/share/nginx/html/index.html\n' > Dockerfile
```

Build the image:

```bash
docker build -t $ECR/myapp:v1 .
```

Log Docker in to ECR:

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $ECR
```

**Expected:** `Login Succeeded`.

Push the image to ECR:

```bash
docker push $ECR/myapp:v1
```

Print the full image name (you need it in Step 4):

```bash
echo $ECR/myapp:v1
```

**Expected:** your app now lives in ECR as `myapp:v1` ✅.

---

## Step 3: Log in to the bastion and check the connection

Go back to the Terraform folder:

```bash
cd ~/k8s-eks-projects/01-eks-terraform
```

SSH into the bastion:

```bash
ssh -i ~/.ssh/abhigna-eks-key.pem ubuntu@$(terraform output -raw bastion_public_ip)
```

🖥️ **Bastion** from here on. Check that the first-boot setup finished:

```bash
tail -3 /var/log/bastion-bootstrap.log
```

**Expected:** `Bastion bootstrap completed`.

Check which IAM identity the bastion uses (its ID card):

```bash
aws sts get-caller-identity
```

**Expected:** an ARN with `assumed-role/abhigna-cluster-bastion-server-role-eks`.

Ask the cluster for its worker nodes:

```bash
kubectl get nodes
```

**Expected:** 2 nodes `Ready` ✅. The bastion is connected; no `update-kubeconfig` needed because the bootstrap script already ran it.

---

## Step 4: Deploy the app

Create the Deployment and Service file:

```bash
vim app.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/myapp:v1   # from Step 2
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
```

| Part | Meaning |
|---|---|
| `replicas: 3` | Run 3 pods |
| `image:` | Your image in ECR; the nodes pull it from here |
| `type: LoadBalancer` | AWS creates a load balancer so you can open the app from the internet |

Send the file to the cluster:

```bash
kubectl apply -f app.yaml
```

**Expected:** `deployment.apps/myapp created` and `service/myapp created`.

---

## Step 5: Watch the pods

Watch the pods start live (Ctrl+C to stop):

```bash
kubectl get pods -w
```

**Expected:** `Pending → ContainerCreating → Running` for all 3 pods.

See which worker node each pod landed on:

```bash
kubectl get pods -o wide
```

**Expected:** the `NODE` column shows pods spread across your 2 nodes (the scheduler's choice).

---

## Step 6: Open the app

Get the load balancer address:

```bash
kubectl get svc myapp
```

**Expected:** an `EXTERNAL-IP` like `a1b2c3...elb.amazonaws.com` (it takes about 2 minutes to appear).

Call the app:

```bash
curl http://<EXTERNAL-IP>
```

**Expected:** `<h1>Hello from my EKS pod!</h1>` ✅. Your code is running in pods on EKS.

---

## Step 7: Clean up

Delete the app first. This also removes the load balancer, which would otherwise block `terraform destroy`:

```bash
kubectl delete -f app.yaml
```

Leave the bastion:

```bash
exit
```

💻 **Laptop.** Delete the ECR repository and its images:

```bash
aws ecr delete-repository --repository-name myapp --force --region us-east-1
```

Delete the cluster, nodes, VPC and bastion:

```bash
terraform destroy
```

> 💰 EKS, EC2 nodes, the bastion, the NAT gateway and load balancers cost money every hour. Destroy on the same day.

---

# Wrap-up

## Troubleshooting

| Error | Broken link | Fix |
|---|---|---|
| `Unable to locate credentials` | No IAM role on the bastion | Attach the instance profile (`bastion.tf`) |
| `connection to the server localhost:8080 was refused` | No kubeconfig | `aws eks update-kubeconfig --region us-east-1 --name abhigna-cluster` |
| `dial tcp ...:443: i/o timeout` | Port 443 blocked | Check the `ingress_from_bastion` rule on the cluster security group |
| `You must be logged in to the server (Unauthorized)` | Not on the guest list | Add an access entry for the bastion role |
| `ImagePullBackOff` | Wrong image name/tag, or nodes can't read ECR | `kubectl describe pod <name>` → Events; fix the image line |
| `EXTERNAL-IP` stays `<pending>` | Load balancer still being created, or subnets not tagged | Wait 2–3 min; check `kubernetes.io/role/elb` tags on public subnets |

## What I learned

| Topic | One line |
|---|---|
| Bastion | EC2 we SSH into; kubectl on it talks to EKS over HTTPS 443 |
| IAM role | The bastion's ID card; no access keys stored |
| Access entry | The cluster's guest list; maps the IAM role to admin |
| kubeconfig | The cluster's address + login method (`aws eks get-token`) |
| ECR | Where the code (image) lives |
| `kubectl apply` | Sends only the YAML; nodes pull the image themselves |

```
IAM role + access entry + port 443 + kubeconfig ─▶ bastion connected
docker push ─▶ ECR      kubectl apply ─▶ API server ─▶ scheduler ─▶ kubelet pulls image ─▶ POD ✅
```

## Interview questions

### Other Questions

1. **How does a bastion host connect to an EKS cluster?**
   The bastion has an IAM role through an instance profile. kubeconfig uses `aws eks get-token` to turn that role into a short-lived token, kubectl sends it over HTTPS 443 to the API server, and an EKS access entry maps the role to Kubernetes permissions.

2. **Do you SSH into the EKS cluster?**
   No. You SSH only into the bastion. kubectl talks to the EKS API server over HTTPS. The control plane is managed by AWS and can't be accessed with SSH.

3. **What is an EKS access entry?**
   The cluster's list of allowed IAM users and roles and what each can do (for example `AmazonEKSClusterAdminPolicy`). It replaces the old `aws-auth` ConfigMap.

4. **You are an AWS admin but kubectl says Unauthorized. Why?**
   Your IAM identity isn't on the cluster's access entries. AWS IAM permissions and Kubernetes permissions are separate; add an access entry for your role or user.

5. **What does `aws eks update-kubeconfig` do?**
   It writes the cluster's API endpoint, CA certificate and the `aws eks get-token` login command into `~/.kube/config`, so kubectl knows where the cluster is and how to authenticate.

6. **How does your code get into a pod?**
   We build a Docker image and push it to ECR. The Deployment YAML points to that image. After `kubectl apply`, the scheduler picks a node, and the kubelet pulls the image from ECR and starts the container.

7. **Why use an IAM role on the bastion instead of `aws configure`?**
   A role gives temporary credentials that rotate automatically, so no long-lived access keys sit on the server where they could leak.

8. **When is a bastion required for EKS?**
   When the cluster API endpoint is private. Then only machines inside the VPC (bastion, VPN, SSM) can reach it. With a public endpoint it's optional.
