# 🧭 Kubernetes Resources Project

**Deployments, Services, Scaling & ConfigMaps using Minikube**

---

## 📌 Project Overview

This project demonstrates hands-on experience with **core Kubernetes resources** using a local **Minikube** cluster.  
It covers both **imperative and declarative workflows**, application exposure via **NodePort Services**, **horizontal scaling**, and **ConfigMap-based configuration management** following Kubernetes best practices.

The objective is to showcase **real-world Kubernetes fundamentals**, focusing on how resources behave at runtime — not just command execution.

---

## 🧱 Technologies Used

- Kubernetes
- Minikube
- kubectl
- Docker
- YAML
- NGINX

---

## 📂 Project Structure

```text
kubernetes-resources-project/
├── deployments/
│   └── nginx-deployment.yaml
├── services/
│   └── nginx-service.yaml
├── index.html
├──img/
└── README.md
```

## 🐳 Local Docker Image Validation (Pre-Kubernetes)

Before deploying the application to Kubernetes, the custom NGINX image was built and validated locally using Docker.
This ensures the container image functions correctly before orchestration, following DevOps best practices.

### 1️⃣ Build the Custom Docker Image
docker build -t fdtech-nginx:1.0 .


This command builds a lightweight NGINX image containing a custom index.html landing page.


Successful Docker build output

Image tag fdtech-nginx:1.0

### 2️⃣ Run the Docker Container Locally
docker run -d -p 8081:80 fdtech-nginx:1.0


The container is run locally by mapping:

Container port: 80

Host port: 8081

This avoids port conflicts and demonstrates understanding of Docker port binding.

Running container

Active port mapping

### 3️⃣ Verify Application in Browser (Localhost)

The application was accessed via a web browser using:

http://localhost:8081


The page confirms:

Custom HTML content

Application purpose

Clear identification as a Kubernetes demo app


#### What this proves:

The image works independently of Kubernetes

The application is production-ready before deployment

Clean separation between image validation and orchestration

## 🔁 Transition from Docker to Kubernetes

After validating the container image locally, the application was deployed into a Kubernetes cluster using:

#### Kubernetes Deployment

#### NodePort Service

#### ConfigMap-based content injection

This mirrors real-world CI/CD workflows where images are tested before cluster rollout.
---
 ## 🚀 Step-by-Step Implementation
### 1️⃣ Start Minikube Cluster
bash
Copy code
minikube start
The cluster was started and verified to ensure all core components were running.


### 2️⃣ Verify Node Readiness
bash
Copy code
kubectl get nodes
The node status shows Ready, confirming that the Kubernetes control plane and worker node are healthy.


### 3️⃣ Create Deployment (Imperative Workflow)
bash
Copy code
kubectl create deployment nginx-deployment --image=nginx
This command creates a Deployment, which automatically manages Pods and a ReplicaSet.


### 4️⃣ Verify Running Pods
bash
Copy code
kubectl get pods
Pods created by the Deployment are confirmed to be in the Running state.


### 5️⃣ Verify ReplicaSet Creation
bash
Copy code
kubectl get rs
This confirms that the Deployment controller created a ReplicaSet to manage Pod replicas.


### 6️⃣ Scale the Deployment
bash
Copy code
kubectl scale deployment nginx-deployment --replicas=2
This demonstrates horizontal scaling by increasing the number of Pod replicas.


### 7️⃣ Expose the Deployment via a NodePort Service
bash
Copy code
kubectl expose deployment nginx-deployment \
  --type=NodePort \
  --port=80
A NodePort Service is created to expose the application externally.


### 8️⃣ Access the Application
bash
Copy code
minikube service nginx-deployment --url
The generated NodePort URL is accessed from a browser to verify application availability.


### 🔍 Resource Inspection & Verification
Deployment Resource Description
bash
Copy code
kubectl describe deployment nginx-deployment
This output confirms:

Rollout status

Replica counts

Pod template configuration

Events and controller actions


Service Resource Description
bash
Copy code
kubectl describe service nginx-service
This confirms:

