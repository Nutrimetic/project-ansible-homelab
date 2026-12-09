# Ansible Homelab

Personal homelab infrastructure managed with Ansible.

This repository contains the automation code used to configure, maintain and progressively expand my personal infrastructure.

## Objectives

The project aims to build a maintainable, reproducible and resilient infrastructure through automation.

Key objectives:

- Automate Linux system configuration and maintenance.
- Manage network configuration and services.
- Deploy and maintain infrastructure services.
- Apply Ansible best practices, particularly idempotency and modularity.
- Version and track infrastructure changes through Git.
- Minimize manual intervention.

## Technologies

| Technology | Purpose                       |
| ---------- | ----------------------------- |
| Ansible    | Infrastructure automation     |
| Python     | Ansible execution environment |
| Git        | Version control               |
| Linux      | Target operating system       |

Additional technologies will be documented as they are integrated into the infrastructure.

## Project scope

Planned areas of development include:

- Linux system configuration
- Network configuration and segmentation
- DHCP and DNS services
- Infrastructure monitoring
- Containerization and Kubernetes

## Design principles

The project follows a few core principles:

- **Idempotency:** running a playbook repeatedly should converge towards the desired state without unnecessary changes.
- **Modularity:** automation should be organized into reusable roles and tasks.
- **Maintainability:** configuration and automation should remain easy to understand and evolve.
- **Reproducibility:** infrastructure should be recoverable from version-controlled configuration.
- **Documentation:** technical decisions and operational procedures should be documented.

## Project status

This project is under active development.

The repository structure, automation workflows and infrastructure capabilities will evolve progressively as the homelab grows.

## Documenta

Technical documentation and infrastructure decisions will be maintained alongside the automation code.

See the `docs/` directory for detailed documentation as the project develops.tion


## Environment

| Component | Version |
|---|---|
| Hardware | Raspberry Pi 4 Model B Rev 1.5 |
| Operating System | Ubuntu Server 24.04 LTS |
| Architecture | ARM64 |
| Ansible | To be documented |
| Python | To be documented |
