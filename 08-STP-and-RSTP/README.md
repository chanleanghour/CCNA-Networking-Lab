# Lab 08: Spanning Tree Protocol (PVST+) Configuration

## Objective
Analyze and optimize Layer 2 loop prevention using Cisco Per-VLAN Spanning Tree Plus (`PVST+`) across four switches (`SW1`–`SW4`). Configure deterministic primary and secondary Root Bridges per VLAN for load balancing, tune interface path cost to influence Root Port election, and secure host-facing access ports with `PortFast` and `BPDU Guard`.

## Lab Topology
![Lab Topology](./Topology.png)

| Switch | VLAN 1 Role | VLAN 2 Role | Key STP Configurations |
| :--- | :--- | :--- | :--- |
| **`SW1`** | Primary Root Bridge | Secondary Root Bridge | `span vlan 1 root primary`, `span vlan 2 root secondary` |
| **`SW2`** | Secondary Root Bridge | Primary Root Bridge | `span vlan 2 root primary`, `span vlan 1 root secondary` |
| **`SW3`** | Non-Root | Non-Root | `PortFast` & `BPDU Guard` enabled on `F0/3` (tested `err-disabled` & recovered) |
| **`SW4`** | Non-Root | Non-Root | `F0/2` VLAN 1 cost set to `100` (flips Root Port to `F0/1`), `PortFast` & `BPDU Guard` on `F0/3` |

## Key Configurations Applied
```text
! SW1 Configuration
en
conf t
span mo rapid-pvst
span vlan 1 root primary
span vlan 2 root secondary
do wr

! SW2 Configuration
en
conf t
span mo rapid-pvst
span vlan 2 root primary
span vlan 1 root secondary
do wr

! SW3 Configuration
en
conf t
span mo rapid-pvst
int f0/3
span portfast
span bpduguard enable
do wr

! SW4 Configuration
en
conf t
span mo rapid-pvst
int f0/2
span vlan 1 cost 100
int f0/3
span portfast
span bpduguard enable
do wr
```

## Verification
Verified per-VLAN Root Bridge election and load balancing on `SW1` and `SW2` with `show spanning-tree`, confirmed `BPDU Guard` placed `SW3 F0/3` into `err-disabled` upon receiving a BPDU from a rogue switch using `show interfaces status` (before recovering the port with `shut` / `no shut` and reconnecting the host), and verified `SW4` path-cost manipulation (`F0/2` cost `100` in `Altn BLK` state with `F0/1` elected as `Root FWD`) using `show spanning-tree vlan 1`.

![SW1 STP Verification](./SW1.png)

![SW2 STP Verification](./SW2.png)

![SW3 BPDU Guard Verification](./SW3.png)

![SW4 Path Cost Verification](./SW4.png)

### Rapid PVST+ (RSTP) Verification
![SW1 RSTP Verification](./SW1(rstp).png)

![SW2 RSTP Verification](./SW2(rstp).png)

![SW3 RSTP Verification](./SW3(rstp).png)

![SW4 RSTP Verification](./SW4(rstp).png)

## Lab File
* [Download Packet Tracer File (`STP-lab.pkt`)](./STP-lab.pkt)

