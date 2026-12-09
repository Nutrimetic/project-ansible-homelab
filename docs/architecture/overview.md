# Infrastructure Overview

## Overview

The homelab infrastructure is built around a Raspberry Pi 4 running Ansible as its configuration management platform.

The Raspberry Pi currently acts as both the Ansible control node and a managed host. It is also responsible for managing additional Linux hosts within the environment.

Infrastructure configuration is version-controlled using Git and hosted in a public GitHub repository.

## Configuration Management

Ansible is used to automate system configuration and infrastructure provisioning.

The current setup consists of:
- A Raspberry Pi acting as the Ansible control node.
- A local Git working copy containing playbooks, roles, variables and configuration files.
- Ansible roles responsible for managing individual system components.
- Additional managed hosts used for testing and experimentation.

The Raspberry Pi uses a local Ansible connection to manage itself.

## Network Overview

The Raspberry Pi currently has two network interfaces:

- `eth0`: connected to the home network and configured through DHCP.
- `enx00e04c361f75`: USB Ethernet interface with a static address of `10.0.50.1/24`, intended for the lab network.

The lab network is intended to evolve towards a segmented infrastructure with dedicated subnets, DHCP services and routing.

## Infrastructure Services

Infrastructure services are progressively integrated into the Ansible automation.

Current and planned components include:
- Netplan for network configuration.
- EEPROM configuration management.
- Kea DHCP for lab network address allocation.

Additional services will be documented as they are introduced.

## Evolution

The infrastructure is designed to evolve incrementally.

Future improvements include:
- Network segmentation using VLANs.
- Centralized DHCP and DNS services.
- Network routing and masquerading.
- Additional Linux hosts and infrastructure services.
- Improved monitoring and observability.