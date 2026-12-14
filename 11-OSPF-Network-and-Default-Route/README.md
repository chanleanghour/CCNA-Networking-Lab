# Lab 11: Single-Area OSPFv2 Configuration & Default Route Propagation

## 1. Objective
Configure single-area **OSPFv2 (Area 0)** across a four-router enterprise topology (`R1`–`R4`) using precise host-specific `network` statements (`0.0.0.0` wildcard masks), loopback interfaces for stable Router IDs, `passive-interface` security on non-transit links, and dynamic default route propagation from the edge router (`R1`) using `default-information originate`.

---

## 2. Network Topology & Addressing

![Network Topology](./Topology.png)

| Device | Interface | IP Address | Subnet Mask | Connected To / Role |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `G3/0` | `203.0.113.1` | `255.255.255.252` | `ISPR1 G0/0` (`203.0.113.2`) — Excluded from OSPF |
| **R1** | `G0/0` | `10.0.12.1` | `255.255.255.252` | `R2 G0/0` |
| **R1** | `F1/0` | `10.0.13.1` | `255.255.255.252` | `R3 F1/0` |
| **R1** | `Loopback0` | `1.1.1.1` | `255.255.255.255` | OSPF Router ID (`ASBR`) — Passive |
| **R2** | `G0/0` | `10.0.12.2` | `255.255.255.252` | `R1 G0/0` |
| **R2** | `F1/0` | `10.0.24.1` | `255.255.255.252` | `R4 F1/0` |
| **R2** | `Loopback0` | `2.2.2.2` | `255.255.255.255` | OSPF Router ID — Passive |
| **R3** | `F1/0` | `10.0.13.2` | `255.255.255.252` | `R1 F1/0` |
| **R3** | `F2/0` | `10.0.34.1` | `255.255.255.252` | `R4 F2/0` |
| **R3** | `Loopback0` | `3.3.3.3` | `255.255.255.255` | OSPF Router ID — Passive |
| **R4** | `F1/0` | `10.0.24.2` | `255.255.255.252` | `R2 F1/0` |
| **R4** | `F2/0` | `10.0.34.2` | `255.255.255.252` | `R3 F2/0` |
| **R4** | `G0/0` | `192.168.4.254` | `255.255.255.0` | `SW1` / `PC1` LAN Gateway — Passive |
| **R4** | `Loopback0` | `4.4.4.4` | `255.255.255.255` | OSPF Router ID — Passive |
| **PC1** | `NIC` | `192.168.4.1` | `255.255.255.0` | Default Gateway: `192.168.4.254` |

---

## 3. Configuration

### R1 (ASBR — Edge Router)
```ios
en
conf t
hostname R1

int g3/0
ip add 203.0.113.1 255.255.255.252
no shut
int g0/0
ip add 10.0.12.1 255.255.255.252
no shut
int f1/0
ip add 10.0.13.1 255.255.255.252
no shut
int l0
ip add 1.1.1.1 255.255.255.255
exit

ip route 0.0.0.0 0.0.0.0 203.0.113.2

router ospf 1
net 10.0.12.1 0.0.0.0 area 0
net 10.0.13.1 0.0.0.0 area 0
net 1.1.1.1 0.0.0.0 area 0
passive-interface l0
default-information originate
do wr
```

### R2
```ios
en
conf t
hostname R2

int g0/0
ip add 10.0.12.2 255.255.255.252
no shut
int f1/0
ip add 10.0.24.1 255.255.255.252
no shut
int l0
ip add 2.2.2.2 255.255.255.255
exit

router ospf 1
net 10.0.12.2 0.0.0.0 area 0
net 10.0.24.1 0.0.0.0 area 0
net 2.2.2.2 0.0.0.0 area 0
passive-interface l0
do wr
```

### R3
```ios
en
conf t
hostname R3

int f1/0
ip add 10.0.13.2 255.255.255.252
no shut
int f2/0
ip add 10.0.34.1 255.255.255.252
no shut
int l0
ip add 3.3.3.3 255.255.255.255
exit

router ospf 1
net 10.0.13.2 0.0.0.0 area 0
net 10.0.34.1 0.0.0.0 area 0
net 3.3.3.3 0.0.0.0 area 0
passive-interface l0
do wr
```

### R4 (LAN Gateway)
```ios
en
conf t
hostname R4

int f1/0
ip add 10.0.24.2 255.255.255.252
no shut
int f2/0
ip add 10.0.34.2 255.255.255.252
no shut
int g0/0
ip add 192.168.4.254 255.255.255.0
no shut
int l0
ip add 4.4.4.4 255.255.255.255
exit

router ospf 1
net 10.0.24.2 0.0.0.0 area 0
net 10.0.34.2 0.0.0.0 area 0
net 192.168.4.254 0.0.0.0 area 0
net 4.4.4.4 0.0.0.0 area 0
passive-interface g0/0
passive-interface l0
do wr
```

---

## 4. Verification

### R1 Verification (`sh ip protocols` & `sh ip ospf neighbor`)
Confirms Router ID `1.1.1.1`, ASBR status from `default-information originate`, `Loopback0` configured as passive, `G3/0` excluded from OSPF, and `FULL` neighbor adjacencies with `R2` (`2.2.2.2`) and `R3` (`3.3.3.3`).

![R1 Verification](./R1.png)

### R2 Verification (`sh ip route` & `sh ip ospf neighbor`)
Confirms all internal OSPF routes (including `1.1.1.1/32` and `192.168.4.0/24`) and the propagated external default route (`O*E2 0.0.0.0/0`) pointing to `R1` (`10.0.12.1`).

![R2 Verification](./R2.png)

### R3 Verification (`sh ip route` & `sh ip ospf neighbor`)
Confirms all internal OSPF routes and the propagated default route (`O*E2 0.0.0.0/0`) pointing to `R1` (`10.0.13.1`).

![R3 Verification](./R3.png)

### R4 Verification (`sh ip route` & `sh ip protocols`)
Confirms equal-cost load balancing (ECMP) of `O*E2 0.0.0.0/0` and remote routes across both `R2` (`10.0.24.1`) and `R3` (`10.0.34.1`), and verifies `GigabitEthernet0/0` and `Loopback0` are passive interfaces.

![R4 Verification](./R4.png)

---

## 5. Key Takeaways & Lab Files
* **Host-Specific Wildcard Masks (`0.0.0.0`):** Matching each exact interface IP prevents accidentally enabling OSPF on unintended interfaces—especially external ISP links like `R1 G3/0`.
* **Passive Interfaces:** Suppressing OSPF Hello packets on user-facing LANs (`R4 G0/0`) and virtual loopbacks (`Loopback0`) reduces wasted bandwidth and prevents unauthorized OSPF neighbor adjacencies while still advertising those subnets.
* **Default Route Injection:** Configuring `default-information originate` on `R1` promotes it to an Autonomous System Boundary Router (ASBR) and dynamically advertises its static default route (`0.0.0.0/0`) as an `O*E2` route to `R2`, `R3`, and `R4`.
* **Equal-Cost Load Balancing (ECMP):** By default, OSPF uses a `100 Mbps` reference bandwidth, assigning both FastEthernet (`100 Mbps`) and GigabitEthernet (`1 Gbps`) a cost of `1`—causing `R4` to load-balance across both paths until reference bandwidth is tuned in Lab 12.

**Packet Tracer File:** [OSPF-Part1.pkt](./OSPF-Part1.pkt)