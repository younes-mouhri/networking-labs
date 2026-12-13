# Cisco Integrated Dual-Stack Network — VLANs, Routing, DHCP & EtherChannel

## Overview

This project documents a Cisco Packet Tracer network built and configured during a practical mock examination for **CNET 217 — Switching & Routing Essentials** at Centennial College.

The objective was to deploy a small enterprise-style network integrating VLAN segmentation, IPv4/IPv6 addressing, inter-VLAN routing, DHCPv4, and redundant switch connectivity using LACP EtherChannel.

Unlike my previous networking labs, this exercise combined several technologies into a single network, requiring configuration, verification, and troubleshooting across multiple devices.

**Status:** Completed — IPv4/IPv6 connectivity and EtherChannel redundancy verified.

**Environment:** Cisco Packet Tracer  
**Equipment:** 1 Cisco ISR 4321 router, 2 Catalyst 2960 switches, 2 PCs  
**Course:** CNET 217 — Switching & Routing Essentials

---

## Technologies

- Cisco IOS and Cisco Packet Tracer
- IPv4 and IPv6 dual-stack networking
- VLSM and IP addressing
- VLAN segmentation and management SVIs
- IEEE 802.1Q trunking
- Router-on-a-Stick inter-VLAN routing
- LACP EtherChannel
- DHCPv4 server configuration
- Unused switchport isolation and shutdown
- Network redundancy and connectivity verification

---

## Network Topology

The network consists of one router, two interconnected switches, and two PCs belonging to separate VLANs.

![Integrated Dual-Stack Network Topology](topology/network-topology.png)

**Network design:**

- R1 provides IPv4/IPv6 inter-VLAN routing.
- SW1 and SW2 provide Layer 2 connectivity.
- Two physical links form LACP Port-Channel 1.
- VLAN 99 provides switch management connectivity.
- VLAN 1000 is used as the native VLAN on trunk links.
- VLAN 999 isolates unused switchports.

The topology was implemented in Cisco Packet Tracer.

---

## IP Addressing

### IPv4 Addressing

VLSM was used to allocate different subnet sizes based on the requirements of each VLAN.

| VLAN | Network | Subnet Mask | Purpose |
|---|---|---|---|
| 10 | 192.168.50.0/26 | 255.255.255.192 | IT |
| 20 | 192.168.50.64/27 | 255.255.255.224 | Sales |
| 99 | 192.168.50.96/28 | 255.255.255.240 | Management |

### Device Addressing

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| R1 | G0/0/1.10 | 192.168.50.1/26 | — |
| R1 | G0/0/1.20 | 192.168.50.65/27 | — |
| R1 | G0/0/1.99 | 192.168.50.97/28 | — |
| SW1 | VLAN 99 | 192.168.50.98/28 | 192.168.50.97 |
| SW2 | VLAN 99 | 192.168.50.99/28 | 192.168.50.97 |
| PC-A | Ethernet | 192.168.50.6/26 (DHCP) | 192.168.50.1 |
| PC-B | Ethernet | 192.168.50.70/27 (DHCP) | 192.168.50.65 |

### IPv6 Addressing

| Device | Interface | IPv6 Address |
|---|---|---|
| R1 | G0/0/1.10 | 2001:db8:acad:10::1/64 |
| R1 | G0/0/1.20 | 2001:db8:acad:20::1/64 |
| R1 | G0/0/1.99 | 2001:db8:acad:99::1/64 |
| PC-A | Ethernet | 2001:db8:acad:10::10/64 |
| PC-B | Ethernet | 2001:db8:acad:20::10/64 |

The router subinterfaces use the link-local address `fe80::1`.

Both PCs use their corresponding router link-local address as the IPv6 default gateway.

---

## VLAN Configuration

Five VLANs were created on both switches.

| VLAN | Name | Purpose |
|---|---|---|
| 10 | IT | PC-A network |
| 20 | Sales | PC-B network |
| 99 | Management | Switch management |
| 999 | Parking_Lot | Unused switchports |
| 1000 | Native | Native VLAN for trunk links |

PC-A was connected to SW1 Fa0/6 in VLAN 10.

PC-B was connected to SW2 Fa0/18 in VLAN 20.

Unused interfaces were assigned to VLAN 999 and administratively disabled.

### VLAN Verification

VLAN membership was verified using:

```cisco
show vlan brief
```

**SW1 — VLAN Configuration**

![SW1 VLAN Configuration](screenshots/01-vlan-configuration/sw1-vlans.png)

**SW2 — VLAN Configuration**

![SW2 VLAN Configuration](screenshots/01-vlan-configuration/sw2-vlans.png)

### Management VLAN Configuration

Both switches were configured with management SVIs in VLAN 99.

