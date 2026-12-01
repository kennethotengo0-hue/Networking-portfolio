# Lab 5.1.9: Investigate Spanning Tree Protocol (STP) Loop Prevention

## Overview
This lab demonstrates how IEEE 802.1D Spanning Tree Protocol (STP) prevents Layer 2 switching loops in a redundant switched network by electing a Root Bridge and placing redundant paths into a Blocking (BLK) state.

## Key Concepts & Observations
* **Root Bridge Election:** Switches exchange Bridge Protocol Data Units (BPDUs) to elect the switch with the lowest Bridge ID (Priority + MAC address) as the Root Bridge.
* **Port Roles & States:**
  * **Root Ports (RP):** Forwarding (`FWD`) ports on non-root switches with the lowest root path cost to the Root Bridge.
  * **Designated Ports (DP):** Forwarding (`FWD`) ports elected on every segment (all ports on the Root Bridge are Designated Ports).
  * **Alternate / Non-Designated Ports:** Placed in Blocking (`BLK`) state to break the Layer 2 loop while remaining ready for failover.
* **Convergence & Failover:** Disconnecting an active forwarding link triggers STP recalculation, transitioning the previously blocked redundant port to Forwarding (`FWD`) to restore end-to-end connectivity.

## Verification & Topology Screenshots
![STP Topology and Port States](./topology.png)
![STP Failover Convergence](./verification.png)

## Files Included
* **`5.1.9-packet-tracer---investigate-stp-loop-prevention.pka`** — Completed Cisco Packet Tracer activity file.
* **`topology.png` & `verification.png`** — Screenshots showing initial STP port states (`FWD`/`BLK`) and failover convergence.
