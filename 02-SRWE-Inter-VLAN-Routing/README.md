# Cisco SRWE Lab 4.5.1 – Inter-VLAN Routing Challenge

## Overview
This repository contains the completed Cisco Packet Tracer topology (`.pka`) and full device running configurations (`S1` and `R1`) for **CCNA Switching, Routing, and Wireless Essentials (SRWE) Lab 4.5.1**.

## Network Topology & VLAN Design
| VLAN ID | Name | Network / Subnet | Default Gateway (`R1`) | Assigned Ports (`S1`) |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Faculty/Staff | `172.17.10.0/24` | `172.17.10.1` (`G0/1.10`) | `Fa0/11 - 17` |
| **20** | Students | `172.17.20.0/24` | `172.17.20.1` (`G0/1.20`) | `Fa0/18 - 24` |
| **30** | Guest(Default) | `172.17.30.0/24` | `172.17.30.1` (`G0/1.30`) | `Fa0/6` |
| **88** | Native | — | Native 802.1Q (`G0/1.88`) | Trunk `G0/1` (Untagged) |
| **99** | Management | `172.17.99.0/24` | `172.17.99.1` (`G0/1.99`) | SVI `Vlan99` (`172.17.99.10`) |

## Key Configurations Implemented
* **Router-on-a-Stick (`R1`):** Configured 802.1Q subinterfaces (`G0/1.10`, `.20`, `.30`, `.88 native`, `.99`) and external server link (`G0/0` – `209.165.200.225/27`).
* **Switch Trunking & Security (`S1`):** Configured static 802.1Q trunking on `G0/1` with Native VLAN `88`, restricted allowed VLANs (`10,20,30,88,99`), disabled DTP (`switchport nonegotiate`), and shut down unused ports (`Fa0/1-5`, `Fa0/7-10`, `G0/2`).
* **Device Hardening:** Enabled `service password-encryption`, `no ip domain-lookup`, encrypted privileged EXEC (`enable secret`), console/VTY passwords, and MOTD banners.

## Files Included
* `4.5.1-inter-vlan-routing-challenge.pka` — Completed Cisco Packet Tracer activity file (100% assessment score).
* `R1-running-config.txt` — Clean running configuration for router `R1`.
* `S1-running-config.txt` — Clean running configuration for switch `S1`.
