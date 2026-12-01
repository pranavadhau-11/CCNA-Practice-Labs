🌐 3 Router Static Routing & DHCP Configuration

📌 Project Overview

This project demonstrates the implementation of a multi-location network using Cisco Packet Tracer.

The network connects three different locations: Pune, Mumbai, and Delhi using three interconnected routers.

Static Routing is configured to establish communication between different LAN networks, while DHCP is implemented to dynamically assign IP addresses to end devices.

🎯 Project Objectives

- Design a network connecting three different locations.
- Configure three routers using Cisco IOS CLI.
- Implement static routing between routers.
- Configure DHCP for automatic IP address allocation.
- Implement IPv4 addressing and subnetting.
- Establish communication between different LAN networks.
- Verify end-to-end connectivity using ping.

🏗️ Network Topology

The network consists of:

Location| Devices

Pune| 1 Router, 1 Switch, 3 PCs

Mumbai| 1 Router, 1 Switch, 3 Laptops

Delhi| 1 Router, 1 Switch, 3 PCs

Total Network Devices:

- 3 Routers
  
- 3 Switches
  
- 9 End Devices

Network Topology Diagram

"Network Topology" (Screenshots/01-Network-Topology.png)

📡 IP Addressing Scheme

Subnet Mask: "255.224.0.0"

Network| Network Address| Subnet Mask

Pune LAN| 10.0.0.0/11| 255.224.0.0

Pune-Mumbai WAN| 10.32.0.0/11| 255.224.0.0

Mumbai LAN| 10.64.0.0/11| 255.224.0.0

Mumbai-Delhi WAN| 10.96.0.0/11| 255.224.0.0

Delhi LAN| 10.128.0.0/11| 255.224.0.0

🔌 Router Interface IP Addressing

Router| Interface| IP Address

Pune| Fa0/0| 10.0.0.1

Pune| Fa0/1| 10.32.0.1

Mumbai| Fa0/1| 10.32.0.2

Mumbai| Fa1/0| 10.96.0.1

Mumbai| Fa0/0| 10.64.0.1

Delhi| Fa0/1| 10.96.0.2

Delhi| Fa0/0| 10.128.0.1

⚙️ Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Static Routing
- Dynamic Host Configuration Protocol (DHCP)
- IPv4 Addressing
- Subnetting
- LAN and WAN Networking

🔧 Configurations Implemented

1. Static Routing

Configured static routes on all three routers using the "ip route" command.

ip route destination-network subnet-mask next-hop

Static routing enables communication between Pune, Mumbai, and Delhi networks.

2. DHCP Configuration

Configured DHCP to dynamically assign IP addresses to end devices.

DHCP configuration includes:

- DHCP Pool
- Network Address
- Subnet Mask
- Default Gateway
- Dynamic IP Address Allocation

3. Network Verification

Commands used for verification:

show ip interface brief
show ip route
show ip dhcp binding
show running-config

End-device commands:

ipconfig
ping destination-ip

🧪 Testing & Verification

The following network tests are performed:

- Router interface status verification.
- Static routing table verification.
- DHCP IP address allocation verification.
- Pune to Mumbai connectivity testing.
- Pune to Delhi connectivity testing.
- End-to-end network communication testing.

📸 Project Screenshots

1. Network Topology

"Network Topology" (Screenshots/01-Network-Topology.png)

2. Router Configurations

- Pune Router Configuration
- Mumbai Router Configuration
- Delhi Router Configuration

3. DHCP Configuration

"DHCP Configuration" (Screenshots/05-DHCP-Configuration.png)

4. DHCP IP Assignment

"DHCP IP Assignment" (Screenshots/06-DHCP-IP-Assignment.png)

5. Static Routing Table

"Static Routing Table" (Screenshots/07-Static-Routing-Table.png)

6. Connectivity Testing

"Pune to Mumbai Ping" (Screenshots/08-Ping-Test-Pune-to-Mumbai.png)

"Pune to Delhi Ping" (Screenshots/09-Ping-Test-Pune-to-Delhi.png)

📂 Project Structure

3-Router-Static-Routing-DHCP/
│
├── README.md

│
├── Packet-Tracer/
│   └── Network.pkt
│

├── Configuration/
│   ├── Pune-Router.txt
│   ├── Mumbai-Router.txt
│   └── Delhi-Router.txt
│

├── Screenshots/
│
├── 01-Network-Topology.png
│   ├── 02-Pune-Router-Configuration.png
│   ├── 03-Mumbai-Router-Configuration.png
│   ├── 04-Delhi-Router-Configuration.png
│   ├── 05-DHCP-Configuration.png
│   ├── 06-DHCP-IP-Assignment.png
│   ├── 07-Static-Routing-Table.png
│   ├── 08-Ping-Test-Pune-to-Mumbai.png
│   └── 09-Ping-Test-Pune-to-Delhi.png
│

└── Documentation/
    └── IP-Addressing.txt

📚 Skills Demonstrated

- Cisco Router Configuration
- Static Routing
- DHCP Configuration
- IPv4 Addressing
- Subnetting
- LAN/WAN Networking
- Network Troubleshooting
- Cisco Packet Tracer

👨‍💻 Author

Pranav Adhav

Aspiring Linux System Administrator | Cloud & DevOps Enthusiast
