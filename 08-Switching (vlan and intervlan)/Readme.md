# VLAN Switching, DHCP & Inter-VLAN Routing | Cisco Packet Tracer

## Project Overview
Designed and implemented a departmental network using Cisco Packet Tracer. Configured VLANs on a Layer 2 switch and implemented DHCP and Inter-VLAN Routing on a Cisco router using the Router-on-a-Stick method.

The network connects three departments: Sales, Manager, and Accounts, with separate VLANs and automatic IP address allocation.

## Network Topology
- 1 Cisco Router
- 1 Layer 2 Switch
- 9 PCs
- 3 VLANs

## Network Architecture

| Department | VLAN ID | Switch Ports | Network Address | Gateway |
|---|---:|---|---|---|
| Sales | 10 | Fa0/1–Fa0/3 | 10.0.0.0/10 | 10.0.0.1 |
| Manager | 20 | Fa0/4–Fa0/6 | 10.64.0.0/10 | 10.64.0.1 |
| Accounts | 30 | Fa0/7–Fa0/9 | 10.128.0.0/10 | 10.128.0.1 |

**Subnet Mask:** `255.192.0.0`

## Technologies Used
- Cisco Packet Tracer
- VLAN Switching
- DHCP
- Inter-VLAN Routing
- Router-on-a-Stick
- IEEE 802.1Q Trunking
- IPv4 Addressing and Subnetting

## Implementation Details

### 1. VLAN Configuration – Switch
- Created VLAN 10 (Sales).
- Created VLAN 20 (Manager).
- Created VLAN 30 (Accounts).
- Assigned access ports to respective VLANs.
- Configured trunk connection between switch and router.

### 2. DHCP Configuration – Router
- Created three DHCP pools for different VLANs.
- Configured network addresses and default gateways.
- Enabled automatic IP address allocation.
- Verified DHCP IP assignments on all PCs.

### 3. Inter-VLAN Routing – Router
- Configured three router subinterfaces on FastEthernet 0/0.
- Configured IEEE 802.1Q encapsulation.
- Assigned gateway IP addresses to each subinterface.
- Enabled communication between different VLANs.

## Verification & Testing

**Switch Commands**
```bash
show vlan brief
show interfaces trunk
show running-config
```

**Router Commands**
```bash
show ip interface brief
show ip dhcp binding
show ip dhcp pool
show ip route
show running-config
```

**PC Commands**
```bash
ipconfig
ping 10.0.0.1
ping 10.64.0.1
ping 10.128.0.1
```

## Project Outcomes
- Successfully implemented three departmental VLANs.
- Configured centralized DHCP services on the router.
- Enabled communication between different VLANs.
- Implemented Router-on-a-Stick Inter-VLAN Routing.
- Practiced enterprise network segmentation and troubleshooting.

## Repository Structure
```text
VLAN-DHCP-InterVLAN-Routing/
│
├── README.md
├── vlan-intervlan-switching.pkt
│
└── screenshots/
    ├── network-topology.png
    ├── vlan-configuration.png
    ├── dhcp-configuration.png
    └── inter-vlan-connectivity.png
```

## Skills Demonstrated
Cisco Networking | VLAN Switching | DHCP Configuration | Inter-VLAN Routing | Router-on-a-Stick | 802.1Q Trunking | IPv4 Subnetting | Network Troubleshooting

## Project Information
**Project Type:** CCNA Practical Networking Project  
**Platform:** Cisco Packet Tracer  
**Domain:** Computer Networking
