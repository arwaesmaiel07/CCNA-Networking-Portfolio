# Two LANs Connected by a Router: Basic Device Configuration

## Overview
Two separate networks built in Cisco Packet Tracer and connected through a router. Each LAN has its own switch and end devices. The router and switches were given basic security settings (console and remote-access passwords) and IP addressing, including a management IP and default gateway on the switch.

## Objectives
- Connect two different networks through a router
- Configure IP addresses on router interfaces
- Configure a management IP and default gateway on a switch
- Secure console and remote (VTY) access with passwords
- Verify connectivity between the two networks

## Topology
<img width="1303" height="655" alt="image" src="https://github.com/user-attachments/assets/0a86b31e-46f2-4758-aa42-b4dac1dca90e" />


## Devices Used
| Device | Quantity |
|--------|----------|
| Router | 1 |
| Switch | 2 |
| PC | 3 |
| Server | 2 |

## IP Addressing

### Network A: 192.168.0.0/24
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| Router0 | Gig0/0/0 | 192.168.0.1 | 255.255.255.0 |
| Switch0 | VLAN 1 | 192.168.0.2 | 255.255.255.0 |
| PC0 | Fa0 | 192.168.0.3 | 255.255.255.0 |
| Server0 | Fa0 | 192.168.0.4 | 255.255.255.0 |

### Network B: 172.16.0.0/16
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| Router0 | Gig0/0/1 | 172.16.0.1 | 255.255.0.0 |
| Switch1 | VLAN 1 | 172.16.0.2 | 255.255.0.0 |
| PC1 | Fa0 | 172.16.0.3 | 255.255.0.0 |
| Server1 | Fa0 | 172.16.0.4 | 255.255.0.0 |
| PC2 | Fa0 | 172.16.0.5 | 255.255.0.0 |

Default gateways: `192.168.0.1` for Network A devices, `172.16.0.1` for Network B devices.

## Configuration Summary
**Router0**
- IP addresses on both Gigabit interfaces
- Console line password and login enabled
- VTY lines (0-4) password and login enabled
- Unused interface left shut down

**Switch0 / Switch1**
- Management IP on VLAN 1
- Default gateway set to the router
- Console and VTY line passwords with login enabled

The full configurations are in `router-config.txt` and `switch0-config.txt`.

## Verification
- Pinged between devices in the same LAN
- Pinged from Network A to Network B through the router
- Checked settings with `show running-config`

## Skills Demonstrated
- Connecting multiple networks with a router
- Router and switch interface configuration
- Switch management IP and default gateway
- Console and VTY access security
- Connectivity testing and troubleshooting

## Tools
- Cisco Packet Tracer

## Files
- `topology.png`: topology screenshot
- `router-config.txt`: Router0 running configuration
- `switch0-config.txt`: Switch0 running configuration
- `your-file-name.pkt`: Packet Tracer project file
