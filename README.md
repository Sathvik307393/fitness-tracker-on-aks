# 🏋️ Fitness Tracker — Azure AKS + Cosmos DB Deployment Guide

> A complete, step-by-step guide to deploying the Fitness Tracker application on **Azure Kubernetes Service (AKS)** with **Azure Cosmos DB (MongoDB API)** as the database backend.

---

## 📌 Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture Overview](#architecture-overview)
3. [Azure Resources Created](#azure-resources-created)
4. [Step 1: Create Resource Group](#step-1-create-resource-group)
5. [Step 2: Create Virtual Network and Subnet](#step-2-create-virtual-network-and-subnet)
6. [Step 3: Create Cosmos DB MongoDB Account](#step-3-create-cosmos-db-mongodb-account)
7. [Step 4: Get the MongoDB Connection String](#step-4-get-the-mongodb-connection-string)
8. [Step 5: Update Kubernetes Secret](#step-5-update-kubernetes-secret)
9. [Step 6: Create AKS Cluster](#step-6-create-aks-cluster)
10. [Step 7: Deploy the Application to AKS](#step-7-deploy-the-application-to-aks)
11. [Step 8: Expose the Application with LoadBalancer](#step-8-expose-the-application-with-loadbalancer)
12. [Step 9: Access the Application URL](#step-9-access-the-application-url)
13. [Step 10: Verify Database Connectivity](#step-10-verify-database-connectivity)
14. [Screenshots](#screenshots)
15. [Troubleshooting](#troubleshooting)
16. [Architecture Benefits](#architecture-benefits)
17. [Conclusion](#conclusion)

---

## Project Overview

The **Fitness Tracker** is a web application designed to help users log and track their fitness activities. This guide documents the complete end-to-end deployment of this application on **Microsoft Azure**, using:

| Component        | Technology                          |
|------------------|-------------------------------------|
| Container Runtime | Azure Kubernetes Service (AKS)     |
| Database          | Azure Cosmos DB (MongoDB API)      |
| Networking        | Azure Virtual Network (VNet)       |
| Container Image   | Docker (stored in a registry)      |
| Configuration     | Kubernetes Secrets & ConfigMaps    |

This README is intended to be detailed enough that **any developer** — even without prior Azure experience — can follow along and recreate this deployment from scratch.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Azure Resource Group                         │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  Virtual Network (VNet)                   │   │
│  │                                                           │   │
│  │   ┌──────────────────────┐   ┌───────────────────────┐   │   │
│  │   │    AKS Subnet        │   │  Cosmos DB Subnet     │   │   │
│  │   │                      │   │  (Private Endpoint)   │   │   │
│  │   │  ┌────────────────┐  │   │                       │   │   │
│  │   │  │  AKS Cluster   │  │   │  ┌─────────────────┐  │   │   │
│  │   │  │                │  │   │  │  Azure Cosmos DB │  │   │   │
│  │   │  │  ┌──────────┐  │  │   │  │  (MongoDB API)  │  │   │   │
│  │   │  │  │  Pod(s)  │◄─┼──┼───┼──┤                 │  │   │   │
│  │   │  │  │ Fitness  │  │  │   │  └─────────────────┘  │   │   │
│  │   │  │  │ Tracker  │  │  │   │                       │   │   │
│  │   │  │  └──────────┘  │  │   └───────────────────────┘   │   │
│  │   │  │                │  │                               │   │
│  │   │  │  LoadBalancer  │  │                               │   │
│  │   │  │  (Public IP)   │  │                               │   │
│  │   │  └────────────────┘  │                               │   │
│  │   └──────────────────────┘                               │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                           │
                     Internet / Browser
```

![Fitness Tracker Architecture — Azure AKS + Cosmos DB](./architecture-diagram.png)

*Figure: Internet traffic enters through the Load Balancer inside the Subnet and Virtual Network. The AKS Cluster (configured via `configmap.yaml` with the Cosmos DB connection string) processes requests and persists data to Azure Cosmos DB.*

---

## Azure Resources Created

| Resource                  | Purpose                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **Resource Group**        | Logical container for all project resources                             |
| **Virtual Network (VNet)**| Private network for secure communication between Azure services         |
| **AKS Subnet**            | Dedicated subnet for the Kubernetes cluster nodes                       |
| **AKS Cluster**           | Managed Kubernetes service that runs and orchestrates app containers    |
| **Cosmos DB Account**     | Fully managed NoSQL database using the MongoDB-compatible API           |
| **Kubernetes Secret**     | Securely stores the MongoDB connection string inside the cluster        |
| **LoadBalancer Service**  | Exposes the application to the internet with a public IP address        |

---

## Step 1: Create Resource Group

A **Resource Group** is a logical container in Azure that holds all related resources for your project. It makes it easy to manage, monitor, and delete resources together.

### Using Azure Portal

1. Log in to the [Azure Portal](https://portal.azure.com).
2. In the search bar, type **"Resource groups"** and click on it.
3. Click **"+ Create"**.
4. Fill in the following fields:

   | Field            | Value                        |
   |------------------|------------------------------|
   | Subscription     | `<your-azure-subscription>`  |
   | Resource group   | `fitness-tracker-rg`         |
   | Region           | `East US` *(or your region)* |

5. Click **"Review + Create"**, then **"Create"**.

### Using Azure CLI

```bash
az group create \
  --name fitness-tracker-rg \
  --location eastus
```

> 📸 **[Insert screenshot: Resource Group creation page in Azure Portal]**

---

## Step 2: Create Virtual Network and Subnet

A **Virtual Network (VNet)** provides a private, isolated network for your Azure resources. The **subnet** segments the VNet for specific services like AKS.

### Why is this needed?

- AKS nodes need a dedicated subnet to launch and communicate.
- A VNet enables private connectivity between AKS and Cosmos DB.
- Subnetting allows network-level isolation and security.

### Using Azure Portal

1. In the Azure Portal, search for **"Virtual Networks"** and click **"+ Create"**.
2. Fill in the **Basics** tab:

   | Field          | Value                   |
   |----------------|-------------------------|
   | Resource Group | `fitness-tracker-rg`    |
   | Name           | `fitness-tracker-vnet`  |
   | Region         | `East US`               |

3. Go to the **IP Addresses** tab:
   - Set the address space to `10.0.0.0/8` *(or as required by your design)*.
   - Add a subnet named `aks-subnet` with address range `10.240.0.0/16`.

4. Click **"Review + Create"**, then **"Create"**.

### Using Azure CLI

```bash
# Create VNet
az network vnet create \
  --resource-group fitness-tracker-rg \
  --name fitness-tracker-vnet \
  --address-prefix 10.0.0.0/8

# Create AKS Subnet
az network vnet subnet create \
  --resource-group fitness-tracker-rg \
  --vnet-name fitness-tracker-vnet \
  --name aks-subnet \
  --address-prefixes 10.240.0.0/16
```

> 📸 **[Insert screenshot: Virtual Network and subnet configuration in Azure Portal]**

---

## Step 3: Create Cosmos DB MongoDB Account

**Azure Cosmos DB** is a globally distributed, fully managed NoSQL database. It supports the **MongoDB API**, which means you can connect to it using any standard MongoDB driver or connection string.

### Why Cosmos DB?

- No infrastructure to manage — fully managed by Azure.
- Compatible with the MongoDB protocol (no code changes needed).
- Globally distributed with low latency.
- Automatic scaling and high availability.

### Using Azure Portal

1. Search for **"Azure Cosmos DB"** in the portal and click **"+ Create"**.
2. Select **"Azure Cosmos DB for MongoDB"** as the API.
3. Fill in the **Basics** tab:

   | Field              | Value                          |
   |--------------------|--------------------------------|
   | Resource Group     | `fitness-tracker-rg`           |
   | Account Name       | `fitness-tracker`              |
   | Region             | `East US`                      |
   | Capacity Mode      | `Serverless` or `Provisioned`  |

4. Under **Networking**, select:
   - **Connectivity method**: `Public endpoint` *(or Private if you need it restricted to the VNet)*
   - Allow access from **Azure services** if needed.

5. Click **"Review + Create"**, then **"Create"**.

> ⏳ Cosmos DB provisioning may take 5–10 minutes.

> 📸 **[Insert screenshot: Cosmos DB account creation — API selection page]**

> 📸 **[Insert screenshot: Cosmos DB account overview after successful creation]**

---

## Step 4: Get the MongoDB Connection String

Once Cosmos DB is created, you need to retrieve the **connection string** used by your application to connect to the database.

### Steps

1. Navigate to your **Cosmos DB account** in the Azure Portal.
2. In the left-hand menu, scroll down to the **Settings** section.
3. Click on **"Connection strings"**.
4. You will see a set of connection strings. Copy the **Primary Connection String** (or the **Global read-write connection string**).

   It will look like this:

   ```
   mongodb+srv://sathvik:<password>@fitness-tracker.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000
   ```

5. **Replace `<password>`** with your actual Cosmos DB account password.

> 📸 **[Insert screenshot: Cosmos DB → Connection Strings page showing the global read-write connection string]**  
> *(Reference: This is the same screen shown in the project screenshot — the "Global read-write connection string (currently this cluster)" field)*

### Key Parameters Explained

| Parameter             | Meaning                                                      |
|-----------------------|--------------------------------------------------------------|
| `mongodb+srv://`      | Uses DNS SRV record for cluster discovery                    |
| `sathvik`             | The database username                                        |
| `<password>`          | Your Cosmos DB password (replace before use)                 |
| `fitness-tracker...`  | The Cosmos DB cluster hostname                               |
| `tls=true`            | Enforces encrypted TLS connection                            |
| `SCRAM-SHA-256`       | Authentication mechanism used by Cosmos DB                   |
| `retrywrites=false`   | Disables retryable writes (required for Cosmos DB)           |
| `maxIdleTimeMS`       | Connection idle timeout in milliseconds                      |

---

## Step 5: Update Kubernetes Secret

Storing sensitive credentials like database passwords directly in code or ConfigMaps is a security risk. Instead, use a **Kubernetes Secret**, which base64-encodes the value and integrates with Kubernetes RBAC.

### Create the Secret YAML

Create a file named `secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: fitness-tracker-secret
  namespace: default
type: Opaque
stringData:
  MONGO_URI: "mongodb+srv://sathvik:<your-password>@fitness-tracker.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000"
```

> ⚠️ Replace `<your-password>` with your actual Cosmos DB password before applying.

### Apply the Secret

```bash
kubectl apply -f secret.yaml
```

### Verify the Secret Was Created

```bash
kubectl get secrets
kubectl describe secret fitness-tracker-secret
```

> 📸 **[Insert screenshot: Terminal output of `kubectl get secrets` showing the secret]**

---

## Step 6: Create AKS Cluster

**Azure Kubernetes Service (AKS)** is a managed Kubernetes service. Azure handles the control plane; you only manage the worker nodes.

### Using Azure Portal

1. Search for **"Kubernetes services"** and click **"+ Create"** → **"Create a Kubernetes cluster"**.
2. Fill in the **Basics** tab:

   | Field              | Value                    |
   |--------------------|--------------------------|
   | Resource Group     | `fitness-tracker-rg`     |
   | Cluster Name       | `fitness-tracker-aks`    |
   | Region             | `East US`                |
   | Kubernetes Version | *(Use the default/latest)*|
   | Node Count         | `2`                      |
   | Node Size          | `Standard_DS2_v2`        |

3. Go to the **Networking** tab:
   - Select **"Azure CNI"** for network plugin.
   - Choose the VNet: `fitness-tracker-vnet`
   - Choose the Subnet: `aks-subnet`

4. Click **"Review + Create"**, then **"Create"**.

> ⏳ AKS cluster creation may take 10–15 minutes.

### Using Azure CLI

```bash
# Get the subnet ID
SUBNET_ID=$(az network vnet subnet show \
  --resource-group fitness-tracker-rg \
  --vnet-name fitness-tracker-vnet \
  --name aks-subnet \
  --query id -o tsv)

# Create AKS cluster
az aks create \
  --resource-group fitness-tracker-rg \
  --name fitness-tracker-aks \
  --node-count 2 \
  --node-vm-size Standard_DS2_v2 \
  --network-plugin azure \
  --vnet-subnet-id $SUBNET_ID \
  --generate-ssh-keys
```

> 📸 **[Insert screenshot: AKS cluster overview page after successful creation]**

### Connect kubectl to Your AKS Cluster

```bash
az aks get-credentials \
  --resource-group fitness-tracker-rg \
  --name fitness-tracker-aks

# Verify connection
kubectl get nodes
```

> 📸 **[Insert screenshot: Terminal output showing AKS nodes in Ready state]**

---

## Step 7: Deploy the Application to AKS

With the cluster running and secrets in place, deploy the Fitness Tracker application using a Kubernetes **Deployment** manifest.

### (Optional) Create a ConfigMap

If your app needs non-sensitive configuration (e.g., port number, environment name), use a **ConfigMap**:

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fitness-tracker-config
  namespace: default
data:
  APP_PORT: "3000"
  NODE_ENV: "production"
  DB_NAME: "fitness-tracker-db"
```

```bash
kubectl apply -f configmap.yaml
```

### Create the Deployment YAML

Create a file named `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fitness-tracker-deployment
  namespace: default
  labels:
    app: fitness-tracker
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fitness-tracker
  template:
    metadata:
      labels:
        app: fitness-tracker
    spec:
      containers:
        - name: fitness-tracker
          image: <your-container-registry>/<your-image-name>:<tag>
          ports:
            - containerPort: 3000
          env:
            - name: MONGO_URI
              valueFrom:
                secretKeyRef:
                  name: fitness-tracker-secret
                  key: MONGO_URI
            - name: APP_PORT
              valueFrom:
                configMapKeyRef:
                  name: fitness-tracker-config
                  key: APP_PORT
```

> ⚠️ Replace `<your-container-registry>/<your-image-name>:<tag>` with your actual Docker image reference.

### Apply the Deployment

```bash
kubectl apply -f deployment.yaml

# Check that pods are running
kubectl get pods
kubectl describe pod <pod-name>
```

> 📸 **[Insert screenshot: Terminal showing pods in Running state after deployment]**

---

## Step 8: Expose the Application with LoadBalancer

To make the application accessible from the internet, create a **Kubernetes Service** of type `LoadBalancer`. Azure will automatically provision a public IP address.

### Create the Service YAML

Create a file named `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fitness-tracker-service
  namespace: default
spec:
  type: LoadBalancer
  selector:
    app: fitness-tracker
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

### Apply the Service

```bash
kubectl apply -f service.yaml
```

### Watch for the External IP

It may take 1–3 minutes for Azure to assign a public IP:

```bash
kubectl get service fitness-tracker-service --watch
```

You will see the **EXTERNAL-IP** column change from `<pending>` to an actual IP address.

> 📸 **[Insert screenshot: Terminal output showing the LoadBalancer service with an assigned EXTERNAL-IP]**

---

## Step 9: Access the Application URL

Once the external IP is assigned, open a browser and navigate to:

```
http://<EXTERNAL-IP>
```

For example:

```
http://20.xxx.xxx.xxx
```

The Fitness Tracker application should load in your browser.

> 📸 **[Insert screenshot: Fitness Tracker app loaded successfully in the browser]**

---

## Step 10: Verify Database Connectivity

To confirm that the application is successfully connected to Cosmos DB:

### Method 1: Check Application Logs

```bash
# Get the pod name
kubectl get pods

# Stream logs from the pod
kubectl logs -f <pod-name>
```

Look for a log message similar to:

```
✅ Connected to MongoDB (Cosmos DB) successfully
Server running on port 3000
```

> 📸 **[Insert screenshot: Terminal showing successful MongoDB connection log from the pod]**

### Method 2: Test via the Application UI

1. Open the app in the browser at `http://<EXTERNAL-IP>`.
2. Create a new fitness entry (e.g., add a workout).
3. Refresh the page — if the data persists, the database connection is working.

> 📸 **[Insert screenshot: Fitness Tracker UI showing a successfully saved workout entry]**

### Method 3: Check Cosmos DB in Azure Portal

1. Go to your **Cosmos DB account** in the Azure Portal.
2. Click on **"Data Explorer"** in the left menu.
3. Browse to your database and collection — you should see documents created by the app.

> 📸 **[Insert screenshot: Azure Cosmos DB Data Explorer showing documents from the Fitness Tracker app]**

---

## Screenshots

This section consolidates all screenshots referenced throughout the guide.

| # | Description | Location in Guide |
|---|-------------|-------------------|
| 1 | Architecture Diagram | Architecture Overview |
| 2 | Resource Group creation in Azure Portal | Step 1 |
| 3 | Virtual Network and subnet config | Step 2 |
| 4 | Cosmos DB API selection page | Step 3 |
| 5 | Cosmos DB account overview | Step 3 |
| 6 | Cosmos DB Connection Strings page | Step 4 |
| 7 | `kubectl get secrets` output | Step 5 |
| 8 | AKS cluster overview | Step 6 |
| 9 | `kubectl get nodes` — nodes in Ready state | Step 6 |
| 10 | Pods in Running state | Step 7 |
| 11 | LoadBalancer service with EXTERNAL-IP | Step 8 |
| 12 | Fitness Tracker app in browser | Step 9 |
| 13 | MongoDB connection log from pod | Step 10 |
| 14 | Cosmos DB Data Explorer with documents | Step 10 |

> 📸 **[Insert your architecture diagram here — drag and drop your image file]**

---

## Troubleshooting

### 🔴 Pod Not Starting / CrashLoopBackOff

**Symptoms:** `kubectl get pods` shows `CrashLoopBackOff` or `Error`.

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
```

**Common Causes & Fixes:**

| Cause | Fix |
|-------|-----|
| Wrong environment variable name | Check that `MONGO_URI` matches exactly in the secret and the app code |
| Application crash on startup | Check logs for stack traces or missing config |
| Port mismatch | Ensure `containerPort` in deployment matches the port the app listens on |

---

### 🔴 ImagePullBackOff / ErrImagePull

**Symptoms:** Pod stuck in `ImagePullBackOff` state.

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Look for "Failed to pull image" in Events section
```

**Common Causes & Fixes:**

| Cause | Fix |
|-------|-----|
| Wrong image name or tag | Double-check the image path in `deployment.yaml` |
| Private registry not authenticated | Create an `imagePullSecret` and reference it in the deployment |
| Image not pushed to registry | Run `docker push` to ensure the image exists in the registry |

```bash
# Example: Create pull secret for Azure Container Registry
kubectl create secret docker-registry acr-secret \
  --docker-server=<your-registry>.azurecr.io \
  --docker-username=<username> \
  --docker-password=<password>
```

---

### 🔴 MongoDB / Cosmos DB Connection Issues

**Symptoms:** App logs show `MongoNetworkError`, `Authentication failed`, or `Connection refused`.

**Common Causes & Fixes:**

| Cause | Fix |
|-------|-----|
| Wrong password in connection string | Re-check the Cosmos DB password and update the Kubernetes secret |
| Secret not applied | Run `kubectl apply -f secret.yaml` again |
| Firewall blocking access | In Cosmos DB → Networking, allow access from **All networks** or add AKS subnet |
| `retrywrites=true` used | Must be `retrywrites=false` for Cosmos DB |
| TLS not enabled | Ensure `tls=true` is in the connection string |

**To update the secret with a corrected connection string:**
```bash
kubectl delete secret fitness-tracker-secret
kubectl apply -f secret.yaml
kubectl rollout restart deployment fitness-tracker-deployment
```

---

### 🔴 Service External IP Stuck in `<pending>`

**Symptoms:** `kubectl get service` shows `<pending>` for EXTERNAL-IP after several minutes.

**Common Causes & Fixes:**

| Cause | Fix |
|-------|-----|
| AKS has no permission to create Azure Load Balancer | Ensure the AKS service principal has `Contributor` access to the resource group |
| Resource quota exceeded | Check Azure subscription quotas for public IPs |
| Network policy blocking | Review NSG rules that may block LoadBalancer provisioning |

```bash
# Check AKS events for errors
kubectl describe service fitness-tracker-service
```

---

### 🔴 Nodes Not Ready

```bash
kubectl get nodes
kubectl describe node <node-name>
```

- Check Azure portal for node pool health under the AKS cluster.
- Try restarting the node pool from the portal or via CLI:

```bash
az aks nodepool upgrade \
  --resource-group fitness-tracker-rg \
  --cluster-name fitness-tracker-aks \
  --name nodepool1 \
  --kubernetes-version <version>
```

---

## Architecture Benefits

### 1. 🔁 High Availability
- AKS runs multiple pod **replicas** across nodes. If one pod fails, traffic is routed to healthy pods automatically.
- Cosmos DB provides **99.99% SLA** uptime with built-in redundancy.

### 2. 📈 Scalability
- AKS supports **Horizontal Pod Autoscaling (HPA)** — pods scale automatically based on CPU or memory.
- Cosmos DB **scales throughput independently** from storage, handling traffic spikes seamlessly.

### 3. 🔒 Security
- The MongoDB connection string is stored in a **Kubernetes Secret**, not in source code.
- VNet and subnet isolation ensures that AKS nodes are not directly exposed to the public internet beyond the LoadBalancer.
- Cosmos DB supports **TLS encryption in transit** and Azure Active Directory authentication.

### 4. 🗄️ Managed Database
- Azure fully manages Cosmos DB: patching, backups, failover, and scaling — with **zero DBA overhead**.
- Automatic backups ensure data can be restored if needed.

### 5. 🚀 Ease of Deployment
- Kubernetes declarative YAML manifests make the deployment **reproducible and version-controllable** via Git.
- Azure CLI commands enable automation through CI/CD pipelines (GitHub Actions, Azure DevOps).
- AKS rolling updates allow **zero-downtime deployments**.

---

## Conclusion

This guide walked through the complete deployment of the **Fitness Tracker** application on **Azure AKS** with **Cosmos DB (MongoDB API)** as the database backend. The key steps were:

1. ✅ Created a **Resource Group** as the project container.
2. ✅ Set up a **Virtual Network and Subnet** for secure AKS networking.
3. ✅ Provisioned an **Azure Cosmos DB** account with MongoDB API compatibility.
4. ✅ Retrieved and securely stored the **MongoDB connection string** in a Kubernetes Secret.
5. ✅ Created and configured an **AKS cluster** attached to the VNet.
6. ✅ Deployed the application using a **Kubernetes Deployment manifest**.
7. ✅ Exposed the application to the internet via a **LoadBalancer Service**.
8. ✅ Verified **application access** and **database connectivity**.

This architecture is **production-ready**, leveraging the best of Azure's managed services to deliver a scalable, secure, and maintainable deployment pipeline.

---

> 📝 **Maintained by:** `<your-name>`  
> 📅 **Last Updated:** `<date>`  
> 🔗 **Repository:** `<your-github-repo-url>`
