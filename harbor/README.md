# Harbor Container Registry

## Overview

Installed and configured Harbor v2.13.2 as a private container registry using Docker Compose.

## Implementation

1. Installed Harbor using the online installer.
2. Configured Harbor with Docker Compose.
3. Configured HTTPS using a self-signed TLS certificate.
4. Created the private project `devops-project`.
5. Created the user `devopsuser` and assigned the Developer role.
6. Configured Docker to trust the Harbor certificate.
7. Logged in to Harbor using Docker CLI.
8. Pulled the official Nginx image.
9. Tagged and pushed the image to Harbor.
10. Removed the local tagged image and pulled it back from Harbor.

## Registry Details

- Harbor Version: 2.13.2
- Registry URL: `https://192.168.0.15`
- Project: `devops-project`
- Repository: `nginx`
- Image Tag: `v1`

## Verification

- Harbor containers were running and healthy.
- Docker login succeeded.
- Image push succeeded.
- Image pull succeeded.
- Repository was visible in the Harbor dashboard.

## Security

TLS private keys, passwords, and live configuration files are not included in this repository.