Service type: NodePort

Port and NodePort mapping

TCP protocol usage

Pod endpoints backing the Service



## 🔧 Declarative Configuration (YAML)
Declarative manifests are used to manage infrastructure as code, which is the preferred production approach.

bash
Copy code
kubectl apply -f deployments/nginx-deployment.yaml
kubectl apply -f services/nginx-service.yaml
This ensures configuration is version-controlled, reproducible, and auditable.

## 🧩 ConfigMap-Based Application Content
### Why ConfigMaps?
Instead of baking static content into a Docker image, a ConfigMap is used to inject custom HTML into the NGINX container at runtime.

This approach:

Decouples configuration from container images

Improves maintainability

Allows updates without rebuilding images

Follows Kubernetes best practices

### 1️⃣ Create ConfigMap from Custom HTML
bash
Copy code
kubectl create configmap fdtech-html \
  --from-file=index.html

### 2️⃣ Mount ConfigMap into Deployment
The Deployment manifest was updated to mount the ConfigMap at:

text
Copy code
/usr/share/nginx/html
This dynamically replaces the default NGINX content.


### 3️⃣ Restart Deployment Rollout
bash
Copy code
kubectl rollout restart deployment nginx-deployment
This ensures Pods reload the updated configuration.

### 4️⃣ Confirm Pods Are Running
bash
Copy code
kubectl get pods
All Pods return to the Running state after the rollout.


### 5️⃣ Verify Custom Application in Browser
Re-accessing the NodePort now displays the custom FDtech application page.


## 🧠 Key Kubernetes Concepts Demonstrated
Deployments and ReplicaSets

Pod lifecycle management

Horizontal scaling

NodePort Services

Service-to-pod networking

Declarative YAML configuration

ConfigMaps for runtime configuration

Rollout restarts

Resource inspection and troubleshooting

## 🛠️ Troubleshooting & Lessons Learned
During the project, cluster connectivity and port-binding issues were encountered and resolved by:

Restarting Minikube to restore API server connectivity

Verifying node readiness before applying manifests

Adjusting host ports to resolve local port conflicts

These scenarios reflect real-world Kubernetes operational experience.

## 🏁 Conclusion
This project provides a complete, hands-on demonstration of Kubernetes fundamentals using Minikube.
It goes beyond basic commands by incorporating declarative configuration, scaling, service networking, and ConfigMap-based application management.

The structure, implementation, and documentation align with production-oriented Kubernetes best practices, making this project suitable for academic grading, professional portfolios, and junior DevOps roles.

## Below are screenshots of workflow:
![cluster-running](./img/01_cluster_running.png)
![nodes-ready](./img/02_nodes_ready.png)
![deployment-created](./img/03_deployment_created.png)
![pods-running](./img/04_pods_running.png)
![replicaset-created](./img/05_replicaset_created.png)
![deployment-scaled](./img/06_deployment_scaled.png)
![service-created](./img/07_service_created.png)
![service-access](./img/08_service_access.png)
![resource-description](./img/09_resource_description.png)
![service-resource-description](./img/10_service_resource_description.png)
![nginx-deployment-yaml](./img/11_nginx_deployment_yaml.png)
![nginx-service-yaml](./img/12_nginx_service_yaml.png)
![dockerfile](./img/13_dockerfile.png)
![custom-index-html](./img/14_custom_index_html.png)
![docker-image-build](./img/15_docker_image_build.png)
![docker-container-running](./img/16_docker_container_running.png)
![local-docker-app-browser](./img/17_local_docker_app_browser.png)
![yaml-appy-success](./img/18_yaml_apply_success.png)
![custom-image-deployed](./img/19_custom_image_deployed.png)
![service-tcp-confirmation](./img/20_service_tcp_confirmation.png)
![browser-access-nodeport](./img/21_browser_access_nodeport.png)
![configmap-created](./img/22_configmap_created.png)
![deployment-volume-mount](./img/23_deployment_volume_mount.png)
![custom-app-nodeport-browser](./img/24_custom_app_nodeport_browser.png)