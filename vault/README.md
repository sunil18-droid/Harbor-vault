# HashiCorp Vault

## Overview

Installed and configured HashiCorp Vault to manage application secrets securely.

## Implementation

1. Installed HashiCorp Vault.
2. Configured Vault with file-based storage.
3. Configured HTTPS using TLS certificates.
4. Initialized Vault with 5 key shares and a threshold of 3.
5. Unsealed Vault using the required keys.
6. Logged in using the initial root token.
7. Enabled the KV v2 secrets engine.
8. Stored application credentials in Vault.
9. Retrieved stored secrets using the Vault CLI.
10. Created a custom read-only access policy.
11. Created a restricted token using the policy.
12. Verified that reading was allowed and writing was denied.

## Configuration

- Vault UI/API: `https://127.0.0.1:8200`
- Storage: File
- Secrets Engine: KV v2
- Secrets Path: `secret/myapp`
- Policy: `myapp-policy`

## Verification

- Vault initialized successfully.
- Vault unsealed successfully.
- Vault service was active.
- Secret storage and retrieval succeeded.
- Restricted token could read the secret.
- Restricted token was denied write access.

## Security

Root tokens, unseal keys, passwords, and TLS private keys are not included in this repository.
