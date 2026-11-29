# Remote Device Management with Telnet

## Overview
A small network built in Cisco Packet Tracer where a switch is configured with a management IP address and VTY line passwords, so it can be managed remotely from a PC using Telnet instead of a physical console cable.

## Objectives
- Assign a management IP address and default gateway to a switch
- Configure console and VTY line passwords
- Connect remotely to the switch using Telnet
- Understand the security limits of Telnet

## Topology

<img width="1031" height="676" alt="image" src="https://github.com/user-attachments/assets/6a0a12e0-5f24-492c-a4f8-cb7e9f5c8d4b" />


## Devices Used
| Device | Quantity |
|--------|----------|
| Router | 1 |
| Switch | 1 |
| PC | 2 |
| Server | 1 |

## IP Addressing
Network: `20.0.0.0/8` (Subnet mask: `255.0.0.0`)

| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| Router0 | Gig0/0/0 | 20.0.0.1 | 255.0.0.0 |
| Switch0 | VLAN 1 | 20.0.0.2 | 255.0.0.0 |
| PC0 | Fa0 | 20.0.0.3 | 255.0.0.0 |
| Server0 | Fa0 | 20.0.0.4 | 255.0.0.0 |
| PC1 | Fa0 | 20.0.0.5 | 255.0.0.0 |

Default gateway: `20.0.0.1`

## Configuration Summary
**Switch0**
- Hostname set to `sw1`
- Management IP `20.0.0.2` on VLAN 1
- Default gateway `20.0.0.1`
- Console line: password and login enabled
- VTY lines 0-15: password and login enabled for remote access

Key commands:
```
interface vlan 1
 ip address 20.0.0.2 255.0.0.0
 no shutdown
ip default-gateway 20.0.0.1
line vty 0 15
 password cisco
 login
```

The full configuration is in `switch0-config.txt`.

## Verification
From a PC, open **Desktop > Command Prompt** and run:
```
telnet 20.0.0.2
```
After entering the VTY password, the switch CLI opens remotely.

## Security Note
Telnet sends everything, including passwords, in plain text, so anyone capturing traffic can read it. It is used here for learning only. Real networks use SSH, which encrypts the session (see the SSH project).
Passwords in this repo are lab-only examples.

## Skills Demonstrated
- Switch management IP and default gateway
- Console and VTY line configuration
- Remote device access with Telnet
- Basic network security awareness

## Tools
- Cisco Packet Tracer

## Files
- `topology.png`: topology screenshot
- `switch0-config.txt`: Switch0 running configuration
- `telnet-lab.pkt`: Packet Tracer project file
