Cisco Packet Tracer | Multi-Router Network Implementation

A practical networking project demonstrating multi-router network design, DHCP configuration, and dynamic routing using RIP in Cisco Packet Tracer.

---

Project Overview

This project focuses on designing and implementing a multi-router network environment using Cisco Packet Tracer.

The network consists of three routers, three switches, and nine end devices. Each router is configured with a separate DHCP pool to provide automatic IP address allocation to connected devices.

RIP (Routing Information Protocol) is implemented to enable dynamic route exchange and communication between different networks.

Network Topology

Network Components:

Component| Quantity

Routers| 3

Switches| 3
PCs| 9

Routing Protocol| RIP

IP Addressing| IPv4

DHCP Pools| 3

"Network Topology" (Screenshots/01-network-topology.png)

Technologies & Protocols

- Cisco Packet Tracer – Network simulation and implementation.
- DHCP – Automatic IP address assignment to end devices.
- RIP – Dynamic routing between interconnected routers.
- IPv4 – Logical addressing for network communication.
- Ethernet – Wired connectivity between network devices.

Implementation & Configuration

1. Network Topology Design

- Designed a network using three routers and three switches.
- Connected nine PCs across three LAN environments.
- Established inter-router connectivity.

2. DHCP Configuration

- Configured individual DHCP pools on all three routers.
- Enabled automatic IP address allocation.
- Configured default gateway information for connected devices.
- Verified DHCP address assignments.

3. RIP Configuration

- Configured RIP on all three routers.
- Advertised the required networks.
- Enabled dynamic routing information exchange.
- Verified learned routes using routing tables.

IP Addressing Scheme

Network| Network Address
LAN 1| 10.0.0.0/8
LAN 2| 192.168.0.0/24
LAN 3| 172.16.0.0
Router Link 1| 180.180.0.0
Router Link 2| 140.140.0.0

Note: Refer to the actual Packet Tracer configuration for the complete subnet masks and interface addressing.

Verification & Testing

The following Cisco IOS commands are used to verify configurations:

Interface Status

show ip interface brief

Routing Table

show ip route

Routing Protocol Information

show ip protocols

DHCP Address Bindings

show ip dhcp binding

Connectivity Testing

ping <destination-IP>

Learning Outcomes

Through this project, I gained practical experience in:

- Designing multi-router network topologies.
- Configuring DHCP services on multiple routers.
- Implementing dynamic routing using RIP.
- Understanding IPv4 addressing and subnetting.
- Configuring router-to-router connectivity.
- Verifying routing tables and DHCP assignments.
- Performing basic network connectivity troubleshooting.

Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

---

Project Category: Computer Networking

Focus Areas: Routing | Switching | DHCP | IPv4 | Network Configuration
