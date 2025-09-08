# n8n-kubernetes-hosting [SOURCE](https://github.com/n8n-io/n8n-hosting/tree/main/kubernetes)
Deploy n8n to in local Docker Desktop Kubernetes cluster step by step.

## Step 1: Create the Namespace
kubectl apply -f namespace.yaml

## Step 2: Deploy PostgreSQL Secrets
kubectl apply -f postgres-secret.yaml

## Step 3: Deploy PostgreSQL ConfigMap
kubectl apply -f postgres-configmap.yaml

## Step 4: Deploy Persistent Volume Claims
kubectl apply -f postgres-claim0-persistentvolumeclaim.yaml
kubectl apply -f n8n-claim0-persistentvolumeclaim.yaml

## Step 5: Deploy PostgreSQL Database
kubectl apply -f postgres-service.yaml

kubectl apply -f postgres-deployment.yaml

## Step 6: Wait for PostgreSQL to be Ready
kubectl get pods -n n8n

## Step 7: Deploy n8n Application
kubectl apply -f n8n-service.yaml
kubectl apply -f n8n-deployment.yaml

## Step 8: Verify Deployment Status
kubectl get pods -n n8n

## Step 9: Access n8n Application
kubectl get all -n n8n

Editor is now accessible via:
http://localhost:5678


## Useful Commands for Management

### Check all resources
kubectl get all -n n8n

### Check pod logs
kubectl logs -n n8n deployment/n8n
kubectl logs -n n8n deployment/postgres

### Scale n8n (if needed)
kubectl scale deployment n8n -n n8n --replicas=2

### Delete everything (if needed)
kubectl delete namespace n8n