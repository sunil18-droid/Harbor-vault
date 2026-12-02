# Harbor and HashiCorp Vault – DevOps Assessment

This repository contains hands-on practical implementations of Harbor Container Registry and HashiCorp Vault.

## 1. Harbor Container Registry

- Installed Harbor v2.13.2 using Docker Compose.
- Configured HTTPS with TLS certificates.
- Created a private project and user.
- Configured Docker authentication.
- Pushed and pulled Docker images.
- Verified repositories through the Harbor dashboard.

## 2. HashiCorp Vault

- Installed and configured HashiCorp Vault.
- Initialized and unsealed Vault.
- Configured token authentication.
- Enabled the KV v2 secrets engine.
- Stored and retrieved application secrets.
- Created a custom read-only policy.
- Tested restricted access and verified write denial.

## Repository Structure

- `harbor/` – Harbor installation and configuration documentation.
- `vault/` – Vault implementation documentation and policy.

## Security

- No root tokens, unseal keys, passwords, or private TLS keys are included.
- Example credentials are for lab demonstration only.
