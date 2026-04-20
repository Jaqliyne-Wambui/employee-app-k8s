# employee-app-k8s
Full-stack Employee Management System: Frontend, Python Flask Backend, and Kubernetes Manifests for a scalable, stateful deployment.
# Follow the steps below to deploy the full stack (Flask + PostgreSQL).

1. Prerequisites
Ensure you have the following installed on your Linux VPS or local environment:

MicroK8s (with dns, storage, and ingress addons enabled)

kubectl (configured to point to your cluster)

Git

2. Clone the Repository
Bash
git clone https://github.com/Jaqliyne-Wambui/employee-app-k8s.git
cd employee-app-k8s
3. Setup Secrets
To maintain security best practices, credentials are not hardcoded. Create the Kubernetes secret for the database:

Bash
kubectl create secret generic db-credentials \
  --from-literal=password='your_secure_password'
4. Deploy the Infrastructure
Apply the manifests in the following order to ensure the database is ready before the application starts:

A. Database Layer (PostgreSQL):

Bash
kubectl apply -f k8s/db-deployment.yaml
kubectl apply -f k8s/db-service.yaml
B. Application Layer (Flask):

Bash
kubectl apply -f k8s/app-deployment.yaml
kubectl apply -f k8s/app-service.yaml
5. Accessing the Application
Once the pods are in a Running state, identify the NodePort to access the web interface:

Bash
kubectl get service employee-app-service
Access the app at http://<your-vps-ip>:<node-port>.

