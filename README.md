# 04 - RIP v2 Dynamic Routing Configuration

## Project Overview

This project demonstrates the implementation of **RIP Version 2 (RIPv2)** using Cisco Packet Tracer. The topology consists of two routers connected through a serial WAN link, providing communication between two separate LAN networks.

The main objective is to configure dynamic routing and allow routers to exchange network information automatically using RIP v2.

## Network Topology

![RIP v2 Network Topology](topology.png)

## Network Devices

- 2 × Cisco 2811 Routers
- 2 × Cisco 2960 Switches
- 2 × PCs
- 2 × Servers
- Serial WAN Connection

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router0 | Fa0/0 | 192.168.1.1 | 255.255.255.0 |
| Router0 | Se0/2/0 | 10.0.0.1 | 255.255.255.252 |
| Router1 | Fa0/0 | 192.168.2.1 | 255.255.255.0 |
| Router1 | Se0/2/0 | 10.0.0.2 | 255.255.255.252 |
| PC0 | Fa0 | 192.168.1.2 | 255.255.255.0 |
| Server0 | Fa0 | 192.168.1.3 | 255.255.255.0 |
| PC1 | Fa0 | 192.168.2.2 | 255.255.255.0 |
| Server1 | Fa0 | 192.168.2.3 | 255.255.255.0 |

## Routing Protocol

**Protocol:** RIP Version 2 (RIPv2)

Configuration features:
- RIP Version 2
- Dynamic Route Advertisement
- Classless Routing
- No Auto-Summary
- Automatic Route Learning

## Router Configuration

### Router0 (R0)

```cisco
enable
configure terminal

interface fastethernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface serial 0/2/0
ip address 10.0.0.1 255.255.255.252
clock rate 64000
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.1.0
network 10.0.0.0
end
write memory
```

### Router1 (R1)

```cisco
enable
configure terminal

interface fastethernet 0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

interface serial 0/2/0
ip address 10.0.0.2 255.255.255.252
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.2.0
network 10.0.0.0
end
write memory
```

*Note: Apply the clock rate only on the DCE end of the serial connection.*

## Verification Commands

The following commands were used to verify the configuration:

```cisco
show ip interface brief
show ip protocols
show ip route
show ip route rip
```

## Testing & Results

- Configured IP addressing on routers, PCs, and servers.
- Established a serial connection between both routers.
- Enabled RIP v2 on both routers.
- Verified dynamically learned routes in routing tables.
- Tested connectivity between the two LAN networks using Ping.

## Key Learning Outcomes

- Understanding Dynamic Routing Protocols.
- Practical implementation of RIP v2.
- IPv4 addressing and subnetting.
- Serial WAN connectivity.
- Routing table analysis.
- Network troubleshooting and connectivity testing.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

---

**Project Type:** CCNA Practical Networking Lab  
**Routing Protocol:** RIP Version 2  
**Status:** Completed
