# Eddie Register App Manifests

Infrastructure-as-Code (IaC) repository for the Eddie Register App. This repo uses **Kustomize** to manage per-environment Kubernetes settings and **ArgoCD** to handle GitOps-based deployment to the cluster.

## What the Application Does

A small Java web app (JSP + servlets on Tomcat 9) with real user accounts stored in Amazon RDS PostgreSQL:

- **Register**, then you are logged straight in
- **Log in / Log out**
- **My account**: profile (mobile number partly masked) and **Delete account** (password required)
- **Community**: member count and recent sign-ups, shown only as "First L."
- **`/health`**: returns 200 when the database is reachable (used by monitoring)

The application source lives in [eddie-register-app](https://github.com/EddieByte/eddie-register-app).
This repository is the Kubernetes and GitOps layer that deploys it.

## Repository Structure

```
base/                 Deployment + Service shared by every environment
overlays/
  dev/                1 replica; image tag updated automatically by Jenkins
  staging/            2 replicas (no ArgoCD Application yet)
  prod/               3 replicas
argocd/
  application-dev.yaml       Deploys overlays/dev (with Slack deploy notifications)
  application-prod.yaml      Deploys overlays/prod
  monitoring.yaml            kube-prometheus-stack (Prometheus, Alertmanager, Grafana)
  blackbox-exporter.yaml     Uptime + database health probes
  notifications/             Slack service config for ArgoCD Notifications
monitoring/
  kube-prometheus-stack-values.yaml   Sizing, Slack alert routing, app alert rules
  blackbox-exporter-values.yaml       What to probe (/home.jsp and /health)
```

## Deployment Model

- A **Deployment** running the `eddiebyte/eddie-register-app` image, with liveness and
  readiness probes on `/home.jsp` (which works even if the database is down).
- Database settings come from the `register-app-db` **Secret** (see below), never from Git.
- A **Service** of type `LoadBalancer`: AWS creates a Classic Load Balancer that makes the app
  reachable from the internet.
- **Monitoring**, deployed the same GitOps way: Prometheus, Grafana and Alertmanager, plus a
  blackbox exporter that probes the site and its database health. Alerts go to Slack, with a
  separate green "Recovered" message when a problem clears.

## Getting Started

### 1. Preview the rendered manifests locally

You can render the manifests directly with `kubectl` / `kustomize`:

```bash
# Preview development environment
kubectl kustomize overlays/dev

# Preview production environment
kubectl kustomize overlays/prod
```

### 2. Apply a specific environment overlay

```bash
kubectl apply -k overlays/dev
kubectl apply -k overlays/prod
```

## Database connection

The app stores accounts in Amazon RDS PostgreSQL. Its connection settings (`DB_URL`,
`DB_USER`, `DB_PASSWORD`) come from a Kubernetes Secret named `register-app-db` in each app
namespace. The Secret is **not** in this repository: it is created from SSM and Terraform
outputs by `scripts/sync-k8s-secrets.ps1` in the `cicd-eks-pipeline` repo.

The Deployment marks the Secret as optional, so the app still starts without it (account
pages then show "database unavailable"). Run the sync script, and it restarts the app.

## Accessing the Application

Once deployed, the application is exposed through an AWS Classic Load Balancer created
automatically for the `LoadBalancer` Service.

### 1. Find the external URL

```bash
kubectl get svc -n eddie-register-app-dev
```

Look for the **EXTERNAL-IP** column and copy the DNS name (`...elb.amazonaws.com`).

### 2. Wait for DNS propagation

AWS may take a few minutes to provision and publish the load balancer DNS name. During that time, the app may return a timeout.

### 3. Open the app in a browser

Open `http://<EXTERNAL-IP DNS name>` to reach the application and test the registration workflow.

### Teardown note

The load balancer is created by Kubernetes, not Terraform. Delete the ArgoCD Application
(or the Service) and wait for the load balancer to disappear **before** running
`terraform destroy`, otherwise the VPC cannot be deleted.

---

## GitOps Workflow

1. **Modify** the Kubernetes manifests or Kustomize overlays.
2. **Commit and push** the change to GitHub.
3. **Sync** ArgoCD automatically detects the new state and reconciles the cluster.
4. **Observe** the deployment status and app availability in the ArgoCD dashboard.

## Notes

This repo is intentionally focused on the deployment and environment management layer for the registration app. The actual app behavior and screens are implemented in the application source repository, while this repo supplies the Kubernetes configuration needed to run it in a GitOps environment.
