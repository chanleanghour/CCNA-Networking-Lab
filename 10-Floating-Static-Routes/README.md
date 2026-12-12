# Lab 10: Floating Static Routes

## Objective
Configure backup floating static routes on `R1` and `R2` with an Administrative Distance (`AD`) of `111` so they remain dormant while the primary direct OSPF path (`AD 110`) between Enterprise A's LANs (`10.0.1.0/24` and `10.0.2.0/24`) is active. Simulate a primary link failure on `R2 G0/2/0` to verify automatic failover through `ISPA` (`SPR1`–`SPR2`), validate the backup path with `ping` and `tracert` from `PC1`, and confirm OSPF re-establishes the primary route upon link recovery.

## Lab Topology
![Lab Topology](./Topology.png)

| Router | Destination Network | Primary Route (Active) | Backup Floating Static Route (Failover) | Administrative Distance (AD) |
| :--- | :--- | :--- | :--- | :--- |
| **`R1`** | `10.0.2.0/24` (`Server1` LAN) | OSPF via `10.0.0.2` (direct link to `R2`) | `ip route 10.0.2.0 255.255.255.0 203.0.113.1 111` (via `ISPA` `SPR1`) | Primary: `110` / Backup: `111` |
| **`R2`** | `10.0.1.0/24` (`PC1` LAN) | OSPF via `10.0.0.1` (direct link to `R1`) | `ip route 10.0.1.0 255.255.255.0 203.0.113.5 111` (via `ISPA` `SPR2`) | Primary: `110` / Backup: `111` |

## Key Configurations Applied
```text
! R1 Configuration (Floating Static Route via ISPA)
en
conf t
ip route 10.0.2.0 255.255.255.0 203.0.113.1 111
do wr

! R2 Configuration (Floating Static Route via ISPA)
en
conf t
ip route 10.0.1.0 255.255.255.0 203.0.113.5 111
do wr
```

## Verification
Confirmed with `show ip route` that the OSPF routes (`AD 110`) remained preferred over the floating static routes (`AD 111`) during normal operation. Simulated a direct fiber outage by shutting down `R2 G0/2/0`, verified that both `R1` (`via 203.0.113.1`) and `R2` (`via 203.0.113.5`) automatically installed their `[111/0]` floating static routes, and confirmed end-to-end failover connectivity from `PC1` to `Server1` (`10.0.2.1`) with `0%` packet loss and `tracert` routing through `ISPA` (`10.0.1.254` → `203.0.113.1` → `192.168.1.2` → `203.0.113.6` → `10.0.2.1`) before re-enabling `R2 G0/2/0` with `no shut` to restore the primary OSPF path.

![R1 Failover Routing Table Verification](./R1.png)

![R2 Failover Routing Table Verification](./R2.png)

![PC1 Failover Traceroute and Ping Verification](./PC1.png)

## Lab File
* [Download Packet Tracer File (`Floating-Static-Route.pkt`)](./Floating-Static-Route.pkt)