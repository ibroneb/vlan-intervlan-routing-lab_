# VLAN Segmentation + Inter-VLAN Routing Lab

## Project Goal

Simulate a small enterprise network with segmented departments using VLANs and enforce departmental security policies through router-based access control lists.

## Overview

This project demonstrates the design and implementation of a segmented network using VLANs, router-on-a-stick inter-VLAN routing, and extended ACLs to enforce departmental security policies.

The lab was built in Cisco Packet Tracer and simulates a small enterprise network with three departments.

Departments:
- HR (VLAN 10)
- Sales (VLAN 20)
- IT (VLAN 30)

The router performs inter-VLAN routing while an extended ACL enforces a policy preventing HR from initiating communication with IT.



## Network Topology

![Network Topology](topology/network-topology.png)

Router: Cisco 2911  
Switch: Cisco 2960  

Devices:
- PC1 – HR
- PC2 – Sales
- PC3 – IT

Topology:

PC1 ---\
        \
         Switch --- Router
        /
PC2 ---/

PC3 ---/


## VLAN Design

| VLAN | Department | Network | Gateway |
|-----|-------------|---------|--------|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Sales | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |


## Key Technologies

- VLAN Segmentation
- 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- Extended Access Control Lists
- MAC Address Table Learning
- Spanning Tree Protocol


## Security Policy

HR is restricted from initiating communication with IT.

Policy Rules:

HR → IT  Blocked  
HR → Sales  Allowed  
IT → HR  Allowed  

This was achieved by denying HR initiated ICMP echo requests to VLAN 30 while allowing ICMP echo replies for IT initiated diagnostics.


## Traffic Flow Demonstration

The following tests demonstrate the security policy implemented using extended ACLs.

### HR attempting to reach IT (Blocked)

Command:
ping 192.168.30.10

Result:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Explanation:
The extended ACL denies ICMP echo requests from VLAN 10 (HR) to VLAN 30 (IT).

### HR communicating with Sales (Allowed)

Command:
ping 192.168.20.10

Result:

Reply from 192.168.20.10

Explanation:
Traffic between VLAN 10 and VLAN 20 is permitted.

### IT initiating communication with HR (Allowed)

Command:
ping 192.168.10.10

Result:

Reply from 192.168.10.10

Explanation:
The ACL allows ICMP echo-reply traffic, permitting IT-initiated diagnostics.



## ACL Configuration

The following extended ACL enforces the security policy that HR cannot initiate communication with IT while still allowing return traffic for IT-initiated connections.

Router configuration:

access-list 100 deny icmp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 echo
access-list 100 permit icmp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 echo-reply
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any

interface GigabitEthernet0/0.10
ip access-group 100 in


## Skills Demonstrated

- VLAN segmentation
- 802.1Q trunk configuration
- Router-on-a-stick inter-VLAN routing
- Extended ACL security policies
- Network troubleshooting using MAC tables and ARP
- Packet Tracer network simulation

