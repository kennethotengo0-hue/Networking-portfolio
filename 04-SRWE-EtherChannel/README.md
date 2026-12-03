# Lab 6.4.2: Implement EtherChannel

## Overview
This lab demonstrates bundling multiple physical Ethernet links between switches into a single logical EtherChannel (`Port-channel`) interface using Cisco PAgP and IEEE 802.3ad LACP to increase aggregate bandwidth and provide link redundancy without Spanning Tree Protocol (STP) blocking redundant paths.

## Key Configurations & Verification
* **PAgP EtherChannel (`Port-channel 1`):** Configured between switches using `channel-group 1 mode desirable` (active negotiation) and `mode auto`.
* **LACP EtherChannel (`Port-channel 2` & `Port-channel 3`):** Configured using IEEE standard `channel-group <number> mode active` and `mode passive`.
* **Trunking on Logical Interfaces:** Applied `switchport mode trunk` directly to the `Port-channel` logical interfaces so member links inherit identical trunk settings.
* **STP Integration:** Verified via `show spanning-tree` that STP treats each bundled `Port-channel` as a single logical link (`Po1`, `Po2`, `Po3`) rather than blocking individual physical member cables.

## Verification & Topology Screenshots
![EtherChannel Topology](./topology.png)
![EtherChannel Summary Verification](./verification.png)

## Files Included
* **`6.4.2-packet-tracer---implement-etherchannel.pka`** — Completed Cisco Packet Tracer activity file.
* **`topology.png` & `verification.png`** — Screenshots showing the completed topology and `show etherchannel summary` (`SU` / `P` flags).
