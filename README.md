# Campus Area Network (CAN) Design

A multi-building enterprise Campus Area Network simulation built in **Cisco Packet Tracer** (`Campus_Area_Network_Final.pkt`), designed for scalability, high availability, and fault-tolerant dynamic routing.

---

## Overview

- **Simulation File:** [`Campus_Area_Network_Final.pkt`](./Campus_Area_Network_Final.pkt)
- **Author:** [Karbasappa Seegi](https://github.com/karbasappasigi)
- **Tool:** Cisco Packet Tracer

## Key Architecture & Features

- **Multi-Building Campus Topology:** Structured enterprise campus network spanning **3 primary academic buildings** and supporting **500+ endpoints** using Variable Length Subnet Masking (VLSM).
- **Dynamic Routing & Failover:** Configured **OSPF** and **RIP** dynamic routing with route redistribution and redundant links for automatic failover recovery.
- **Switching & Loop Prevention:** Segmented local networks with VLANs and **Spanning Tree Protocol (STP)** for Layer 2 loop prevention.
- **Core Network Services:** Integrated centralized **HTTP**, **DNS**, and multi-scope **DHCP** infrastructure services across campus subnets.
- **Validated Performance:** Load-tested and verified network convergence with a **98.5% packet delivery success rate**.

---

## Repository Structure

```text
campus-area-network/
├── Campus_Area_Network_Final.pkt   # Cisco Packet Tracer simulation topology
├── .gitignore
└── README.md
```

## How to Open & Run

1. Clone this repository or download [`Campus_Area_Network_Final.pkt`](./Campus_Area_Network_Final.pkt):
   ```bash
   git clone https://github.com/karbasappasigi/Campus-area-network.git
   ```
2. Open **Cisco Packet Tracer**.
3. Go to **File → Open...** and select `Campus_Area_Network_Final.pkt`.
4. Switch between **Realtime** and **Simulation** modes to inspect packet flows, routing tables (`show ip route`), and failover behavior.

---

## Connect

- **GitHub:** [github.com/karbasappasigi](https://github.com/karbasappasigi)
- **Portfolio:** [karbasappasigi.github.io/karbasappa-portfolio](https://karbasappasigi.github.io/karbasappa-portfolio/)
- **LinkedIn:** [linkedin.com/in/karbasappa-seegi](https://www.linkedin.com/in/karbasappa-seegi)
