EIGRP Dynamic Routing Configuration – Cisco Packet Tracer

Project Overview

This project demonstrates the configuration and implementation of EIGRP (Enhanced Interior Gateway Routing Protocol) in a multi-router network using Cisco Packet Tracer.

The network consists of three routers connected through different networks. Each router connects to a LAN containing multiple PCs. EIGRP is configured to enable dynamic routing and communication between all connected networks.

Network Topology

The project includes:

- 3 Cisco 2811 Routers
- 
- 3 Cisco 2960 Switches
- 
- 9 End Devices (PCs)
- 
- EIGRP Dynamic Routing Protocol
- 
- 3 LAN Networks
- 
- 2 Router-to-Router Networks

IP Addressing Scheme

Network| Network ID| Default Gateway

LAN 1| 10.0.0.0/8| 10.0.0.1

LAN 2| 192.168.0.0/24| 192.168.0.1

LAN 3| 172.16.0.0/16| 172.16.0.1

Router Link 1| 180.180.0.0/24| N/A

Router Link 2| 140.140.0.0/24| N/A

Technologies Used

- Cisco Packet Tracer
- 
- Cisco IOS CLI
- 
- EIGRP Dynamic Routing
- 
- IPv4 Addressing
- 
- LAN Networking
- 
- Router and Switch Configuration

EIGRP Configuration

EIGRP is configured on all three routers using the same Autonomous System (AS) number.

Router 1

enable
configure terminal
router eigrp 100
network 10.0.0.0
network 180.180.0.0
no auto-summary
end

Router 2

enable
configure terminal
router eigrp 100
network 180.180.0.0
network 140.140.0.0
network 192.168.0.0
no auto-summary
end

Router 3

enable
configure terminal
router eigrp 100
network 140.140.0.0
network 172.16.0.0
no auto-summary
end

Verification Commands

The following commands are used to verify EIGRP configuration and routing:

show ip eigrp neighbors
show ip route
show ip protocols
show ip eigrp topology

Project Objectives

- Understand EIGRP dynamic routing.
- Configure EIGRP on multiple routers.
- Establish neighbor relationships between routers.
- Exchange routing information dynamically.
- Enable communication between different LAN networks.
- Verify connectivity using ping commands.

Expected Result

All three LAN networks should communicate with each other through EIGRP dynamic routing.

Successful communication can be verified using the ping command between PCs belonging to different networks.

Conclusion

This project demonstrates how EIGRP dynamically exchanges routing information between multiple Cisco routers and enables end-to-end communication across different networks using Cisco Packet Tracer.
