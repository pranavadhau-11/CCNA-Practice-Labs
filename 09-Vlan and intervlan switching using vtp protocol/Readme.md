# VTP-Based VLAN Switching and Inter-VLAN Routing

## Project Overview

This project demonstrates the implementation of a VLAN-based enterprise network using Cisco Packet Tracer. It uses **VTP (VLAN Trunking Protocol)** to manage VLAN information across multiple switches and **Inter-VLAN Routing** to enable communication between different VLANs.

The network includes multiple Cisco switches, a router, PCs, and laptops. DHCP is configured to dynamically assign IP addresses to end devices.

## Project Objectives

- Configure VLAN 10, VLAN 20, and VLAN 30.
- Implement VTP Server, Client, and Transparent modes.
- Configure trunk links between switches.
- Implement Router-on-a-Stick using IEEE 802.1Q encapsulation.
- Configure DHCP pools for automatic IP allocation.
- Enable communication between different VLANs.
- Understand enterprise network segmentation and management.

## Network Topology

The network consists of:

- 1 Cisco Router
- 6 Cisco 2950 Switches
- Multiple PCs and laptops
- 3 VLANs (10, 20, 30)
- VTP Server, Client, and Transparent switch configurations

## VLAN Configuration

| VLAN ID | Department | Network |
|---|---|---|
| VLAN 10 | Sales | 10.0.0.0/10 |
| VLAN 20 | Management | 10.64.0.0/10 |
| VLAN 30 | Accounts | 10.128.0.0/10 |

**Subnet Mask:** 255.192.0.0

## VTP Configuration

VTP is used to distribute VLAN information between switches.

| Switch | VTP Mode | Purpose |
|---|---|---|
| Switch0 | Server | Creates and manages VLANs |
| Switch1 | Client | Receives VLAN information |
| Switch2 | Client | Receives VLAN information |
| Switch3 | Client | Receives VLAN information |
| Switch4 | Transparent | Maintains independent VLAN configuration |

*VTP domain name, version, and password must be configured consistently where required.*

## Inter-VLAN Routing

Router-on-a-Stick is implemented using subinterfaces and IEEE 802.1Q encapsulation.

| Interface | VLAN | Gateway IP |
|---|---|---|
| Fa0/0.1 | VLAN 10 | 10.0.0.1 |
| Fa0/0.2 | VLAN 20 | 10.64.0.1 |
| Fa0/0.3 | VLAN 30 | 10.128.0.1 |

## DHCP Configuration

Three DHCP pools are configured to automatically assign IP addresses to devices in their respective VLANs.

| DHCP Pool | Network | Default Gateway |
|---|---|---|
| Pool 10 | 10.0.0.0/10 | 10.0.0.1 |
| Pool 20 | 10.64.0.0/10 | 10.64.0.1 |
| Pool 30 | 10.128.0.0/10 | 10.128.0.1 |

## Technologies & Protocols Used

- Cisco Packet Tracer
- VLAN (Virtual Local Area Network)
- VTP (VLAN Trunking Protocol)
- DHCP (Dynamic Host Configuration Protocol)
- Inter-VLAN Routing
- IEEE 802.1Q
- Trunking
- Router-on-a-Stick
- IPv4 Addressing

## Implementation Steps

1. Created the network topology using Cisco Packet Tracer.
2. Configured VTP Server, Client, and Transparent modes.
3. Created VLAN 10, VLAN 20, and VLAN 30.
4. Configured trunk connections between switches.
5. Assigned switch access ports to their respective VLANs.
6. Configured router subinterfaces for Inter-VLAN Routing.
7. Created DHCP pools for automatic IP allocation.
8. Connected end devices and verified network communication.

## Verification Commands

```bash
show vlan brief
show vtp status
show interfaces trunk
show interfaces switchport
show ip interface brief
show ip dhcp binding
show ip route
```

**Connectivity Testing:**

```bash
ping 10.0.0.1
ping 10.64.0.1
ping 10.128.0.1
```

Test communication between devices belonging to different VLANs.

## Project Outcomes

- Successfully designed a multi-switch VLAN network.
- Implemented centralized VLAN management using VTP.
- Configured DHCP for automatic IP address assignment.
- Enabled communication between different VLANs using Inter-VLAN Routing.
- Practiced enterprise-level switching and routing concepts.

## Learning Outcomes

Developed practical knowledge of VLAN segmentation, VTP operation, trunk configuration, DHCP services, and Layer 3 communication between different network segments.

## Tools

**Cisco Packet Tracer | Cisco IOS CLI | Networking | Switching | Routing**

---

**Project Type:** CCNA Networking Practical Project  
**Domain:** Computer Networking  
**Status:** Implemented in Cisco Packet Tracer
