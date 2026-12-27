# Cisco CCNA Networking Lab Portfolio

> **Status:** In Progress — actively adding labs as I progress through the CCNA 200-301 curriculum.

A hands-on collection of enterprise networking labs designed, configured, and verified in Cisco Packet Tracer. Built as part of my CCNA certification preparation (following Jeremy's IT Lab), this repository documents foundational Layer 2 and Layer 3 network engineering skills.

## What Each Lab Includes

- **Topology File (`.pkt`):** Ready-to-open Cisco Packet Tracer lab file.
- **Device Configurations:** Running configs and key Cisco IOS CLI commands.
- **Verification:** Topology diagrams and CLI outputs (`show ip route`, `show ip interface brief`, `ping`) confirming end-to-end connectivity.

## Core Networking Labs

| #   | Lab Project                                                                         | Key Skills Demonstrated                                                                                                                    |
| :-- | :---------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| 01  | [Cisco IOS CLI Basics](./01-Cisco-IOS-CLI-Basics)                                   | Device hardening, console/enable passwords, MOTD banners, NVRAM config management                                                          |
| 02  | [IPv4 Addressing](./02-IPv4-Addressing)                                             | Interface IP assignment, subnet mask configuration, Layer 3 connectivity testing                                                           |
| 03  | [Interface Configuration](./03-Interface-Configuration)                             | Port speed/duplex tuning, interface descriptions, unused port hardening                                                                    |
| 04  | [Static Routing](./04-Static-Routing)                                               | Manual static route configuration, default routes (`0.0.0.0/0`), end-to-end reachability                                                   |
| 05  | [Subnetting & VLSM](./05-Subnetting-VLSM)                                           | Variable Length Subnet Masking, IP address space optimization, multi-subnet routing                                                        |
| 06  | [VLANs, Trunking & Router-on-a-Stick](./06-VLANs-Trunking-and-ROAS/)                | VLAN creation, access ports, 802.1Q trunking, router subinterfaces, Inter-VLAN routing (ROAS)                                              |
| 07  | [Layer 3 Switching](./07-Layer-3-Switch-Inter-VLAN-Routing/)                        | Multilayer switches, `ip routing`, Switched Virtual Interfaces (SVIs), routed switchports                                                  |
| 08  | [STP & RSTP](./08-STP-and-RSTP)                                                     | PVST+ root bridge election, load balancing, PortFast, BPDU Guard, Rapid PVST+ (`rapid-pvst`)                                               |
| 09  | [EtherChannel](./09-EtherChannel)                                                   | LACP, PAgP, static Layer 2 & Layer 3 Port-Channels, trunking, load balancing                                                               |
| 10  | [Floating Static Routes](./10-Floating-Static-Routes)                               | Primary & backup static routing, Administrative Distance (AD) tuning, link-failover testing & verification                                 |
| 11  | [OSPF Configuration & Default Route](./11-OSPF-Network-and-Default-Route)           | Single-area OSPFv2 (`network` statements, wildcard masks), passive interfaces, default route propagation (`default-information originate`) |
| 12  | [OSPF Interface Config & Cost Tuning](./12-OSPF-Interface-Config-and-Cost)          | Interface-level OSPFv2, reference bandwidth and cost tuning, and neighbor verification                                                     |
| 13  | [OSPF Network Types & Troubleshooting](./13-OSPF-Network-Types-and-Troubleshooting) | Broadcast vs. Point-to-Point network types, DR/BDR election, and Hello/Dead timer mismatch troubleshooting                                 |
| 14  | [HSRP Configuration & Failover](./14-HSRP-Configuration-and-Failover)               | HSRPv2 virtual gateway, priority/preemption, version mismatch troubleshooting, and failover testing                                        |
| 15  | [IPv6 Addressing & Dual-Stack](./15-IPv6-Addressing-and-Dual-Stack)                 | Global Unicast Addresses (GUAs), automatic Link-Local addresses, dual-stack IPv4/IPv6 coexistence, and `ipv6 unicast-routing`              |

## Tools & Environment

- **Network Simulation:** Cisco Packet Tracer
- **Version Control:** Git & GitHub (Windows PowerShell / VS Code)

## Credits

Lab topologies and exercises are based on the [Jeremy's IT Lab Free CCNA 200-301 Course](https://www.youtube.com/c/JeremysITLab). All configurations, verification screenshots, and documentation are independently completed and maintained.
