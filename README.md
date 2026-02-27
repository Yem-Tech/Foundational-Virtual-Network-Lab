# Foundational Virtual Network Lab

## Overview

This project presents the design and deployment of a foundational virtual network lab created for hands-on cybersecurity training and experimentation. The environment simulates a multi-location enterprise network infrastructure, providing a safe and isolated space to practice system configuration, access management, monitoring, and core network security concepts.

The entire lab is hosted within VirtualBox, ensuring controlled testing conditions without affecting any live systems.

---

## Lab Architecture

### Virtual Machines

The environment consists of the following systems:

- Windows Server (Primary host)
- Windows 8 Client – Workstation 1
- Windows 8 Client – Workstation 2
- Windows 8 Client – Workstation 3
- Windows 8 Client – Workstation 4
- Windows 8 Client – Workstation 5
- Windows 8 Client – Workstation 6

All machines operate on the same internal virtual network to replicate real-world internal communication between hosts.

---

### Sample Network Addressing

- Server → 10.0.2.15
- Workstation 1 → 10.0.2.3
- Workstation 2 → 10.0.2.4
- Workstation 3 → 10.0.2.5
- Workstation 4 → 10.0.2.6
- Workstation 5 → 10.0.2.7
- Workstation 6 → 10.0.2.8

---

## Project Objectives

- Design a functional virtual enterprise network environment
- Establish and verify internal host connectivity
- Perform basic system administration tasks
- Analyze firewall rules and ICMP behavior
- Apply foundational access control concepts
- Build a platform for future cybersecurity testing exercises

---

## Tasks Completed

- Installed and configured VirtualBox environment
- Deployed Windows Server and Windows client machines
- Configured static IP addressing
- Validated connectivity using network diagnostic tools (e.g., ping)
- Investigated firewall-related ICMP filtering behavior
- Confirmed bidirectional communication between systems

---

## Technologies Utilized

- Oracle VirtualBox
- Windows Server
- Windows 8
- TCP/IP networking
- Network troubleshooting utilities

---

## Planned Enhancements

Future improvements to expand the lab’s capabilities include:

- Active Directory setup and configuration
- Domain integration for client machines
- Group Policy deployment and testing
- SIEM integration for centralized monitoring
- Vulnerability assessment environment
- Integration of a Linux-based attacker machine

---

## Project Purpose

This lab environment functions as a practical training platform for developing skills in cybersecurity, system administration, and network troubleshooting. It allows simulation of enterprise-style scenarios in a risk-free setting.

---

## Learning Outcomes

Through building and testing this lab, I strengthened practical knowledge in:

- Virtual networking architecture
- Windows system configuration and management
- Access control and permission structures
- Firewall behavior and traffic filtering
