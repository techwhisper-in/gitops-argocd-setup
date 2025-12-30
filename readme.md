# ArgoCD Setup Guide

This guide provides step-by-step instructions for setting up ArgoCD on a Local Kubernetes cluster.

## Prerequisites
- Kubernetes cluster (v1.19+ recommended)
- kubectl configured to access your cluster
- Base64 decoding utility (built into Linux/macOS, PowerShell for Windows)

## Installation Steps

### 1. Create ArgoCD Namespace
```bash
kubectl create -f argocd-namespace.yaml
```

### 2. Install ArgoCD
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. Monitor Pod Status
```bash
kubectl get pods -n argocd --watch
```

### 4. Optional: Port Forwarding (for testing)
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 5. Optional: Expose via LoadBalancer
```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc -n argocd argocd-server
```

### 6. Apply Local Setup Configuration
```bash
kubectl create -f argocd-local-setup.yaml
```

### 7. Restart affected components
```bash
kubectl rollout restart deployment argocd-server -n argocd
kubectl rollout restart deployment argocd-repo-server -n argocd
```

## Retrieving Admin Password

### For Linux/macOS:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### For Windows (PowerShell):
```powershell
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

## Logging into ArgoCD

### Using the CLI:
```bash
argocd login localhost:8083 --username admin --password $(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }) --insecure
```

## Accessing the ArgoCD Web UI

After completing the setup, you can access the ArgoCD web UI:
- If using port-forwarding: https://<nodeIp>:8080
- If using LoadBalancer: Use the external IP from `kubectl get svc -n argocd argocd-server`
- If using NodePort: Use any node IP with the assigned NodePort

Default credentials:
- Username: `admin`
- Password: Retrieved from the secret as shown above

## Notes
- The `--insecure` flag is used for testing with self-signed certificates
- For production environments, configure proper TLS certificates
- Consider setting up proper ingress rather than port-forwarding for persistent access

## Files Needed
- argocd-namespace.yaml
- argocd-local-setup.yaml


Make sure these files are in your current directory before running the commands.
