# Lab 12: OSPF Interface-Level Configuration & Cost Tuning

## 1. Objective
Configure single-area **OSPFv2 (Area 0)** across a four-router topology (`R1`–`R4`) by enabling OSPF directly at the interface level (`ip ospf 1 area 0`), hardening non-transit ports with `passive-interface default` on `R4`, tuning the OSPF reference bandwidth (`auto-cost reference-bandwidth 10000`) to differentiate FastEthernet (`100 Mbps`) and GigabitEthernet (`1 Gbps`) link costs, and verifying preferred path selection and default route propagation.

---

## 2. Network Topology & Addressing

![Network Topology](./Topology.png)

| Device | Interface | IP Address | Subnet Mask | Connected To / Role |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `G3/0` | `203.0.113.1` | `255.255.255.252` | `ISPR1 G0/0` (`203.0.113.2`) — Excluded from OSPF |
| **R1** | `G0/0` | `10.0.12.1` | `255.255.255.252` | `R2 G0/0` (Cost: `10`) |
| **R1** | `F1/0` | `10.0.13.1` | `255.255.255.252` | `R3 F1/0` (Cost: `100`) |
| **R1** | `Loopback0` | `1.1.1.1` | `255.255.255.255` | OSPF Router ID (`ASBR`) — Passive |
| **R2** | `G0/0` | `10.0.12.2` | `255.255.255.252` | `R1 G0/0` (Cost: `10`) |
| **R2** | `F1/0` | `10.0.24.1` | `255.255.255.252` | `R4 F1/0` (Cost: `100`) |
| **R2** | `Loopback0` | `2.2.2.2` | `255.255.255.255` | OSPF Router ID — Passive |
| **R3** | `F1/0` | `10.0.13.2` | `255.255.255.252` | `R1 F1/0` (Cost: `100`) |
| **R3** | `F2/0` | `10.0.34.1` | `255.255.255.252` | `R4 F2/0` (Cost: `100`) |
| **R3** | `Loopback0` | `3.3.3.3` | `255.255.255.255` | OSPF Router ID — Passive |
| **R4** | `F1/0` | `10.0.24.2` | `255.255.255.252` | `R2 F1/0` (Cost: `100`) |
| **R4** | `F2/0` | `10.0.34.2` | `255.255.255.252` | `R3 F2/0` (Cost: `100`) |
| **R4** | `G0/0` | `192.168.4.254` | `255.255.255.0` | `SW1` / `PC1` LAN Gateway — Passive (Cost: `10`) |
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

int range g0/0 , f1/0 , l0
ip ospf 1 area 0
exit

ip route 0.0.0.0 0.0.0.0 203.0.113.2

router ospf 1
passive-interface l0
auto-cost reference-bandwidth 10000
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

int range g0/0 , f1/0 , l0
ip ospf 1 area 0
exit

router ospf 1
passive-interface l0
auto-cost reference-bandwidth 10000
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

int range f1/0 , f2/0 , l0
ip ospf 1 area 0
exit

router ospf 1
passive-interface l0
auto-cost reference-bandwidth 10000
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

int range g0/0 , f1/0 , f2/0 , l0
ip ospf 1 area 0
exit

router ospf 1
passive-interface default
no passive-interface f1/0
no passive-interface f2/0
auto-cost reference-bandwidth 10000
do wr
```

---

## 4. Verification

### R1 Verification (`sh ip protocols` & `sh ip ospf neighbor`)
Confirms Router ID `1.1.1.1`, ASBR status (`default-information originate`), an empty `Routing for Networks` section (confirming interface-level OSPF activation), `Loopback0` configured as passive, `G3/0` excluded from OSPF, and `FULL` neighbor adjacencies with `R2` (`2.2.2.2`) and `R3` (`3.3.3.3`).

![R1 Verification](./R1.png)

### R2 Verification (`sh ip ospf int g0/0` & `sh ip ospf int f1/0`)
Directly verifies interface-level OSPF (`Area 0`) and `auto-cost reference-bandwidth 10000`: **`GigabitEthernet0/0`** calculates a **`Cost: 10`** (adjacent with `1.1.1.1`) while **`FastEthernet1/0`** calculates a **`Cost: 100`** (adjacent with `4.4.4.4`).

![R2 Verification](./R2.png)

### R3 Verification (`sh ip route`)
Confirms full convergence across all internal loopbacks (`1.1.1.1`–`4.4.4.4`), transit subnets, and `192.168.4.0/24` with tuned OSPF metrics (`[110/101]`, `[110/110]`, `[110/111]`, `[110/200]`), plus the propagated `O*E2 0.0.0.0/0` default route via `10.0.13.1`.

![R3 Verification](./R3.png)

### R4 Verification (`sh ip route` & `sh ip protocols`)
Confirms `R4` now selects the faster GigabitEthernet path via **`R2` (`10.0.24.1`)** for `1.1.1.1/32` (`[110/111]`) and `O*E2 0.0.0.0/0` instead of equal-cost load balancing across `R3`, and verifies `GigabitEthernet0/0` and `Loopback0` remain passive under `passive-interface default`.

![R4 Verification](./R4.png)

---

## 5. Key Takeaways & Lab Files
* **Interface-Level OSPF Activation (`ip ospf 1 area 0`):** Enabling OSPF directly on each target interface eliminates wildcard-mask calculation errors and guarantees external links like `R1 G3/0` are never accidentally included in OSPF.
* **Secure-by-Default Passive Interfaces (`passive-interface default`):** Applying `passive-interface default` on `R4` suppresses OSPF Hello packets on all ports by default, requiring explicit opt-in (`no passive-interface`) only on active router uplinks (`F1/0` and `F2/0`).
* **Reference Bandwidth Tuning (`10,000 Mbps`):** Raising the reference bandwidth from the legacy `100 Mbps` default separates `FastEthernet` (cost `100`) from `GigabitEthernet` (cost `10`) across all four routers—eliminating suboptimal equal-cost load balancing so `R4` prefers the faster path through `R2`.
* **OSPF External Type 2 (`O*E2`) Behavior:** By default, `E2` routes ignore internal OSPF path costs and keep a static external metric of `1` regardless of hops; Packet Tracer still prefers the lower internal-cost path via `R2`, whereas real Cisco IOS treats equal-metric `E2` paths according to full OSPF external tie-breaking rules.

**Packet Tracer File:** [OSPF-Part2.pkt](./OSPF-Part2.pkt)