SW1 uses `192.168.50.98/28`, while SW2 uses `192.168.50.99/28`.

Both switches use R1's VLAN 99 subinterface (`192.168.50.97`) as their IPv4 default gateway.

**SW1 — Management SVI**

![SW1 Management SVI](screenshots/01-vlan-configuration/sw1-svi-vlan99.png)

**SW2 — Management SVI**

![SW2 Management SVI](screenshots/01-vlan-configuration/sw2-svi-vlan99.png)

### Interface Status Verification

Interface status was verified using:

```cisco
show ip interface brief
```

The recorded outputs confirmed that:

- Access ports were operational.
- Port-Channel 1 was operational.
- Management SVIs were up/up.
- Unused switchports were administratively disabled.

![Switch Interface Status](screenshots/02-interface-status.png)

---

## 802.1Q Trunk Configuration

Static 802.1Q trunks were configured to carry multiple VLANs between the switches and the router.

**Trunk configuration:**

| Link | Native VLAN | Allowed VLANs |
|---|---|---|
| SW1 — R1 | 1000 | 10, 20, 99, 1000 |
| SW1 — SW2 (Po1) | 1000 | 10, 20, 99, 1000 |

VLAN 999 was excluded from trunk traffic.

Trunk operation was verified using:

```cisco
show interfaces trunk
```

The output confirmed operational trunks, IEEE 802.1Q encapsulation, native VLAN 1000, and the configured allowed VLANs.

![802.1Q Trunk Verification](screenshots/03-trunk-verification.png)

---

## LACP EtherChannel

Two physical FastEthernet links were bundled into a single logical interface using **Link Aggregation Control Protocol (LACP)**.

Both switches were configured with Port-Channel 1.

**EtherChannel configuration:**

| Parameter | Configuration |
|---|---|
| Protocol | LACP |
| Channel group | 1 |
| Member interfaces | Fa0/1–2 |
| Logical interface | Port-Channel 1 |
| Mode | Layer 2 |
| Native VLAN | 1000 |
| Allowed VLANs | 10, 20, 99, 1000 |

### EtherChannel Verification

EtherChannel was verified using:

```cisco
show etherchannel summary
```

The recorded outputs showed:

- `Po1(SU)` — Layer 2 Port-Channel in use.
- `LACP` — Negotiation protocol.
- `Fa0/1(P)` and `Fa0/2(P)` — Both physical interfaces bundled.

![LACP EtherChannel Verification](screenshots/04-etherchannel.png)

### EtherChannel Redundancy Test

To verify link redundancy, one EtherChannel member interface was administratively disabled.

**Step 1 — Simulating a Link Failure**

One physical interface was disabled to simulate a link failure.

![EtherChannel Member Disabled](screenshots/08-etherchannel-failover/interface-disabled.png)

**Step 2 — Connectivity Verification**

The Port-Channel remained operational through the remaining active member.

IPv4 and IPv6 communication between PC-A and PC-B was tested again.

![EtherChannel Connectivity Test](screenshots/08-etherchannel-failover/connectivity-test.png)

**Step 3 — Restoring the Link**

After verification, the disabled interface was restored.

Both physical members returned to the bundled state.

![EtherChannel Link Restored](screenshots/08-etherchannel-failover/link-restored.png)

This demonstrated that the logical connection could remain available following the loss of one physical member link.

---

## Router-on-a-Stick Configuration

R1 was configured to route traffic between VLANs using a single physical interface divided into logical subinterfaces.

Each subinterface was associated with an 802.1Q VLAN and provided the corresponding Layer 3 gateway.

| Subinterface | VLAN | IPv4 Gateway |
|---|---|---|
| G0/0/1.10 | 10 | 192.168.50.1 |
| G0/0/1.20 | 20 | 192.168.50.65 |
| G0/0/1.99 | 99 | 192.168.50.97 |
| G0/0/1.1000 | 1000 | No IP — Native VLAN |

IPv6 unicast routing was also enabled to support communication between the IPv6 networks.

### Router Configuration Verification

The router configuration was inspected to verify:

- Correct 802.1Q encapsulation.
- VLAN-specific IPv4 gateways.
- IPv6 global unicast addresses.
- IPv6 link-local gateway addresses.
- Native VLAN 1000 configuration.

![R1 Router Subinterfaces](screenshots/05-router-subinterfaces.png)

The command `show ip interface brief` was also used to verify that the configured interfaces were operational.

---

## DHCPv4 Configuration

R1 was configured as a DHCPv4 server for both client VLANs.

Separate address pools were created to provide automatic IPv4 configuration.

