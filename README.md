# Wireshark Network Traffic Analysis

## Overview

In this hands-on network traffic analysis project, I performed in a virtual enterprise lab using Wireshark. This lab demonstates protocal analysis, packet inspection, and basic network reconnaissance techniques by capturing and analyzing traffic generated between Windows Server, Windows 10, and Kali Linux Virtual Machines.

## Lab Objectives

- Capture live network traffic in an isolated enterprise lab.
- Analyze common network protocols.
- Understand how devices communicate on a LAN.
- Examine packets generated during network reconnaissance.
- Improve packet analysis skills using Wireshark.

## Lab Environment 
| Component | Details |
|-----------|---------|
| **Hypervisor** | Proxmox VE |
| **Attacker VM** | Kali Linux |
| **Server VM** | Windows Server 2022 |
| **Client VM** | Windows 10 |
| **Domain** | ajlab.local |
| **Network** | 10.10.10.0/24 |
| **Network Interface** | vmbr1 (Isolated Internal Network) |
| **Traffic Analysis Tool** | Wireshark |
| **Scanning Tool** | Nmap |
| **DNS Server** | Windows Server 2022 (10.10.10.10) |
| **Capture Interface** | Kali Linux `eth1` |

## Network Diagram

<img width="460" height="400" alt="ChatGPT Image Jul 12, 2026, 11_40_35 PM" src="https://github.com/user-attachments/assets/35add5ba-8673-40b9-b88a-287f1b6afe23" />

# 1. ARP Analysis

ARP is a foundational networking protocol used to map logical IP addresses to physical MAC addresses within a local network.
This demonstates how a device discovers another device's MAC address before sending IP packets.

<img width="750" height="600" alt="Screenshot 2026-07-12 204123" src="https://github.com/user-attachments/assets/48aa75bc-b377-4dd6-9db2-0441c655bf25" />
