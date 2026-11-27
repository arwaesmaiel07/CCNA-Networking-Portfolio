# Basic LAN: 7 PCs and 2 Servers on a Single Switch

## Overview
A simple local area network (LAN) built in Cisco Packet Tracer. Seven PCs and two servers are connected through one central switch, with static IP addresses configured on every device so they can communicate with each other.

## Objectives
- Build a basic star-topology LAN
- Assign static IP addresses to end devices and servers
- Verify connectivity between all devices

## Topology
<img width="662" height="573" alt="image" src="https://github.com/user-attachments/assets/494e5b4e-49b5-4280-bdbf-d9984ef7d2b7" />


## Devices Used
| Device | Quantity |
|--------|----------|
| PC | 7 |
| Server | 2 |
| Switch | 1 |

## IP Addressing
Network: `172.16.0.0/16` (Subnet mask: `255.255.0.0`)

| Device | IP Address | Subnet Mask |
|--------|------------|-------------|
| PC0 | 172.16.0.3 | 255.255.0.0 |
| PC1 | 172.16.0.9 | 255.255.0.0 |
| PC2 | 172.16.0.6 | 255.255.0.0 |
| PC3 | 172.16.0.8 | 255.255.0.0 |
| PC4 | 172.16.0.7 | 255.255.0.0 |
| PC5 | 172.16.0.5 | 255.255.0.0 |
| PC6 | 172.16.0.4 | 255.255.0.0 |
| Server1 | 172.16.0.11 | 255.255.0.0 |
| Server2 | 172.16.0.10 | 255.255.0.0 |

## Configuration
Basic configuration only: static IP addressing on each end device. No VLANs, routing, or additional services were configured.

## Verification
Connectivity was tested using `ping` between PCs and from PCs to both servers. All devices replied successfully.

## Skills Demonstrated
- Network topology design
- Static IP addressing
- Basic switching
- Connectivity testing with ping

## Tools
- Cisco Packet Tracer

## Files
- `basic-lan.pkt`: Packet Tracer project file
- `topology.png`: topology screenshot
