# 🚀 Axion Intelligence Platform — AKS GitOps Deployment

![Kubernetes](https://img.shields.io/badge/Kubernetes-AKS-326CE5?logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D?logo=argo&logoColor=white)
![Azure](https://img.shields.io/badge/Cloud-Azure-0078D4?logo=microsoftazure&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-Azure%20PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Cloudflare](https://img.shields.io/badge/DNS-Cloudflare-F38020?logo=cloudflare&logoColor=white)

A cloud-native, real-time telemetry monitoring platform deployed on **Azure Kubernetes Service (AKS)** using **GitOps (Argo CD)**, exposed via **Azure Application Gateway Ingress Controller (AGIC)**, and backed by **Azure Database for PostgreSQL**.

---

## 🏗️ Architecture Overview

```text
User Browser
   │
   ▼
Cloudflare DNS (b18g24.online)
   ├── axion-ui.b18g24.online          ──► Azure Application Gateway (4.174.253.122:80)
   │                                          └── axion-ui (Nginx, 2 Replicas)
   │
   └── telemetry-query.b18g24.online   ──► Azure Application Gateway (4.174.253.122:80)
                                              └── axion-telementry-query-service (Uvicorn/FastAPI, Port 8000, 2 Replicas)
                                                     └── Azure Database for PostgreSQL (axion-data)
⚙️ Tech Stack & Components
Container Orchestration: Azure Kubernetes Service (AKS)
GitOps Delivery: Argo CD
Ingress & Load Balancing: Azure Application Gateway (azure-application-gateway)
DNS Management: Cloudflare (DNS Only mode for HTTP port 80)
Frontend: React/Vite SPA served via Nginx (axion-ui)
Backend API: Python FastAPI + Uvicorn (axion-telementry-query-service)
Database: Azure Database for PostgreSQL (mysql12.postgres.database.azure.com:5432/axion-data)
📂 Repository Structure
kubernetes-argocd-helm-gitops/
Copy path
axion-ui/
Copy path
deployment.yaml
Copy path
service.yaml
Copy path
ingress.yaml
Copy path
axion-telementry-query-service/
Copy path
deployment.yaml
 Contains DATABASE_URL pointing to axion-data
Copy path
service.yaml
Copy path
ingress.yaml
Copy path
README.md
Copy path
🚀 Quick Deployment Verification
Check Pods & Ingress Status
kubectl get pods -n axion
kubectl get ingress -n axion
Verify Backend API Directly (bypassing DNS cache)
curl.exe -i --resolve telemetry-query.b18g24.online:80:4.174.253.122 [http://telemetry-query.b18g24.online/dashboard/summary](http://telemetry-query.b18g24.online/dashboard/summary)
Expected response:
HTTP/1.1 200 OK
{"onlineAssets":10,"lastUpdate":"..."}
Access the Dashboard
Open http://axion-ui.b18g24.online/fleet
Verify live status shows 10 Assets Online.
🛠️ Real-World Troubleshooting Log (Lessons Learned)
Issue	Root Cause	Resolution
500 Internal Server Error on Backend API	DATABASE_URL in deployment pointed to default postgres DB instead of axion-data.	Updated DATABASE_URL in axion-telementry-query-service/deployment.yaml to use axion-data?sslmode=require and synced via Argo CD.
UI Showing 0 Assets Despite Healthy Pods (4/4)	Compiled frontend JS bundle had hardcoded API URL (https://api.axionsystems.de).	Hot-patched /usr/share/nginx/html/assets/*.js in running pods to http://telemetry-query.b18g24.online (to be baked permanently in next image build).
Cloudflare 522 Connection Timed Out	Proxy/SSL handshake mismatch on HTTP-only (port 80) ingress.	Switched Cloudflare DNS records to DNS Only (Grey Cloud) pointing to 4.174.253.122.
ERR_NAME_NOT_RESOLVED on API Subdomain	DNS record name typo (axion-telementry vs telemetry-query).	Renamed Cloudflare A record to telemetry-query → 4.174.253.122.
Stale Local DNS Cache	Local router/OS cached negative (Non-existent domain) lookup.	Verified via nslookup ... 1.1.1.1, enabled Chrome Secure DNS (1.1.1.1), or flushed local DNS (ipconfig /flushdns).
📌 Next Steps / Hardening (Production Checklist)
[ ] Permanently update the API base URL in the axion-ui source code via build-time environment variable and rebuild the Docker image.
[ ] Move DATABASE_URL credentials from plain YAML into Kubernetes Secrets / Azure Key Vault (CSI Driver).
[ ] Enable HTTPS / TLS (Port 443) on Azure Application Gateway using cert-manager or Let's Encrypt, then re-enable Cloudflare Proxy.
[ ] Configure CORS policies cleanly on the FastAPI backend for production domains.
👨‍💻 Author

Bhawesh Kumar — DevOps & Cloud Engineer
