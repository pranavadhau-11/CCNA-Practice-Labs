
# Multi-Area OSPF Routing and DHCP Network Implementation

## 📌 Project Overview

This project demonstrates the design and implementation of a multi-area enterprise network using **Cisco Packet Tracer**.

The network is designed using the OSPF (Open Shortest Path First) dynamic routing protocol to enable communication between multiple LAN networks across different OSPF areas.

DHCP (Dynamic Host Configuration Protocol) is used to automate IP address allocation to client devices, reducing manual configuration and simplifying network administration.

The topology follows a hierarchical routing architecture with Area 0 as the OSPF backbone, connected to Area 100 and Area 200.

## 🎯 Project Objectives

- Design a multi-area network topology.
- Implement OSPF dynamic routing.
- Configure OSPF Area 0, Area 100 and Area 200.
- Configure DHCP for automatic IP address allocation.
- Establish communication between different LAN networks.
- Understand router-to-router connectivity.
- Verify routing tables and OSPF neighbor relationships.
- Troubleshoot network connectivity issues.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco 2811 Router | Routing |
| Layer 2 Switch | LAN connectivity |
| OSPF | Dynamic routing |
| DHCP | Automatic IP allocation |
| IPv4 | Network addressing |
| Cisco IOS CLI | Device configuration |
| ICMP | Connectivity testing |

## 🏗️ Network Architecture

The network consists of three OSPF areas:

### Area 0 – Backbone Area
- Central OSPF backbone network.
- Connects Area 100 and Area 200.
- Provides inter-area routing.

### Area 100 – Left Network
- Contains two routers.
- Connects two separate LAN networks.
- Uses OSPF for route exchange with Area 0.

### Area 200 – Right Network
- Contains two routers.
- Connects two separate LAN networks.
- Exchanges routing information with Area 0.

## 🌐 IP Addressing Scheme

| Network | Network Address | Subnet Mask |
|---|---|---|
| LAN 1 | 10.0.0.0 | 255.0.0.0 |
| LAN 2 | 192.168.0.0 | Verify configured mask |
| LAN 3 | 172.16.0.0 | 255.255.0.0 |
| LAN 4 | 172.16.64.0 | 255.255.192.0 |
| Router Link 1 | 180.180.0.0 | 255.255.0.0 |
| Router Link 2 | 12.0.0.0 | 255.0.0.0 |
| Router Link 3 | 13.0.0.0 | 255.0.0.0 |
| Router Link 4 | 140.140.0.0 | 255.255.0.0 |

*Note: The addressing scheme is based on the topology labels. Verify the actual interface configurations before finalizing the documentation.*

## ⚙️ Project Implementation

### Module 1: Network Topology Design
- Created a network topology using Cisco Packet Tracer.
- Connected five routers and four switches.
- Connected twelve PCs across four LAN segments.
- Established router-to-router connections.

### Module 2: IP Address Configuration
- Assigned IP addresses to router interfaces.
- Configured network addressing for LAN segments.
- Configured appropriate subnet masks.
- Verified interface status.

### Module 3: OSPF Dynamic Routing Configuration
- Enabled OSPF routing on routers.
- Configured OSPF Process ID.
- Assigned routers to Area 0, Area 100 and Area 200.
- Advertised connected networks.
- Established OSPF neighbor relationships.
- Verified inter-area route learning.

### Module 4: DHCP Configuration
- Configured DHCP address pools for client LANs.
- Defined network addresses and subnet masks.
- Configured default gateways.
- Excluded reserved IP addresses from DHCP allocation.
- Enabled automatic IP configuration on PCs.

### Module 5: Network Connectivity Testing
- Verified IP address allocation using DHCP.
- Tested connectivity between PCs in different LANs.
- Checked OSPF neighbor relationships.
- Verified routing table entries.
- Used ICMP ping to test end-to-end connectivity.

## 💻 Important Cisco IOS Commands

### 1. Interface Configuration

```bash
enable
configure terminal

interface fastethernet 0/0
ip address <IP_ADDRESS> <SUBNET_MASK>
no shutdown
exit
```

### 2. OSPF Configuration

```bash
router ospf 1

network 10.0.0.0 0.255.255.255 area 100
network 180.180.0.0 0.0.255.255 area 100
```

Configure the appropriate network statements and area IDs on each router according to the topology.

### 3. DHCP Configuration

```bash
ip dhcp excluded-address 10.0.0.1 10.0.0.10

ip dhcp pool LAN1
network 10.0.0.0 255.0.0.0
default-router 10.0.0.1
dns-server 8.8.8.8
```

Create separate DHCP pools for the other LAN networks.

### 4. Verification Commands

```bash
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show ip ospf database
show ip dhcp binding
show ip dhcp pool
```

### 5. Connectivity Testing

```bash
ping <DESTINATION_IP>
tracert <DESTINATION_IP>
```

## 🧪 Expected Results

- OSPF routers establish neighbor relationships.
- Routes are learned dynamically through OSPF.
- Different OSPF areas communicate through Area 0.
- PCs receive IP addresses automatically through DHCP.
- Devices across different LAN networks communicate successfully.
- End-to-end connectivity is verified using ping.

## 📸 Project Screenshots

The following screenshots can be included as project evidence:

1. Complete Network Topology.
2. Router Interface IP Configuration.
3. OSPF Configuration.
4. OSPF Neighbor Verification.
5. OSPF Routing Table.
6. DHCP Pool Configuration.
7. DHCP IP Address Allocation on PCs.
8. Successful Ping Between Different LANs.
9. Traceroute Verification.

## 📚 Skills Demonstrated

- Network Topology Design
- IPv4 Addressing and Subnetting
- Cisco Router Configuration
- OSPF Dynamic Routing
- Multi-Area OSPF
- DHCP Configuration
- LAN and WAN Connectivity
- Routing Table Analysis
- Network Troubleshooting
- Cisco Packet Tracer

## 🚀 Learning Outcomes

Through this project, I gained practical experience in designing and configuring a multi-area enterprise network.

I developed an understanding of how OSPF enables dynamic route exchange between different areas and how DHCP simplifies client IP address management.

This project helped strengthen my practical networking knowledge and Cisco IOS command-line skills.

## 👨‍💻 Project Information

**Project Name:** Multi-Area OSPF Routing and DHCP Network Implementation

**Platform:** Cisco Packet Tracer

**Routing Protocol:** OSPF

**IP Configuration:** DHCP

**Project Type:** Networking Practical Project
