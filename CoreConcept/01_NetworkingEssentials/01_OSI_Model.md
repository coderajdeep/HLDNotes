The **OSI model (Full form : Open Systems Interconnection)** is a 7-layer framework that describes how data travels from an application on one machine to an application on another, with each layer handling one job and serving the layer above it.

| # | Layer | Job | Examples |
|---|---|---|---|
| 7 | Application | Network services for apps | HTTP, DNS, SMTP |
| 6 | Presentation | Encoding, encryption, compression | TLS*, JSON, JPEG |
| 5 | Session | Opens, manages and closes sessions | RPC, NetBIOS |
| 4 | Transport | Process-to-process delivery, using ports | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, ICMP, routers |
| 2 | Data Link | Node-to-node delivery on a local link | Ethernet, MAC, switches |
| 1 | Physical | Raw bits over the medium | Cables, radio, hubs |

*TLS doesn't map cleanly to one layer; it sits between the transport and application layers.

**How it flows:** the sender passes data down from layer 7 to layer 1, with layers adding their own headers (encapsulation). The receiver reverses the process.

**In practice:** the internet runs on the simpler TCP/IP model, which merges layers 5–7 into one application layer. OSI is mainly used for teaching, troubleshooting and terms like "L4 vs L7 load balancer": L4 routes by IP and port, while L7 routes by HTTP content such as path or headers.

The TCP/IP model has 4 layers, and it lines up with OSI by merging the top three layers and the bottom two:

| OSI layer | TCP/IP layer | Protocols | Data unit |
|---|---|---|---|
| 7 Application, 6 Presentation, 5 Session | **Application** | HTTP, DNS, SMTP, SSH | Message |
| 4 Transport | **Transport** | TCP, UDP | Segment (TCP) / datagram (UDP) |
| 3 Network | **Internet** | IP, ICMP | Packet |
| 2 Data Link, 1 Physical | **Link** (Network Access) | Ethernet, Wi-Fi | Frame / bits |

**Mnemonic (7 to 1):** All People Seem To Need Data Processing.