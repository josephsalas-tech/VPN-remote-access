# VPN Remote Access Lab – Secure Access to Homelab Infrastructure Using Tailscale

## Overview

This project documents the deployment of a secure remote access solution using **Tailscale VPN** to remotely access my homelab infrastructure when away from home.

The goal of this project was to create a secure and reliable method for connecting external devices such as my laptop and a remote desktop system to my internal homelab environment without exposing services directly to the public internet.

This setup allows remote access to:
- TrueNAS SMB shares
- Proxmox VE web interface
- Virtual machines hosted in the homelab
- Internal network services
- Administrative systems

The project simulates real-world remote administration practices commonly used in enterprise IT and managed service provider (MSP) environments.

---

# Project Goals

- Securely access homelab infrastructure remotely
- Avoid exposing internal services directly through public port forwarding
- Maintain remote access to NAS storage and virtual machines
- Practice VPN deployment and troubleshooting
- Create a scalable remote administration solution

---

# Infrastructure Overview

| Component | Purpose |
|-----------|---------|
| Tailscale VM | VPN gateway / remote access node |
| Proxmox VE | Virtualization platform |
| TrueNAS SCALE | Network-attached storage |
| Windows Systems | Remote client devices |
| Laptop | Remote administrative access |
| Remote Desktop System | External remote endpoint |

---

# Network Architecture

```text
Remote Laptop / Desktop
            |
        [ Tailscale VPN ]
            |
       Encrypted Tunnel
            |
      [ Homelab Tailscale VM ]
            |
      Internal Homelab Network
            |
 ┌──────────┼──────────┐
 |          |          |
TrueNAS   Proxmox    Virtual Machines
```

---

# Why Tailscale?

Tailscale was selected because it provides:

- Secure encrypted VPN connectivity
- Simplified deployment
- NAT traversal without complex firewall configuration
- Remote access without exposing services publicly
- Cross-platform compatibility
- Easy peer-to-peer connectivity

This approach allowed secure remote access while avoiding traditional VPN complexity and excessive port forwarding.

---

# Implementation Process

## Phase 1 – VPN Deployment
- Deployed a dedicated Tailscale VM within the homelab environment
- Installed and configured Tailscale
- Joined the VPN network using authenticated endpoints

---

## Phase 2 – Client Integration
Configured remote devices including:
- Personal laptop
- Remote desktop system

Each device was authenticated and connected through the encrypted Tailscale network.

---

## Phase 3 – Resource Validation
Verified remote connectivity to:
- TrueNAS SMB shares
- Proxmox VE dashboard
- Internal virtual machines
- Internal IP-based services

---

# Remote Access Use Cases

## NAS File Access
Remote systems were able to securely access:
- SMB network shares
- Personal files
- Media storage

---

## Homelab Administration
Remote access enabled:
- VM management through Proxmox
- Service troubleshooting
- System monitoring
- Administrative maintenance

---

## Off-Site Troubleshooting
The VPN allowed continued administration and troubleshooting even when physically away from the homelab environment.

---

# Validation & Testing

## Successful Validation Tests
- Remote connection established from external networks
- Accessed Proxmox web interface remotely
- Successfully connected to SMB shares
- Verified encrypted communication through Tailscale

---

## Screenshots to Capture

### Tailscale
- Connected devices dashboard
- VPN status page
- Assigned Tailscale IP addresses

---

### Proxmox
- Remote access to Proxmox dashboard
- VM management remotely

---

### TrueNAS
- SMB share access remotely
- Network storage visibility

---

# Security Considerations

## Security Goals
- Avoid unnecessary public exposure of services
- Use encrypted VPN communication
- Restrict remote access to authenticated devices only
- Minimize attack surface compared to direct port forwarding

---

## Best Practices Applied
- Limited VPN access to trusted devices
- Used secure authentication methods
- Avoided exposing NAS and hypervisor services directly to the internet

---

# Skills Demonstrated

- VPN deployment and configuration
- Secure remote administration
- Network troubleshooting
- Remote SMB access
- Virtualization infrastructure management
- Secure access design
- Cross-device connectivity validation

---

# Challenges & Lessons Learned

## Key Lessons
- VPN-based remote access is significantly safer than exposing services publicly
- NAT traversal simplifies remote connectivity across different networks
- Proper segmentation and authentication are critical for remote administration
- Remote troubleshooting requires careful planning and validation

---

# Future Improvements

- Implement subnet routing for broader VLAN access
- Add remote monitoring and alerting
- Integrate VPN access with centralized logging
- Configure role-based remote access controls
- Expand secure access to mobile devices

---

# Why This Project Matters

Remote access and secure connectivity are foundational skills in modern IT environments. This project demonstrates practical experience with:

- VPN technologies
- Remote systems administration
- Secure infrastructure access
- Network troubleshooting
- Remote homelab management

These skills are highly relevant to:
- Help desk roles
- MSP support environments
- Systems administration
- School district IT support
- Remote support workflows

---

# Resume / LinkedIn Summary

Deployed and documented a secure remote access solution using Tailscale VPN to remotely manage homelab infrastructure, access NAS resources, and administer Proxmox-hosted virtual machines without exposing internal services directly to the public internet.
