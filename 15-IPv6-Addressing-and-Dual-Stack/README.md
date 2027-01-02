# Lab 15: IPv6 EUI-64 Addressing & Link-Local Static Routing

## 1. Objective
Configure **IPv6 Global Unicast Addresses (GUAs)** automatically using **Modified EUI-64** on LAN interfaces (`R1 G0/1` and `R2 G0/1`), enable IPv6 on the inter-router link (`G0/0`) using **Link-Local addresses only** (`ipv6 enable`), and establish end-to-end IPv6 reachability between `PC1` and `PC2` using **fully specified IPv6 static routes** with `FE80::` next-hop addresses.

---

## 2. Network Topology & Addressing

![Network Topology](./Topology.png)

| Device | Interface | IPv6 Address / Prefix | Role / Configuration |
| :--- | :--- | :--- | :--- |
| **R1** | `G0/1` | `2001:DB8::230:F2FF:FE36:4502/64` | LAN Gateway (Modified EUI-64 GUA) |
| **R1** | `G0/0` | `FE80::230:F2FF:FE36:4501` | Inter-Router Link (Link-Local Only via `ipv6 enable`) |
| **R2** | `G0/1` | `2001:DB8:0:1:201:63FF:FEB0:B802/64` | LAN Gateway (Modified EUI-64 GUA) |
| **R2** | `G0/0` | `FE80::201:63FF:FEB0:B801` | Inter-Router Link (Link-Local Only via `ipv6 enable`) |
| **PC1** | `FastEthernet0` | `2001:DB8::2/64` | End Host (Default Gateway: `2001:DB8::230:F2FF:FE36:4502`) |
| **PC2** | `FastEthernet0` | `2001:DB8:0:1::2/64` | End Host (Default Gateway: `2001:DB8:0:1:201:63FF:FEB0:B802`) |

---

## 3. Configuration

### R1 (IPv6 Routing, EUI-64 LAN, Link-Local Transit & Static Route)
```ios
en
conf t
ipv6 unicast-routing
int g0/1
ipv6 address 2001:db8::/64 eui-64
int g0/0
ipv6 enable
exit
ipv6 route 2001:db8:0:1::/64 g0/0 FE80::201:63FF:FEB0:B801
end
wr
```

### R2 (IPv6 Routing, EUI-64 LAN, Link-Local Transit & Static Route)
```ios
en
conf t
ipv6 unicast-routing
int g0/1
ipv6 address 2001:db8:0:1::/64 eui-64
int g0/0
ipv6 enable
exit
ipv6 route 2001:db8::/64 g0/0 FE80::230:F2FF:FE36:4501
end
wr
```

### PC1 & PC2 (Static IPv6 Host Addressing)
* **PC1:** Configured IPv6 address `2001:db8::2/64` with Default Gateway set to `R1 G0/1`'s EUI-64 address (`2001:DB8::230:F2FF:FE36:4502`).
* **PC2:** Configured IPv6 address `2001:db8:0:1::2/64` with Default Gateway set to `R2 G0/1`'s EUI-64 address (`2001:DB8:0:1:201:63FF:FEB0:B802`).

*(Note: Layer 2 switches require no IPv6 configuration to forward IPv6 Ethernet frames.)*

---

## 4. Verification

### R1 Verification (`sh ipv6 route`)
Confirms the directly connected `2001:DB8::/64` LAN subnet (`C`), `R1`'s Modified EUI-64 local host route `2001:DB8::230:F2FF:FE36:4502/128` (`L`), and the fully specified static route (`S`) to `2001:DB8:0:1::/64` via `R2`'s `G0/0` link-local next hop (`FE80::201:63FF:FEB0:B801`) exiting `GigabitEthernet0/0`.

![R1 Verification](./R1.png)

### R2 Verification (`sh ipv6 route`)
Confirms the directly connected `2001:DB8:0:1::/64` LAN subnet (`C`), `R2`'s Modified EUI-64 local host route `2001:DB8:0:1:201:63FF:FEB0:B802/128` (`L`), and the return fully specified static route (`S`) to `2001:DB8::/64` via `R1`'s `G0/0` link-local next hop (`FE80::230:F2FF:FE36:4501`) exiting `GigabitEthernet0/0`.

![R2 Verification](./R2.png)

### End-to-End Connectivity (`PC1`)
Confirms `PC1` (`2001:DB8::2`) successfully pings `PC2` (`2001:DB8:0:1::2`) across the link-local-only `R1`–`R2` transit link with `0%` packet loss.

![PC1 Verification](./PC1.png)

---

## 5. Key Takeaways & Lab Files
* **Enabling IPv6 Forwarding:** Unlike IPv4, IPv6 packet forwarding is disabled by default on Cisco routers; `ipv6 unicast-routing` must be enabled globally before the router will route traffic between subnets.
* **Modified EUI-64 Interface IDs:** Appending `eui-64` to a `/64` prefix automatically derives the 64-bit interface ID from the port's 48-bit MAC address by splitting it in half, inserting `FFFE` in the middle, and inverting the 7th (Universal/Local) bit.
* **Link-Local-Only Router Links:** Running `ipv6 enable` on an interface generates a unique `FE80::` link-local address without requiring a Global Unicast Address—a common real-world practice on point-to-point transit links to conserve address space and reduce attack surface.
* **Fully Specified Static Routes for Link-Local Next Hops:** Because every router interface can share the `FE80::/10` scope, Cisco IOS requires specifying the local exit interface (`g0/0`) *before* a link-local next-hop IPv6 address.
* **Troubleshooting Self-Pointing Next Hops:** Always verify the peer router's `FE80::` interface ID before configuring static routes—a route mistakenly pointing to the router's own `G0/0` link-local address still installs in `sh ipv6 route` but silently drops transit traffic.

**Packet Tracer File:** [IPv6-configuration.pkt](./IPv6-configuration.pkt)