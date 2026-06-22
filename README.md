# 🛡️ Cybersecurity Attack Simulation — Packet Tracer

> A network security project demonstrating a real-world attack scenario and its mitigation using Access Control Lists (ACLs) in Cisco Packet Tracer.

---

## 📌 Project Overview

This project simulates a small enterprise network with three VLANs: a **Users VLAN**, a **Server VLAN**, and an **Attacker VLAN**. The goal is to demonstrate how an attacker on one VLAN can reach a server on another, and how proper ACL configuration can block that access — while keeping legitimate users unaffected.

---

## 🗺️ Network Topology

```
                    [ R1 - Router ]
                   /      |       \
          VLAN 10       VLAN 20    VLAN 30
         (Users)       (Servers)  (Attacker)
        192.168.10.0  192.168.20.0  192.168.30.0
            |               |            |
          PC-User        Server       PC-Attacker
       192.168.10.x    192.168.20.10  192.168.30.x
```

**Devices Used:**
| Device | Role |
|---|---|
| R1 | Inter-VLAN Router (Router-on-a-Stick) |
| SW1 | Layer 2 Switch with VLAN Trunking |
| Server | HTTP / DHCP Server — VLAN 20 |
| PC-User | Legitimate user — VLAN 10 |
| PC-Attacker | Simulated attacker — VLAN 30 |

---

## 🔧 Technologies & Protocols

- **VLANs** — Network segmentation (VLAN 10, 20, 30)
- **802.1Q Trunk** — Carries multiple VLANs over one link
- **Inter-VLAN Routing** — Router-on-a-Stick (subinterfaces)
- **DHCP** — Dynamic IP assignment per VLAN
- **ACL (Extended)** — Traffic filtering between VLANs
- **Cisco IOS CLI** — Full device configuration

---

## 🎭 Attack Scenario

### The Problem
Without any security policy in place, **PC-Attacker (VLAN 30)** can freely communicate with **Server (VLAN 20)** — this should never happen in a real enterprise environment.

### The Goal
1. ✅ **Prove the attack is possible** (Attacker → Server: success)
2. ✅ **Block the attack using ACL** (Attacker → Server: blocked)
3. ✅ **Verify legitimate users are unaffected** (User → Server: still works)

---

## 📋 Configuration Summary

### VLAN Setup (SW1)
```
vlan 10
 name USERS
vlan 20
 name SERVERS
vlan 30
 name ATTACKER
```

### Trunk Port (SW1 → R1)
```
interface GigabitEthernet0/1
 switchport mode trunk
```

### Router Subinterfaces (R1)
```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

### DHCP Pools (R1)
```
ip dhcp pool USERS_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp pool ATTACKER_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
```

### ACL — Block Attacker from Server (R1)
```
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any

interface g0/0.30
 ip access-group 100 in
```

---

## 🧪 Test Results

### Phase 1 — Before ACL (Attack Succeeds)
```
C:\> ping 192.168.20.10

Reply from 192.168.20.10: bytes=32 time<1ms TTL=127
Reply from 192.168.20.10: bytes=32 time<1ms TTL=127
✅ Attacker reached the server — vulnerability confirmed.
```

### Phase 2 — After ACL (Attack Blocked)
```
C:\> ping 192.168.20.10

Reply from 192.168.30.1: Destination host unreachable.
Reply from 192.168.30.1: Destination host unreachable.
✅ ACL blocked the attacker successfully.
```

### Phase 3 — Legitimate User Still Works
```
C:\> ping 192.168.20.10  (from PC-User, VLAN 10)

Reply from 192.168.20.10: bytes=32 time<1ms TTL=127
✅ Users are unaffected — ACL is selective.
```

---

## ✅ Verification Commands

```
show vlan brief
show interfaces trunk
show ip route
show access-lists
show running-config
```

---

## 📁 Project Structure

```
attack-simulation/
│
├── attack-simulation.pkt       ← Packet Tracer topology file
├── README.md                   ← This file
│
├── configs/
│   ├── R1.txt                  ← Router full config
│   └── SW1.txt                 ← Switch full config
│
└── screenshots/
    ├── topology.png             ← Network diagram
    ├── vlan_brief.png           ← show vlan brief output
    ├── trunk_interfaces.png     ← show interfaces trunk
    ├── ping_before_acl.png      ← Attacker reaches server
    ├── ping_after_acl.png       ← Attacker blocked
    ├── ping_user_success.png    ← Legitimate user unaffected
    └── show_access_lists.png    ← ACL match counters
```

---

## 💡 Key Learnings

- Network segmentation alone (VLANs) is **not enough** for security — routing between VLANs must be controlled.
- **Extended ACLs** provide granular control based on source/destination IP.
- Applying ACL **inbound on the attacker's subinterface** is the most efficient placement.
- Always test both attack and legitimate traffic to ensure ACL doesn't over-restrict.

---

## 🔮 Future Improvements

- [ ] Add SSH access control (replace Telnet)
- [ ] Implement Port Security on SW1
- [ ] Add DHCP Snooping to prevent rogue DHCP servers
- [ ] Add a DMZ zone for the server
- [ ] Add Syslog server for logging denied traffic
- [ ] Implement AAA for centralized authentication

---

## 👨‍💻 Author

**Mohamed Kamal**  
Networks & Cybersecurity Student — Cairo University, Faculty of Computers & AI  
🔗 [GitHub](https://github.com/MohamedKamal000) | 🔗 [TryHackMe](https://tryhackme.com/p/mbq10)

---

> *"Security is not a product, but a process."* — Bruce Schneier
