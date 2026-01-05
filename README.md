# CI/CD and DevOps Portfolio

## Overview

This repository contains examples of CI/CD and DevOps workflows that represent real-world patterns I have used in production environments.

The main goal of this repository is to showcase CI/CD pipeline design, Kubernetes-based workflows, container image builds, and deployment automation. It is intended for code review and technical evaluation rather than as a ready-to-run production system.

Some components in this repository are sanitized versions of production setups. Sensitive information such as internal domains, credentials, and infrastructure details have been anonymized.

I will add more pipelines and examples to this repository later if needed.

## Repository Structure

.
├── runner/
│   ├── Jenkinsfile
│   └── README.md
└── README.md

The runner directory contains a Jenkins CI/CD pipeline that demonstrates how containerized microservices are built and deployed to Kubernetes using Kaniko. A detailed explanation of the pipeline can be found in runner/README.md.

## Purpose

This repository is designed to demonstrate:
- CI/CD pipeline structure and design
- Cloud-native build and deployment practices
- Kubernetes-focused workflows for microservices
- Secure credential handling using Jenkins

## Credentials and Security

All credentials referenced in this repository, including container registry access, Kubernetes access, Vault tokens, SSH keys, and notification tokens, are securely stored and managed using Jenkins credentials.

No secrets or sensitive data are stored directly in this repository.

## Notes

This repository does not represent a full production environment. It focuses on pipeline logic and workflow design rather than infrastructure provisioning.

## Disclaimer

This is a sanitized and generalized version of production CI/CD workflows. Any names, domains, or identifiers used in this repository are placeholders and do not refer to real systems.

