# Lab 13: OSPF Network Types & Troubleshooting

## 1. Objective
Complete and troubleshoot a multi-router **OSPFv2 (Area 0)** topology (`R1`–`R5`) by configuring a Serial HDLC WAN link between `R1` and `R2` (`DCE`/`DTE` clock rate and interface-level OSPF), diagnosing and resolving an OSPF network-type mismatch (`POINT_TO_POINT` vs. `BROADCAST`) between `R3` and `R4`, fixing Hello/Dead timer mismatches blocking `R5` neighbor adjacencies, configuring a missing static default route on `R5` (`ASBR`) for external reachability, and verifying the OSPF Link-State Database (`LSDB`).

---

## 2. Network Topology & Addressing

![Network Topology](./Topology.png)

| Device | Interface | IP Address | Subnet Mask | Connected To / Role |
| :--- | :--- | :--- | :--- | :--- |
| **PC1** | `NIC` | `10.0.1.1` | `255.255.255.0` | Default Gateway: `10.0.1.254` |
| **R1** | `G0/0` | `10.0.1.254` | `255.255.255.0` | `SW1` / `PC1` LAN Gateway (`BROADCAST`, Cost: `1`) |
| **R1** | `S0/0/0` | `192.168.12.1` | `255.255.255.252` | `R2 S0/0/0` (`DCE`, Clock Rate `128000`, `POINT_TO_POINT`, Cost: `64`) |
| **R2** | `S0/0/0` | `192.168.12.2` | `255.255.255.252` | `R1 S0/0/0` (`DTE`, `POINT_TO_POINT`, Cost: `64`) |
| **R2** | `G0/0` | `192.168.245.1` | `255.255.255.248` | `SW3` Multi-Access Segment (`R4`, `R5`) — `BROADCAST` |
| **PC2** | `NIC` | `10.0.2.1` | `255.255.255.0` | Default Gateway: `10.0.2.254` |
| **R3** | `G0/0` | `10.0.2.254` | `255.255.255.0` | `SW2` / `PC2` LAN Gateway |
| **R3** | `G0/1` | `192.168.34.1` | `255.255.255.252` | `R4 G0/1` (Restored to `BROADCAST`, BDR, Cost: `1`) |
| **R4** | `G0/1` | `192.168.34.2` | `255.255.255.252` | `R3 G0/1` (`BROADCAST`, DR, Cost: `1`) |
| **R4** | `G0/0` | `192.168.245.2` | `255.255.255.248` | `SW3` Multi-Access Segment (`R2`, `R5`) — `BROADCAST` |
| **R5** | `G0/0` | `192.168.245.3` | `255.255.255.248` | `SW3` Multi-Access Segment (`BROADCAST`, DR, Timers reset to `10s`/`40s`) |
| **R5** | `G0/0/0` | `203.0.113.1` | `255.255.255.252` | `ISPR1` (`203.0.113.2`) — External ISP Link (`ASBR`) |
| **ISPR1** | `WAN` | `203.0.113.2` | `255.255.255.252` | External ISP / Hosts `8.8.8.8` |

---

## 3. Configuration

### R1 (Serial DCE Link & OSPF Activation)
```ios
en
conf t
int s0/0/0
ip add 192.168.12.1 255.255.255.252
clock rate 128000
no shut
ip ospf 1 area 0

int g0/0
ip ospf 1 area 0
do wr
```

### R2 (Serial DTE Link & OSPF on `S0/0/0`)
```ios
en
conf t
int s0/0/0
ip add 192.168.12.2 255.255.255.252
no shut
ip ospf 1 area 0
do wr
```

### R3 (Troubleshooting Fix — Remove Network-Type Mismatch)
```ios
en
conf t
int g0/1
no ip ospf network point-to-point
do wr
```

### R5 (Troubleshooting Fixes — Reset Timers & Add Default Route)
```ios
en
conf t
int g0/0
no ip ospf hello-interval
no ip ospf dead-interval
exit

ip route 0.0.0.0 0.0.0.0 203.0.113.2
do wr
```

*(Note: `R4` was pre-configured properly and required no configuration changes—only verification commands.)*

---

## 4. Verification

### R1 Verification (`sh ip ospf int s0/0/0` & `sh ip ospf int g0/0`)
Confirms `Serial0/0/0` (`192.168.12.1/30`) defaults to **`POINT-TO-POINT`** (Cost `64`, adjacent with `192.168.245.1`, no DR/BDR election), while `GigabitEthernet0/0` (`10.0.1.254/24`) defaults to **`BROADCAST`** (Cost `1`, elected DR).

![R1 Verification](./R1.png)

### R3 Verification (`sh ip ospf int g0/1` & `sh ip ospf neighbor`)
Confirms `GigabitEthernet0/1` (`192.168.34.1/30`) is restored to **`BROADCAST`** (`State BDR`) to match `R4`, forming a **`FULL/DR`** adjacency with `192.168.245.2` so `10.0.2.0/24` installs across the rest of Area 0.

![R3 Verification](./R3.png)

### R4 Verification (`sh ip route` & `sh ip ospf database`)
Confirms full routing convergence—including `10.0.2.0/24` via `R3`, `10.0.1.0/24` (`[110/66]`) and `192.168.12.0/30` (`[110/65]`) via `R2`, and `O*E2 0.0.0.0/0` via `R5` (`192.168.245.3`)—and verifies all three CCNA LSA types in the LSDB: **Type 1** Router Link States (all 5 routers), **Type 2** Network Link States (`192.168.34.2` and `192.168.245.3`), and **Type 5** AS External (`0.0.0.0` from `203.0.113.1`).

![R4 Verification](./R4.png)

### R5 Verification (`sh ip ospf int g0/0` & `sh ip ospf neighbor`)
Confirms `R5 G0/0` Hello/Dead timers are restored to the default **`10` / `40` seconds**, enabling `FULL` OSPF neighbor adjacencies with both `R2` (`192.168.245.1`) and `R4` (`192.168.245.2`) across the `192.168.245.0/29` broadcast segment.

![R5 Verification](./R5.png)

### End-to-End Connectivity (`PC1` Ping Tests)
Verifies full internal LAN-to-LAN reachability (`ping 10.0.2.1` to `PC2`) and external internet reachability (`ping 8.8.8.8` via `R5`'s advertised `O*E2` default route), both completing with `0%` packet loss.

![PC1 Connectivity](./PC1.png)

---

## 5. Key Takeaways & Lab Files
* **Default OSPF Network Types:** Serial interfaces using HDLC automatically use the **`POINT-TO-POINT`** network type (no DR/BDR election), whereas Ethernet interfaces default to **`BROADCAST`** (electing a DR and BDR per multi-access segment).
* **Network-Type Mismatches Break Route Installation:** Two routers with mismatched network types (`POINT-TO-POINT` vs. `BROADCAST`) can still reach the `FULL` neighbor state because both share default `10s`/`40s` timers, yet fail to install routes due to mismatched Type 1/Type 2 LSA structures.
* **Matching Hello/Dead Timers:** OSPF neighbors will not form adjacencies if Hello and Dead intervals differ (`5s`/`20s` on `R5` vs. `10s`/`40s` on `R2` and `R4`). Resetting them to defaults restores adjacencies immediately.
* **Default Route Origination Requirement:** Configuring `default-information originate` alone does not inject a Type 5 LSA unless the ASBR (`R5`) also has an active `0.0.0.0/0` default route in its local routing table.

**Packet Tracer File:** [OSPF-part3.pkt](./OSPF-part3.pkt)