# 🔐 Port Security — MAC-Based Access Control with Sticky Learning

> **Lock every switch port to its authorized device** — Prevent MAC flooding, rogue device access, and unauthorized network entry using Cisco Port Security across a 3-VLAN enterprise network.

---

![Cisco](https://img.shields.io/badge/Cisco-PacketTracer-1ba0d7?style=flat-square&logo=cisco&logoColor=white)
![Security](https://img.shields.io/badge/Security-Port%20Security-7c3aed?style=flat-square)
![Ports](https://img.shields.io/badge/Ports%20Secured-7-16a34a?style=flat-square)
![VLANs](https://img.shields.io/badge/VLANs-3%20%28HR%20%7C%20Sales%20%7C%20IT%29-f59e0b?style=flat-square)
![Violations](https://img.shields.io/badge/Violations-0%20Detected-dc2626?style=flat-square)
![Level](https://img.shields.io/badge/Level-CCNA%20200--301-ef4444?style=flat-square)

---

## 📋 Table of Contents

- [The Problem Solved](#-the-problem-solved)
- [Topology](#-topology)
- [IP Addressing Scheme](#-ip-addressing-scheme)
- [Network Infrastructure](#-network-infrastructure)
- [Port Security Concepts](#-port-security-concepts)
- [Full Configuration](#-full-configuration)
- [Verification Outputs](#-verification-outputs)
- [MAC Binding Table](#-mac-binding-table)
- [Key Learning Outcomes](#-key-learning-outcomes)
- [How to Run](#-how-to-run)

---

## ⚔️ The Problem Solved

Without Port Security, **anyone can plug any device into a switch port** and gain network access:

```
ATTACK 1 — MAC Flooding:
  Attacker sends 1000s of fake MACs → fills CAM table → switch floods all traffic
  → Attacker captures every packet on the network (passive sniffing)

ATTACK 2 — Rogue Device:
  Unauthorized laptop plugged into empty port → instant network access
  → Data theft, lateral movement, privilege escalation

WITH PORT SECURITY (Sticky + Shutdown):
  Unauthorized device connects → switch sees unknown MAC
  → Port immediately goes err-disabled ❌
  → Zero traffic passes → attacker locked out instantly ✅
```

---

## 🗺️ Topology

![Network topology](images/topology.png)

```
                    ┌──────────────────────────────┐
                    │    2911 Router0               │
                    │    Router-on-a-Stick          │
                    │  Gi0/0.10 → 192.168.1.1 (HR) │
                    │  Gi0/0.20 → 192.168.2.1 (Sale)│
                    │  Gi0/0.30 → 192.168.3.1 (IT) │
                    └──────────────┬───────────────┘
                                   │ Gi0/0 (Trunk)
                         ┌─────────┴──────────┐
                         │   2950-24 Switch0   │
                         │   PORT SECURITY     │
                         │   Fa0/1–7 secured   │
                         └──┬──┬──┬──┬──┬──┬──┘
                            │  │  │  │  │  │  │
                 ┌──────────┘  │  │  └──┘  │  └────────┐
         VLAN 10 (HR)    VLAN 10  VLAN 20 (Sale)   VLAN 30 (IT)
         192.168.1.0/24          192.168.2.0/24    192.168.3.0/24
         PC0  PC1  PC2           PC3  PC4  PC5          PC6

                    ┌─────────────────┐
                    │  DHCP-SERVER    │  10.1.1.2
                    │  Server-PT      │  D.G: 10.1.1.1
                    └─────────────────┘
```

---

## 📊 IP Addressing Scheme

| VLAN | Name | Network | Gateway (VIP) | DHCP Range |
|------|------|---------|--------------|-----------|
| 10 | HR | 192.168.1.0/24 | 192.168.1.1 | 192.168.1.x |
| 20 | Sale | 192.168.2.0/24 | 192.168.2.1 | 192.168.2.x |
| 30 | IT | 192.168.3.0/24 | 192.168.3.1 | 192.168.3.x |
| — | Server LAN | 10.1.1.0/24 | 10.1.1.1 | Static: 10.1.1.2 |

---

## 🏗️ Network Infrastructure

### Router0 — Router-on-a-Stick

```cisco
interface gigabitEthernet 0/0
 no ip address
 no shutdown

! VLAN 10 — HR
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2

! VLAN 20 — Sale
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.1.1.2

! VLAN 30 — IT
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.3.1 255.255.255.0
 ip helper-address 10.1.1.2
```

### Switch0 — VLAN Configuration

```cisco
! Create VLANs
vlan 10
 name HR
vlan 20
 name Sale
vlan 30
 name IT

! Access ports — VLAN 10 (HR) — PC0, PC1, PC2
interface range fastEthernet 0/1-3
 switchport mode access
 switchport access vlan 10

! Access ports — VLAN 20 (Sale) — PC3, PC4, PC5
interface range fastEthernet 0/4-6
 switchport mode access
 switchport access vlan 20

! Access port — VLAN 30 (IT) — PC6
interface fastEthernet 0/7
 switchport mode access
 switchport access vlan 30

! Trunk port to Router
interface fastEthernet 0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

---

## 🔐 Port Security Concepts

### How Sticky MAC Works

```
STEP 1 — Port Security enabled, no MAC learned yet:
  Port Status: Secure-up
  Sticky MACs: 0

STEP 2 — Authorized PC plugs in and sends traffic:
  Switch sees MAC 0010.113E.55C0 on Fa0/1
  → Automatically adds to running config as sticky
  Sticky MACs: 1 ← LOCKED to this device

STEP 3 — Unauthorized device plugs into same port:
  Switch sees new MAC 0000.XXXX.XXXX on Fa0/1
  → Doesn't match sticky MAC
  → VIOLATION! Port goes err-disabled immediately ❌
```

### 3 Violation Modes Compared

| Mode | Traffic | Log/SNMP | Port Status | Use Case |
|------|---------|----------|-------------|---------|
| `shutdown` | Dropped | Yes | err-disabled | ⭐ Production — strictest |
| `restrict` | Dropped | Yes | Stays up | Monitoring + alerting |
| `protect` | Dropped | No | Stays up | Soft protection, no alerts |

> This lab uses `shutdown` — the most secure and CCNA exam-preferred mode.

---

## 🔧 Full Configuration

### Port Security — All 7 Access Ports (Single Command Block)

```cisco
Switch>enable
Switch#configure terminal

! ═══════════════════════════════════════════════════
! PORT SECURITY — ALL 7 ACCESS PORTS IN ONE BLOCK
! interface range = real-world best practice ✅
! ═══════════════════════════════════════════════════
Switch(config)#interface range fastEthernet 0/1-7

! Step 1 — Set port as access (required before port-security)
Switch(config-if-range)#switchport mode access

! Step 2 — Enable port security
Switch(config-if-range)#switchport port-security

! Step 3 — Allow only 1 MAC per port
Switch(config-if-range)#switchport port-security maximum 1

! Step 4 — Auto-learn and lock the first MAC seen
Switch(config-if-range)#switchport port-security mac-address sticky

! Step 5 — Shutdown port if violation occurs
Switch(config-if-range)#switchport port-security violation shutdown

Switch(config-if-range)#exit
Switch(config)#end
Switch#write memory
```

> 💡 Using `interface range` configured all 7 ports simultaneously — more efficient than configuring each port individually, and mirrors real enterprise deployment practices.

### Recover a Shutdown Port After Violation

```cisco
! If a port goes err-disabled after a violation:
Switch(config)#interface fastEthernet 0/X
Switch(config-if)#shutdown
Switch(config-if)#no shutdown
Switch(config-if)#exit
```

---

## ✅ Verification Outputs

### show port-security — All Ports Summary

```
Switch#show port-security

Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
             (Count)        (Count)      (Count)
------------------------------------------------------------------------
     Fa0/1       1              1              0            Shutdown  ✅
     Fa0/2       1              1              0            Shutdown  ✅
     Fa0/3       1              1              0            Shutdown  ✅
     Fa0/4       1              1              0            Shutdown  ✅
     Fa0/5       1              1              0            Shutdown  ✅
     Fa0/6       1              1              0            Shutdown  ✅
     Fa0/7       1              1              0            Shutdown  ✅
------------------------------------------------------------------------
```

> CurrentAddr = 1 on ALL ports → every port learned its sticky MAC ✅
> SecurityViolation = 0 on ALL ports → zero unauthorized attempts ✅

### show port-security interface fa0/1 — Detailed View

```
Switch#show port-security interface fastEthernet 0/1

Port Security              : Enabled           ✅
Port Status                : Secure-up          ✅
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1                  ✅
Last Source Address:Vlan   : 0010.113E.55C0:10
Security Violation Count   : 0                  ✅
```

### Ping Test — PC6 (VLAN 30 IT) Cross-VLAN Reachability

```
PC6> ping 192.168.2.3     → Reply ✅ (VLAN 20 Sale)
PC6> ping 192.168.2.4     → Reply ✅ (VLAN 20 Sale)
PC6> ping 10.1.1.2        → Reply ✅ (DHCP Server — 0% loss)
```

---

## 📋 MAC Binding Table

### show port-security address

```
Switch#show port-security address

              Secure Mac Address Table
------------------------------------------------------------------------
Vlan    Mac Address        Type           Ports    Remaining Age (mins)
----    -----------        ----           -----    --------------------
  10    0010.113E.55C0     SecureSticky   Fa0/1    -   ← PC0 (HR)
  10    0090.2121.5CAD     SecureSticky   Fa0/2    -   ← PC1 (HR)
  10    00E0.8F28.D506     SecureSticky   Fa0/3    -   ← PC2 (HR)
  20    0090.212E.A207     SecureSticky   Fa0/4    -   ← PC3 (Sale)
  20    0090.2B16.E6AA     SecureSticky   Fa0/5    -   ← PC4 (Sale)
  20    00D0.5856.E732     SecureSticky   Fa0/6    -   ← PC5 (Sale)
  30    00E0.A3B8.541C     SecureSticky   Fa0/7    -   ← PC6 (IT)
------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port) : 0
Max Addresses limit in System (excluding one mac per port) : 1024
```

> All 7 MACs locked as `SecureSticky` — one per port, correct VLAN assignment ✅

---

## 🧪 Violation Test — How to Trigger & Observe

```
STEP 1 — Note PC0's port: Fa0/1 (VLAN 10, MAC 0010.113E.55C0)

STEP 2 — Disconnect PC0, connect any other PC to Fa0/1

STEP 3 — Send any traffic from the new device

STEP 4 — Observe on switch:
  Switch#show port-security interface fa0/1
  Port Status : Secure-shutdown  ← err-disabled! ❌
  Security Violation Count : 1

STEP 5 — Port link goes orange/red in Packet Tracer

STEP 6 — Recover the port:
  Switch(config)#interface fa0/1
  Switch(config-if)#shutdown
  Switch(config-if)#no shutdown
```

---

## 📚 Key Learning Outcomes

| Concept | What Was Learned |
|---------|-----------------|
| **Sticky MAC** | Switch auto-learns and locks the first MAC — no manual entry needed |
| **interface range** | Configure multiple ports simultaneously — enterprise best practice |
| **Violation modes** | Shutdown vs Restrict vs Protect — different security postures |
| **err-disabled** | What happens when violation triggers and how to recover |
| **Port Security + VLANs** | Security works per-port regardless of VLAN assignment |
| **DHCP Relay** | `ip helper-address` forwards DHCP across VLAN boundaries |
| **Router-on-a-Stick** | Single router interface handles multiple VLANs via 802.1Q subinterfaces |
| **Verification** | `show port-security`, `show port-security address`, `show port-security interface` |

---

## 🚀 How to Run

1. Open `Port-Security.pkt` in Cisco Packet Tracer 8.x+
2. Wait for all links to go green
3. Apply VLAN, access/trunk, and router configs (already in topology notes)
4. Apply port security config from CLI section above
5. On each PC: Desktop → IP Configuration → DHCP → wait for IP
6. From any PC: ping cross-VLAN to verify routing works
7. Run `show port-security` → all ports should show CurrentAddr = 1

**To test violation:**
- Swap any PC to a different port
- Observe port going err-disabled
- Run `show port-security` → SecurityViolation count increases

---

## 🏷️ Tags

`#CCNA` `#PortSecurity` `#NetworkSecurity` `#Cisco` `#PacketTracer` `#Layer2Security` `#SwitchHardening` `#StickyMAC` `#VLAN` `#CiscoLab` `#MACFlooding` `#RogueDevice` `#NetworkDefense` `#InfrastructureSecurity` `#CiscoNetworking`

---

*Part of CCNA 200-301 exam preparation — covering domain: Infrastructure Security (Switch Security, Layer 2 Hardening).*

---

## 📸 Screenshots

**Switch port security**

![Switch port security](images/01-switch-port-security.png)

**Switch port security port security address**

![Switch port security port security address](images/02-switch-port-security-port-security-address.png)

**Switch port security port security address**

![Switch port security port security address](images/03-switch-port-security-port-security-address.png)

**Ping**

![Ping](images/04-ping.png)
