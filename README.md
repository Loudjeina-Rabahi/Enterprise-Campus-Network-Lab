# 🏢 Enterprise Campus Network Redundancy & High Availability Lab

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge)
![CCNA](https://img.shields.io/badge/Certification-CCNA%202-1BA0D7?style=for-the-badge)
![High Availability](https://img.shields.io/badge/Focus-High%20Availability-2EA44F?style=for-the-badge)

## 📋 Project Overview
This lab implements a resilient, collapsed-core enterprise campus network engineered with **zero single points of failure** at the distribution and WAN layers. It demonstrates Layer 2 link aggregation, per-VLAN Spanning Tree traffic engineering, Layer 3 SVI Inter-VLAN routing, First-Hop Redundancy (HSRP), and floating static failover routes.

### 🎯 Core Technologies & Architecture
* **LACP EtherChannel (`Po1`):** Bundled redundant uplinks (`Fa0/1`–`Fa0/2`) between `DLS1` and `DLS2` using IEEE 802.3ad (LACP active mode) for increased inter-switch bandwidth and link-level fault tolerance.
* **Rapid PVST+ Traffic Engineering:** Tuned Spanning Tree root bridge priorities so `DLS1` serves as Primary Root for VLAN 10 (IT) and `DLS2` serves as Primary Root for VLAN 20 (Sales), utilizing all redundant access-to-distribution links.
* **HSRP Load Balancing & Failover:** Configured Hot Standby Router Protocol (HSRPv2) with preemption (`10.10.10.1` and `10.10.20.1` virtual gateways), aligning active Layer 3 gateways with their respective Layer 2 Spanning Tree Root Bridges.
* **Trunk Security & Edge Hardening:** Mitigated VLAN hopping by changing the Native VLAN to `VLAN 99`, pruning unused VLANs, disabling DTP (`switchport nonegotiate`), and deploying PortFast + BPDU Guard on all end-host access ports.
* **WAN Redundancy (Floating Static Routes):** Configured dual routed uplinks to `ISP-R1` with primary static routes (AD `1`) and backup floating static routes (AD `10`) for automatic WAN path failover.

---

## 🗺️ Network Topology & Addressing Plan

![Network Topology](./images/topology.png)

### IP Addressing & Gateway Table

| Device | Interface | VLAN / Role | IPv4 Address | Subnet Mask | Virtual Gateway / Next-Hop |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DLS1** | `SVI VLAN 10` | 10 (IT - Active HSRP) | `10.10.10.2` | `255.255.255.0` | `10.10.10.1` (Priority `150`, Preempt) |
| **DLS1** | `SVI VLAN 20` | 20 (Sales - Standby) | `10.10.20.2` | `255.255.255.0` | `10.10.20.1` (Priority `100`) |
| **DLS1** | `G0/1` | Primary WAN Uplink | `209.165.200.2` | `255.255.255.252` | `209.165.200.1` (`ISP-R1`) |
| **DLS2** | `SVI VLAN 10` | 10 (IT - Standby) | `10.10.10.3` | `255.255.255.0` | `10.10.10.1` (Priority `100`) |
| **DLS2** | `SVI VLAN 20` | 20 (Sales - Active HSRP)| `10.10.20.3` | `255.255.255.0` | `10.10.20.1` (Priority `150`, Preempt) |
| **DLS2** | `G0/1` | Backup WAN Uplink | `209.165.200.6` | `255.255.255.252` | `209.165.200.5` (`ISP-R1`) |
| **ISP-R1** | `G0/0` / `G0/1` | WAN Links | `.1` / `.5` (`/30`) | `255.255.255.252` | Floating Static Routes (AD `1` & `10`) |
| **ISP-R1** | `G0/2` | External LAN | `8.8.8.1` | `255.255.255.0` | N/A |
| **PC-IT-1 / 2** | `NIC` | 10 (IT) | `10.10.10.11` / `.12` | `255.255.255.0` | `10.10.10.1` |
| **PC-Sales-1 / 2**| `NIC` | 20 (Sales) | `10.10.20.11` / `.12` | `255.255.255.0` | `10.10.20.1` |
| **DNS-Web-Server**| `NIC` | External Server | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` |

---

## 🧪 Verification & High-Availability Failover Proof

### 1. LACP EtherChannel Bundling (`Po1`)
Verified via `show etherchannel summary` on `DLS1` that physical interfaces `Fa0/1` and `Fa0/2` are actively bundled (`P`) into Layer 2 trunk `Po1(SU)` via LACP.
![EtherChannel Summary](./images/test1_etherchannel.png)

### 2. Per-VLAN Spanning Tree Root Bridge Load Balancing
* **VLAN 10 (`DLS1` Primary Root):** Confirmed `DLS1` holds priority `24586` (`This bridge is the root`), placing all trunk links in forwarding (`FWD`) state for IT traffic.
  ![STP VLAN 10 Root](./images/test2_stp_vlan10.png)
* **VLAN 20 (`DLS2` Primary Root):** Confirmed `DLS1` uses `Po1` as its Root Port (`Cost 12`) toward `DLS2` (`Priority 24596`) for Sales traffic.
  ![STP VLAN 20 Root](./images/test2_stp_vlan20.png)

### 3. HSRP Baseline Load Balancing
Verified via `show standby brief` that `DLS1` actively routes VLAN 10 (`10.10.10.1`) while serving as hot standby for VLAN 20 (`10.10.20.1`), splitting gateway traffic evenly across both distribution switches.
![HSRP Baseline](./images/test3_hsrp_baseline.png)

### 4. Live HSRP Gateway Failover Test
Simulated a gateway failure by administratively shutting down `interface vlan 10` on `DLS1`. `DLS2` immediately detected missed hello timers and transitioned Group 10 from `Standby` to `Active` (`%HSRP-6-STATECHANGE: Vlan10 Grp 10 state Standby -> Active`), preserving external connectivity to `8.8.8.8`.
![HSRP Failover](./images/test4_hsrp_failover.png)

---

## 📂 Repository Structure
* `Enterprise_Campus_Redundancy.pkt` — Completed Cisco Packet Tracer topology.
* `/configs/` — Running configurations (`DLS1.txt`, `DLS2.txt`, `ALS1.txt`, `ALS2.txt`, `ISP-R1.txt`).
* `/images/` — Topology diagram and CLI verification screenshots.