| Parameter | IT | SALES |
|---|---|---|
| Network | 192.168.50.0/26 | 192.168.50.64/27 |
| Default Gateway | 192.168.50.1 | 192.168.50.65 |
| Excluded Addresses | 192.168.50.1–5 | 192.168.50.65–69 |
| Domain Name | enterprise.local | enterprise.local |

### DHCP Verification

Both PCs successfully obtained IPv4 addresses from their respective pools.

| Client | Assigned IPv4 | Gateway | Result |
|---|---|---|---|
| PC-A | 192.168.50.6 | 192.168.50.1 | Successful |
| PC-B | 192.168.50.70 | 192.168.50.65 | Successful |

DHCP information was verified using:

```cisco
show ip dhcp pool
show ip dhcp binding
```

The recorded DHCP bindings confirmed automatic address allocation for both clients.

![DHCPv4 Bindings](screenshots/06-dhcp-binding.png)

The Packet Tracer environment did not support every DHCP lease configuration command required by the original practice specification.

---

## Network Verification

Connectivity was tested across the configured IPv4 and IPv6 networks.

### IPv4 Connectivity

| Source | Destination | Result |
|---|---|---|
| PC-A | VLAN 10 gateway | Successful |
| PC-B | VLAN 20 gateway | Successful |
| PC-A | PC-B | Successful |
| PC-B | PC-A | Successful |
| PC-A | SW1 management SVI | Successful |
| PC-B | SW2 management SVI | Successful |
| SW1 | SW2 management SVI | Successful |

### IPv6 Connectivity

| Source | Destination | Result |
|---|---|---|
| PC-A | VLAN 10 IPv6 gateway | Successful |
| PC-B | VLAN 20 IPv6 gateway | Successful |
| PC-A | PC-B IPv6 address | Successful |
| PC-B | PC-A IPv6 address | Successful |

The recorded tests confirmed successful inter-VLAN communication using both protocol versions.

### IPv6 Connectivity Verification

The following screenshot demonstrates successful IPv6 communication between devices in separate VLANs.

![IPv6 Inter-VLAN Connectivity](screenshots/07-inter-VLAN-IPv6-connectivity.png)

### EtherChannel Failover

Connectivity was also tested after disabling one physical EtherChannel member.

The remaining link maintained the logical connection, allowing communication between both client VLANs.

Following the test, the original EtherChannel configuration was restored.

---

## Troubleshooting & Analysis

The practical exercise reinforced several network configuration and verification concepts.

**VLAN and trunk consistency**

Access-port VLAN assignments, trunk allowed VLANs, and router subinterface encapsulation must remain consistent for inter-VLAN communication to function.

**DHCP address allocation**

Separate DHCP pools require the correct network addresses, subnet masks, exclusions, and default gateways.

**EtherChannel compatibility**

Physical interfaces participating in an EtherChannel must use compatible configurations to form a functional logical link.

**Switchport administration**

Unused interfaces should be assigned to an unused VLAN and administratively disabled rather than simply left disconnected.

**IPv6 routing**

IPv6 communication between VLANs requires correct addressing, router interface configuration, and IPv6 unicast routing.

**Redundancy testing**

A successful initial configuration does not automatically demonstrate fault tolerance. Disabling a physical EtherChannel member provided a practical way to test the network's behavior during a link failure.

---

## Verification Summary

| Task | Result |
|---|---|
| Network topology and device configuration | Completed |
| VLSM addressing | Completed |
| VLAN segmentation | Verified |
| Management SVIs | Verified |
| Unused switchport configuration | Verified |
| 802.1Q trunking | Verified |
| LACP EtherChannel | Verified |
| IPv4 inter-VLAN routing | Verified |
| IPv6 inter-VLAN routing | Verified |
| DHCPv4 address allocation | Verified |
| IPv4 end-to-end connectivity | Successful |
| IPv6 end-to-end connectivity | Successful |
| EtherChannel member failure test | Successful |
| EtherChannel restoration | Successful |

---

## Project Files

- [Packet Tracer Project](packet-tracer/srwe_mock-exam.pkt)
- [R1 Configuration](configs/R1.txt)
- [SW1 Configuration](configs/SW1.txt)
- [SW2 Configuration](configs/SW2.txt)

The Cisco IOS configurations are provided for documentation purposes, with credentials redacted.

## Key Takeaways

This project brought together several networking concepts previously explored through individual Cisco labs.

It provided additional practice in deploying a network with multiple VLANs, configuring IPv4 and IPv6 routing, assigning addresses dynamically, and maintaining connectivity through redundant switch links.

The most valuable part was verifying how the different components worked together and testing network behavior when one physical EtherChannel link became unavailable.

---

**Environment:** Cisco Packet Tracer  
**Course:** CNET 217 — Switching & Routing Essentials  
**Project:** Independent Practical Mock Examination

[← Back to Networking Labs](../README.md)