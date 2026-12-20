# SE-Department-Cisco-Network-Design

> **Enterprise Campus Networking, VLAN Segmentation, Application Services & Smart Campus IoT**

<div align="center">

[![Cisco](https://img.shields.io/badge/Platform-Cisco_Packet_Tracer-1BA0D7.svg)](#)
[![IOS](https://img.shields.io/badge/CLI-Cisco_IOS-049FD9.svg)](#)
[![Networking](https://img.shields.io/badge/Focus-VLAN_%7C_DHCP_%7C_Routing-blue.svg)](#)
[![IoT](https://img.shields.io/badge/Smart_Campus-WSN_%26_IoT-teal.svg)](#)
[![Status](https://img.shields.io/badge/Scope-Academic_Design-green.svg)](#)

*A structured Software Engineering department network architecture combining Layer 2/3 switching, Router-on-a-Stick inter-VLAN routing, core servers, Wireless Sensor Networks (WSN), and real-world PKR hardware costing.*

</div>

---

## Project Overview

This project designs and simulates a scalable, secure network for a Software Engineering (SE) department supporting labs, classrooms, faculty offices, and a centralized server room. It replaces ad-hoc departmental wiring with VLAN isolation, automated DHCP addressing, client-server services (`www.wec.edu.pk`), and Smart Campus telemetry.

### Key Highlights

- **Logical Lab Scaling** - Simulates 120 lab PCs (40 per lab) using 5 logical nodes per lab (1:8 ratio) to keep Packet Tracer responsive.
- **Segmented Campus VLANs** - Isolates Faculty (`VLAN 10`), Students (`VLAN 20`), Labs (`VLAN 30`), and Server Management (`VLAN 99`).
- **Centralized Services** - Models HTTP/DNS, SMTP/POP3 mail, and DHCP from the server room.
- **Smart Campus IoT** - Integrates thermostats, AC controllers, RFID locks, smoke sensors, and motion sensors through a gateway.
- **Costed Rollout Plan** - Includes full Bill of Materials (BOM) estimates totaling **1,374,500 PKR**.

---

## Technical Architecture

### System Design Overview

```text
                        ┌──────────────────────┐
                        │   ISP / Main Router  │
                        │  (Router-on-a-Stick) │
                        └──────────┬───────────┘
                                   │ Fiber Uplink
                        ┌──────────▼───────────┐
                        │  Core Switch (L3)    │
                        │   Server Room Hub    │
                        └────┬─────┬─────┬─────┘
                             │     │     │
         ┌───────────────────┘     │     └───────────────────┐
         ▼                         ▼                         ▼
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│ Faculty / Mgmt  │       │ Labs & APs      │       │ Smart Campus    │
│ VLAN 10 / 99    │       │ VLAN 20 / 30    │       │ IoT Gateway     │
└─────────────────┘       └─────────────────┘       └─────────────────┘
```

### VLAN & IP Addressing Matrix

| VLAN ID | Name | Department / Usage | Network | Subnet Mask | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `FACULTY` | Faculty offices (wired & wireless) | `192.168.10.0` | `255.255.255.0` | `192.168.10.1` |
| **20** | `STUDENTS` | Classroom access points | `192.168.20.0` | `255.255.255.0` | `192.168.20.1` |
| **30** | `LABS` | Wired & wireless computer labs | `192.168.30.0` | `255.255.255.0` | `192.168.30.1` |
| **99** | `SERVER_MGMT` | Server room & network management | `192.168.99.0` | `255.255.255.0` | `192.168.99.1` |

---

## Technology Stack

- **Simulation** - Cisco Packet Tracer (extended star topology, logical lab scaling)
- **Switching & Routing** - Cisco 3560/3750 Layer 3 core, Cisco 2960 PoE access switches, Cisco 2911 / ISR router
- **Wireless & IoT** - 802.11ac/ax access points, ZigBee/Wi-Fi home gateway, thermostats, AC controllers, RFID & smoke sensors
- **Protocols & Services** - 802.1Q trunking, DHCP, HTTP/1.1 persistent connections, DNS, SMTP/POP3, WPA2-PSK, Sticky MAC

---

## Repository Structure

```text
SE-Department-Cisco-Network-Design/
├── README.md
├── packet-tracer/
├── configs/
└── docs/
```

---

## Configuration Snapshot

### VLANs & Trunking

```text
enable
configure terminal
vlan 10
 name FACULTY
vlan 20
 name STUDENTS
vlan 99
 name SERVER_MGMT
exit

interface range fa0/1-10
 switchport mode access
 switchport access vlan 20

interface range fa0/11-15
 switchport mode access
 switchport access vlan 10

interface fa0/24
 switchport mode access
 switchport access vlan 99

interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
```

### DHCP Pools

```text
ip dhcp excluded-address 192.168.10.1 192.168.20.1 192.168.99.1

ip dhcp pool FACULTY_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool STUDENT_POOL
 network 192.168.20.0 255.255.254.0
 default-router 192.168.20.1

ip dhcp pool SERVER_POOL
 network 192.168.99.0 255.255.255.0
 default-router 192.168.99.1
```

---

## Validation & Cost Summary

- **Connectivity & Routing** - Verified intra-VLAN and inter-VLAN reachability, DHCP leases, DNS resolution for `www.wec.edu.pk`, cross-VLAN email delivery, and IoT gateway links.
- **Estimated Rollout (PKR)** - Network hardware (`742,000`) + IoT (`240,500`) + Cabling (`317,000`) + Labor (`75,000`) = **1,374,500 PKR**.

---

## Limitations

- **Load Fidelity** - Logical 1:8 lab scaling does not measure full 120-client concurrency.
- **Single Points of Failure** - No redundant core switch, dual router, or DHCP failover configured.
- **Security Depth** - Basic VLAN isolation, Sticky MAC, and WPA2-PSK; no NAC/802.1X or stateful firewalling.
- **Theoretical RTT** - Packet Tracer does not model real WAN congestion or dynamic queuing.

---

## Future Enhancements

- Add redundant core/distribution links, HSRP/VRRP, and DHCP failover.
- Deploy 802.1X authentication, ACLs, and a caching web proxy.
- Expand WSN monitoring with battery/interference alerting and centralized SIEM logging.

---

## License & Disclaimer

Academic network design documentation provided for educational reference without warranty.
