# Layer 3 – Network Layer (IP)

## Core Responsibilities

### 1. Logical Addressing (IP Addressing)
- Assigns **IP addresses** to uniquely identify devices across networks.

### 2. Routing Packets Between Networks
- Decides **which path a packet should take** to reach its destination.
- Done using:
  - Routers
  - Routing tables
  - Routing protocols
- *(This becomes clearer with AWS networking: VPCs, route tables, etc.)*

### 3. Packet Forwarding
- Encapsulates data into **IP packets / datagrams**.
- Routers forward packets **hop-by-hop** toward the destination.

### 4. Inter-network Communication
- **Layer 2** works only inside the same LAN.
- **Layer 3** enables:
  - Communication across different networks/subnets
  - Internet connectivity
- Without Layer 3, a device could talk **only within its local network**.

---

## What IP Does NOT Do
IP is a **best-effort** protocol. It does **not** guarantee:
- Delivery
- Ordering
- Retransmission
- Reliability

These are handled by **Layer 4** protocols:

| Protocol | Full Form                      | Nature             |
|----------|--------------------------------|--------------------|
| TCP      | Transmission Control Protocol  | Reliable           |
| UDP      | User Datagram Protocol         | Fast, unreliable   |
| QUIC     | Quick UDP Internet Connections | Top of UDP         |

---
