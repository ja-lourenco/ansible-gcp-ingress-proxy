# GCP - Ingress Proxy with Ansible

An Ansible automation repository to provision Google Cloud Platform (GCP) network infrastructure, automate Cloudflare DNS management, and deploy a secure Nginx Reverse Proxy / Ingress Gateway.

This gateway acts as the single entry point (Layer 7 smart router) directing public internet traffic to a decoupled application ecosystem:
*   **Next.js Frontend & BFF** (Handles the main UI and `/api/proxy` requests)
*   **Nest.js API** (Handles core backend logic via `/api` requests)

---

## 🏗️ Architecture Blueprint

```text
                  [ Public Internet ]
                           │
                    Ports: 80 / 443
                           ▼
             ┌───────────────────────────┐
             │    GCP Compute Engine     │
             │   (Nginx Ingress Proxy)   │
             └─────────────┬─────────────┘
                           │
            ┌──────────────┴──────────────┐
            ▼                             ▼
    [ localhost:3000 ]            [ localhost:4000 ]
     Next.js Frontend              Nest.js Backend
       & BFF Layer                    API Layer
```

---

## ✨ Features

*   **Infrastructure as Code:** Automatically creates GCP Compute Engine firewall rules for HTTP/HTTPS access.
*   **Dynamic DNS:** Fetches the host VM's public IP address via the GCP link-local metadata service and updates Cloudflare A-records dynamically.
*   **SSL Automation:** Orchestrates Let's Encrypt `certbot` to generate, deploy, and enforce TLS certificates.
*   **Layer 7 Path Routing:** Intelligently maps endpoints to local backend containers or processes:
    *   `/api/proxy` ➔ Next.js Internal BFF
    *   `/api` ➔ Nest.js Backend API
    *   `/` ➔ Next.js Frontend UI

---

## 📂 Repository Structure

```text
├── Dockerfile.dev
├── LICENSE
├── README.md
├── ansible.cfg
├── inventories
│   └── dev
│       ├── group_vars
│       │   └── all.yaml
│       └── hosts.ini
├── playbooks
│   └── deploy-ingress-proxy.yaml
└── templates
    └── nginx-api.conf.j2
```

---

## 🚀 Getting Started

### Prerequisites

1.  **Ansible Installed** on your local machine / control node.
2.  **GCP Service Account** with standard compute networking permissions.
3.  **Cloudflare API Token** with `Zone.DNS` edit permissions.

### 1. Configuration (`all.yml`)

Ensure your environment variables are set inside `inventories/dev/group_vars/all.yml`:

```yaml
# GCP Configurations
gcp_project_id: "your-gcp-project-id"
firewall_rule_name: "allow-http-https-ingress"
firewall_target_service_accounts: ["your-service-account@://gserviceaccount.com"]

# DNS Configurations
domain_name: "example.com"
record: "api"
full_domain: "://example.com"
cloudflare_api_token: "your_cloudflare_secret_token"

# Backend Routing Ports
frontend_container_port: 3000
api_container_port: 4000
```

### 2. Execution

To run the full provisioning, configuration, and SSL lifecycle deployment, execute the following command from the root of the repository:

```bash
ansible-playbook -i inventories/dev/hosts playbooks/site.yml
```

---

## 🔒 Security Best Practices

### Secret Management
**Never commit the raw `all.yml` file with real cloud tokens to public version control.** 

It is highly recommended to encrypt your sensitive variables file using **Ansible Vault** before pushing changes:

```bash
# Encrypt the secrets file
ansible-vault encrypt inventories/dev/group_vars/all.yml

# Run the playbook with the vault password prompt
ansible-playbook -i inventories/dev/hosts playbooks/site.yml --ask-vault-pass
```

---

## 📄 License
This project is open-source software licensed under the [MIT License](LICENSE).
