# Lab 14: HSRP Configuration & Failover

## 1. Objective

Configure **Hot Standby Router Protocol version 2 (HSRPv2)** across two gateway routers (`R1` and `R2`) to provide First Hop Redundancy for the `10.0.1.0/24` LAN using a shared Virtual IP (`10.0.1.254`). Enforce deterministic Active/Standby roles via priority tuning and preemption, diagnose and resolve an HSRP version mismatch (`%IP-4-DUPADDR`), verify HSRPv2 virtual MAC resolution on end hosts, and validate live gateway failover and preemption by power-cycling the Active router.

---

## 2. Network Topology & Addressing

![Network Topology](./Topology.png)

| Device                 | Interface  | IP Address    | Subnet Mask       | Connected To / Role                                                         |
| :--------------------- | :--------- | :------------ | :---------------- | :-------------------------------------------------------------------------- |
| **HSRP Group 1 (VIP)** | `Virtual`  | `10.0.1.254`  | `255.255.255.0`   | Shared Default Gateway (HSRPv2 Virtual MAC: `0000.0C9F.F001`)               |
| **R1**                 | `G0/0`     | `10.0.1.253`  | `255.255.255.0`   | HSRPv2 **Active** Router (`Group 1`, `Priority 200`, `Preemption enabled`)  |
| **R2**                 | `G0/0`     | `10.0.1.252`  | `255.255.255.0`   | HSRPv2 **Standby** Router (`Group 1`, `Priority 50`, `Preemption disabled`) |
| **R3**                 | `Loopback` | `8.8.8.8`     | `255.255.255.255` | Upstream / External Test Destination                                        |
| **PC1**                | `NIC`      | `10.0.1.0/24` | `255.255.255.0`   | Default Gateway updated to `10.0.1.254` (Failover & Preemption Host)        |
| **PC2**                | `NIC`      | `10.0.1.0/24` | `255.255.255.0`   | Default Gateway updated to `10.0.1.254` (ARP & Active Path Verification)    |

---

## 3. Configuration

### R1 (HSRPv2 Active Router with Preemption)

```ios
en
conf t
int g0/0
standby version 2
standby 1 ip 10.0.1.254
standby 1 priority 200
standby 1 preempt
end
wr
```

### R2 (HSRPv2 Standby Router)

```ios
en
conf t
int g0/0
standby version 2
standby 1 priority 50
standby 1 ip 10.0.1.254
end
wr
```

### PC1 & PC2 (End-Host Gateway Update)

Updated the static **Default Gateway** on both **`PC1`** and **`PC2`** from `10.0.1.253` (`R1`'s physical IP) to **`10.0.1.254`** (the HSRP Virtual IP).

_(Note: Upstream routing on `R3` and Layer 2 switching were pre-configured and required no changes.)_

---

## 4. Verification

### R1 Verification (`sh standby`)

Confirms `GigabitEthernet0/0` is operating in **HSRPv2** (`Group 1`), elected **`State is Active`** (`Active router is local`) with **`Priority 200`**, **`Preemption enabled`**, Virtual IP `10.0.1.254`, Virtual MAC `0000.0C9F.F001`, and Standby peer `10.0.1.252` (`R2`).

![R1 Verification](./R1.png)

### R2 Verification (`sh standby`)

Confirms `GigabitEthernet0/0` matches **HSRPv2** (`Group 1`) with **`State is Standby`**, **`Priority 50`**, Virtual MAC `0000.0C9F.F001`, and Active router `10.0.1.253` (`R1`), verifying both gateways are aligned with no version mismatch.

![R2 Verification](./R2.png)

### PC2 Verification (`ping 8.8.8.8`, `arp -a` & `tracert 8.8.8.8`)

Confirms external reachability (`4/4` replies, `0%` loss), verifies that `10.0.1.254` resolves in the ARP table to the HSRPv2 virtual MAC **`0000.0c9f.f001`**, and proves normal outbound traffic exits through `R1` (**`10.0.1.253`**) as Hop 1.

![PC2 Verification](./PC2.png)

### Failover & Preemption Testing (`PC1`)

Demonstrates live First Hop Redundancy without modifying any host IP settings:

1. **Failover (`R1` Powered OFF):** `ping 8.8.8.8` remains up (`0%` loss) and the first `tracert 8.8.8.8` shifts Hop 1 to **`10.0.1.252`** (`R2`).
2. **Preemption (`R1` Powered Back ON):** The second `tracert 8.8.8.8` automatically shifts Hop 1 back to **`10.0.1.253`** (`R1`) once `R1` boots and reclaims the Active role via `Priority 200` and `preempt`.

![PC1 Failover and Preemption](./PC1.png)

---

## 5. Key Takeaways & Lab Files

- **HSRPv2 Virtual MAC Format:** HSRP Version 2 uses virtual MAC addresses in the format `0000.0C9F.Fxxx` (where `xxx` is the hex group number, producing `0000.0C9F.F001` for Group 1), whereas HSRPv1 uses `0000.0C07.ACxx`.
- **HSRP Version Mismatch Troubleshooting:** Running HSRPv1 on one router and HSRPv2 on another prevents Hello negotiation, causing both routers to claim the Active role and trigger `%IP-4-DUPADDR` duplicate IP alerts (`sourced by 0000.0C07.AC01`). Removing the mismatched standby group and explicitly configuring `standby version 2` resolves the conflict cleanly.
- **Priority Requires Preemption to Reclaim Active:** Setting a higher priority (`200` vs. `50`) alone will not pull the Active role back after an outage; `standby 1 preempt` is required so `R1` automatically takes over from `R2` upon recovery.
- **Physical vs. Virtual IP in Traceroute:** Even though end hosts send frames to the Virtual IP (`10.0.1.254`), the Active router replies to `tracert` probes using its physical interface IP (`10.0.1.253` or `10.0.1.252`), making `tracert` a direct way to verify which physical gateway is currently forwarding traffic.
- **Save NVRAM Before Power Cycling:** Running `wr` (`copy run start`) before toggling `R1`'s power switch ensures the HSRP configuration persists in NVRAM across reboots.

**Packet Tracer File:** [HSRP-Configuration.pkt](./HSRP-Configuration.pkt)
