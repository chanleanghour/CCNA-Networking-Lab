# Lab 09: EtherChannel (LACP, PAgP & Layer 3)

## Objective
Aggregate redundant switch-to-switch links into logical EtherChannel bundles across access and distribution layers to eliminate STP-blocked uplinks and increase available bandwidth. Configure Layer 2 EtherChannel trunks using `LACP` (`ASW1`–`DSW1`) and `PAgP` (`ASW2`–`DSW2`), build a Layer 3 static EtherChannel (`DSW1`–`DSW2`) with inter-subnet static routing, update the EtherChannel load-balancing method to `src-dst-ip` across all switches, and verify end-to-end connectivity from `PC1` to `Server1`.

## Lab Topology
![Lab Topology](./Topology.png)

| Link / Bundle | Port-Channel | Layer & Type | Protocol / Mode | Member Interfaces | Addressing / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ASW1` ↔ `DSW1`** | `Po1` | Layer 2 Trunk (`802.1Q`) | LACP (`active` / `active`) | `ASW1: G0/1–2`, `DSW1: G1/0/3–4` | Access uplink (`172.16.1.0/24`) |
| **`ASW2` ↔ `DSW2`** | `Po1` | Layer 2 Trunk (`802.1Q`) | PAgP (`desirable` / `desirable`) | `ASW2: G0/1–2`, `DSW2: G1/0/3–4` | Server uplink (`172.16.2.0/24`) |
| **`DSW1` ↔ `DSW2`** | `Po2` | Layer 3 Routed (`no switchport`) | Static (`on` / `on`) | `DSW1: G1/0/1–2`, `DSW2: G1/0/1–2` | `10.0.0.0/30` (`DSW1: .1`, `DSW2: .2`) |

## Key Configurations Applied
```text
! ASW1 Configuration (LACP L2 EtherChannel)
en
conf t
int range g0/1-2
channel-group 1 mode active
int po1
sw mo tr
ex
port-channel load-balance src-dst-ip
do wr

! DSW1 Configuration (LACP L2, Static L3 EtherChannel & Routing)
en
conf t
int range g1/0/3-4
channel-group 1 mode active
int po1
sw tr enc dot1q
sw mo tr
int range g1/0/1-2
no sw
channel-group 2 mode on
int po2
ip add 10.0.0.1 255.255.255.252
ex
ip routing
ip route 172.16.2.0 255.255.255.0 10.0.0.2
port-channel load-balance src-dst-ip
do wr

! ASW2 Configuration (PAgP L2 EtherChannel)
en
conf t
int range g0/1-2
channel-group 1 mode desirable
int po1
sw mo tr
ex
port-channel load-balance src-dst-ip
do wr

! DSW2 Configuration (PAgP L2, Static L3 EtherChannel & Routing)
en
conf t
int range g1/0/3-4
channel-group 1 mode desirable
int po1
sw tr enc dot1q
sw mo tr
int range g1/0/1-2
no sw
channel-group 2 mode on
int po2
ip add 10.0.0.2 255.255.255.252
ex
ip routing
ip route 172.16.1.0 255.255.255.0 10.0.0.1
port-channel load-balance src-dst-ip
do wr
```

## Verification
Verified Layer 2 (`SU` / `P`) and Layer 3 (`RU` / `P`) bundle states with `show etherchannel summary`, confirmed `Po1` replaced individual physical ports as a single forwarding STP Root Port on `ASW1`and `ASW2` with `show spanning-tree`, verified `src-dst-ip` load balancing with `show etherchannel load-balance`, confirmed static routing between `172.16.1.0/24` and `172.16.2.0/24` on `DSW1` and `DSW2` with `show ip route`, and validated end-to-end reachability from `PC1` to `Server1` (`172.16.2.1`).

![ASW1 EtherChannel, STP, and Load-Balance Verification](./ASW1.png)

![ASW2 EtherChannel, STP, and Load-Balance Verification](./ASW2.png)

![DSW1 EtherChannel, Routing, and Load-Balance Verification](./DSW1.png)

![DSW2 EtherChannel, Routing, and Load-Balance Verification](./DSW2.png)

![PC1 Ping Verification](./PC1.png)

## Lab File
* [Download Packet Tracer File (`Etherchannel-lab.pkt`)](./Etherchannel-lab.pkt)