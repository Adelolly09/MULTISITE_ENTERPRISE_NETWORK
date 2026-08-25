# MULTISITE_ENTERPRISE_NETWORK
# Multi-Site Enterprise Network with VLAN, OSPF, HSRP and STP

## What Problem Does This Solve?

A growing company has a headquarters and a branch office. 
Without proper network design:
- All devices share one flat network, meaning a broadcast 
  storm from one device affects everyone
- If the core switch fails, the entire network goes down
- Branch office cannot securely reach HQ resources
- Network engineers have no way to remotely manage switches
  without touching user traffic

This project simulates a production-grade solution to all 
Four problems.

---

## Topology

![Topology](MULTISITE_TOPOLOGY.jpg)

---

## Technologies Used and Why

| Technology | Why I Used It |
|---|---|
| VLANs | Segment departments so Finance traffic never mixes with HR or Operations: This prevent unneccesary broadcast traffic that can reduce network performance |
| OSPF | Dynamic routing so HQ and Branch automatically learn each other's networks without manual static routes |
| HSRP | If one core switch fails, the other takes over as gateway automatically. Zero downtime for end users |
| Rapid PVST+ | Faster STP convergence. If a link fails, the network recovers in seconds, not 30-50 seconds |
| EtherChannel | Bundles two physical links between core switches into one logical link for redundancy and bandwidth |
| PortFast + BPDU Guard | Access ports go straight to forwarding state. If a rogue switch is plugged in, the port shuts down automatically |
| Management VLAN 99 | Dedicated VLAN for SSH access to all switches. Isolated from user traffic |

---

## IP Address Plan

### HQ Site
| VLAN | Department | Network | Gateway (VIP) |
|---|---|---|---|
| 10 | HR | 192.168.10.0/26 | 192.168.10.1 |
| 20 | Finance | 192.168.10.64/26 | 192.168.10.65 |
| 30 | Operations | 192.168.10.128/26 | 192.168.10.129 |
| 40 | Server | 172.16.0.0/24 | 172.16.0.1 |
| 99 | Management | 192.168.10.192/26 | N/A |

### Branch Site
| VLAN | Department | Network | Gateway |
|---|---|---|---|
| 10 | HR | 192.168.20.0/26 | 192.168.20.1 |
| 20 | Finance | 192.168.20.64/26 | 192.168.20.65 |
| 30 | Operations | 192.168.20.128/26 | 192.168.20.129 |

---

## What I Built Step by Step

1. Designed an IP addressing plan before touching any device
2. Configured VLANs manually on all switches
3. Set up trunk ports between core and access switches
4. Configured EtherChannel (LACP) between CORESW1 and CORESW2
5. Created SVIs on core switches for inter-VLAN routing
6. Configured HSRP load balancing: CORESW1 active for VLAN 10 and 20, CORESW2 active for VLAN 30 and 40
7. Aligned STP root bridge with HSRP active switch per VLAN
8. Enabled Rapid PVST+ across all switches
9. Configured OSPF across HQ, ISP, and Branch for dynamic routing
10. Verified end-to-end connectivity across VLANs and sites

---

## What I Broke and Fixed

### Problem 1: Every switch showed "This bridge is the root"
**Symptom:** All switches elected themselves as the root bridge  
**Root Cause:** Trunk ports were not yet configured, so switches 
could not exchange BPDUs  
**Fix:** Configured trunk ports first, then set STP priorities 
on core switches  

### Problem 2: EtherChannel ports suspended due to trunk mismatch
**Symptom:** Channel inconsistency, suspended ports, syslog 
error messages on both core switches  
**Root Cause:** Trunk configuration parameters were not identical on both ends of the port-channel. Allowed VLANs and native VLAN 
differed between CORESW1 and CORESW2  
**Diagnosed with:** show etherchannel summary, show interfaces trunk  
**Fix:** Matched trunk parameters identically on both switches 
including allowed VLANs and native VLAN  

---

## Verification Commands Used
show vlan brief
show spanning-tree summary
show ip ospf neighbor
show ip route
show interfaces trunk
show etherchannel summary
ping (destination)

---

## Key Lessons

- Always plan IP addressing before configuring
- STP and HSRP must be aligned per VLAN to avoid 
  suboptimal traffic paths
- Management VLAN must be separate from user VLANs 
  for security and operational reasons
- OSPF default-information originate propagates the 
  default route to all OSPF neighbours automatically

---

## Next Steps
- Wireshark traffic capture before VPN (unencrypted)
- Site-to-site IPsec VPN between HQ and Branch
- Wireshark capture after VPN (encrypted comparison)
- OPNsense firewall with zone-based policies and NAT
- Ubuntu Server monitoring with syslog and SNMP
