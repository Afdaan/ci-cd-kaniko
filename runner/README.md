# Jenkins CI/CD Pipeline with Kaniko on Kubernetes

## Overview

This repository contains a **sanitized version of a production Jenkins pipeline** used to build and deploy containerized microservices to Kubernetes.

The pipeline demonstrates a **cloud-native CI/CD workflow** using Jenkins running on Kubernetes, **Kaniko for container image builds**, and automated deployment to Kubernetes clusters.  
All sensitive company-specific details (domains, credentials, and internal identifiers) have been anonymized, while the pipeline structure and logic remain close to the real production setup.

---

## Key Features

- Jenkins pipeline executed using **Kubernetes agents**
- **Kaniko-based Docker image builds** (no privileged Docker required)
- Image push to a **private container registry**
- Automated image tag management
- Deployment to Kubernetes using `kubectl`
- Support for:
  - Deployment manifests
  - External secrets
  - Horizontal Pod Autoscaler (HPA)
- Slack notifications for deployment status
- Parameterized pipeline for multi-service and multi-environment usage

---

## Pipeline Flow

1. Update and increment Docker image tag based on existing Kubernetes manifests
2. Checkout application source code from Git
3. Build container image using **Kaniko**
4. Push image to private registry
5. Apply Kubernetes manifests (Deployment, ExternalSecret, HPA)
6. Send deployment status notifications

---

## Credentials Management

All sensitive credentials are **securely stored and managed in Jenkins**, including:
- Container registry credentials
- Kubernetes server access
- SSH keys
- Vault address and token
- Slack notification token

No secrets or credentials are hardcoded in the repository.

---

## Technologies Used

- Jenkins
- Kubernetes
- Kaniko
- Docker
- Vault
- Slack (notifications)

---

## Notes

This repository is intended to demonstrate **CI/CD design, pipeline structure, and cloud-native practices**.  
It is not a copy-paste production setup, but a representative example of a real-world pipeline used in production environments.

---

## Disclaimer

This is a sanitized and generalized version of a production pipeline.  
All credentials, domains, and internal infrastructure details have been replaced with placeholders for security reasons.

