# Load Balancer

> Points marked 💡 are extra insights, not from the source material.

## TL;DR

- A dedicated load balancer (LB) sits between clients and servers and picks a server for each connection or request.
- **L4** routes *connections* using IP and port. It is fast and can't see the content.
- **L7** routes *requests* using URL, headers and cookies. It is flexible and costs more CPU.
- **Interview default:** L7 for HTTP traffic, L4 for WebSockets.
- Health checks turn an LB into a high-availability tool, not just a traffic splitter.

---

## 1. Why use a dedicated load balancer?

With client-side load balancing, each client keeps its own list of servers. That breaks down when:

- clients shouldn't know that multiple servers exist, or
- there are many clients you don't control, and they need server changes quickly.

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
```

| Gain | Cost |
|---|---|
| Server list updates take effect fast | One extra network hop per request |
| Fine-grained control over routing | One more component to run and keep available |

💡 **Client-side LB still has a place.** For internal microservices you control both ends, so gRPC client-side balancing or a service mesh can avoid the central hop. Use a dedicated LB at the public edge.

---

## 2. Layer 4 load balancer

Works at the **transport layer (TCP/UDP)**. It routes on IP addresses and ports without reading the payload.

**Mental model:** the client behaves as if it had a direct TCP connection to one backend server.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as L4 LB
    participant S as Server 2
    C->>LB: TCP handshake
    LB->>S: TCP handshake
    Note over C,S: Connection is now pinned to Server 2
    C->>S: Request 1 (via LB)
    C->>S: Request 2 (via LB, same server)
```

- The whole TCP session stays on the same server.
- Very fast, because there is little to inspect.
- Can't route on application data such as a URL path or cookie.
- Example: **AWS NLB**

**Use for:** WebSockets, other persistent-connection protocols, and high-throughput traffic needing little application logic.

💡 **L4 balances connections, not load.** One busy connection counts the same as one idle connection. This matters for **HTTP/2 and gRPC**, which send many requests over one long-lived connection: behind an L4 LB, all of them hit the same server. Use L7 or client-side balancing there.

---

## 3. Layer 7 load balancer

Works at the **application layer** and understands protocols like HTTP. It **terminates** the client's connection, reads the request, then forwards it over a **separate** connection to a backend.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as L7 LB
    participant A as API server
    participant W as Web server
    C->>LB: TCP handshake (ends at LB)
    C->>LB: GET /api/users
    LB->>A: Forward on LB-to-server connection
    A-->>LB: Response
    LB-->>C: Response
    C->>LB: GET /home (same client connection)
    LB->>W: Forward to a different server
```

- Routes on URL, headers, cookies and so on.
- Uses more CPU, since it processes each request.
- Examples of routing: `/api/*` to one server group and pages to another (similar to an API Gateway), or cookie-based stickiness for a user.
- Example: **AWS ALB**

**Use for:** almost all HTTP traffic, including REST, long polling and SSE.

💡 **What termination gives you in practice:**

- **TLS offloading:** certificates are managed at the LB.
- **Backend connection reuse:** many client connections can share fewer backend connections.
- **Safe retries:** the LB can retry an idempotent request on another server.
- **Gotcha:** the backend sees the LB's IP, so read the client IP from `X-Forwarded-For`, and trust that header only when it comes from your LB.

---

## 4. L4 vs L7

| | L4 | L7 |
|---|---|---|
| OSI layer | Transport (TCP/UDP) | Application (HTTP etc.) |
| Balances | Connections | Requests |
| Routes on | IP, port | URL, headers, cookies |
| Client connection | Behaves as one end-to-end connection | Terminated; separate backend connection |
| Speed | Faster | Slower, more CPU |
| Best for | WebSockets, raw throughput | HTTP-based traffic |
| AWS | NLB | ALB |

```mermaid
flowchart TD
    A{WebSockets or non-HTTP protocol?} -->|Yes| L4[L4 load balancer]
    A -->|No, HTTP| L7[L7 load balancer]
```

💡 **"WebSocket means L4" is a guideline, not a hard rule.** ALB, NGINX, HAProxy and Envoy all support WebSockets. L7 is reasonable if you also need path routing or auth at the edge. Either way, tune the **idle timeout** and send heartbeats, or quiet connections will be dropped.

---

## 5. Health checks and fault tolerance

The LB probes each server at a set interval, stops routing to servers that fail, and resumes when they recover. This is automatic failover.

| Type | Checks | Misses |
|---|---|---|
| **TCP** | Server accepts connections | App that is up but returning errors |
| **HTTP (L7)** | Endpoint returns success, e.g. `200` | Whatever the endpoint doesn't test |

💡 **Insights**

- **Failover isn't instant.** Detection time ≈ interval × failure threshold. With 10 s and 3 failures, a dead server can receive traffic for about 30 s, so clients still need timeouts and retries.
- **Don't put shared dependencies in the check.** If every server's check queries the same DB, one DB blip marks the *whole fleet* unhealthy. Check only what is specific to that instance.
- **Spring Boot:** point the LB at `/actuator/health/readiness`, not liveness. Readiness means "can take traffic"; liveness means "should be restarted".
- **Drain on deploy:** let in-flight requests finish before removing a server (connection draining plus `server.shutdown=graceful`).

---

## 6. Load balancing algorithms

| Algorithm | How it picks | Good for |
|---|---|---|
| **Round Robin** | Next server in order | Stateless apps, similar servers |
| **Weighted Round Robin** 💡 | In order, but in proportion to each server's weight | Servers of different sizes, canary releases |
| **Random** | Any server | Stateless apps, similar servers |
| **Least Connections** | Fewest active connections | WebSocket, SSE |
| **Least Response Time** | Fastest responding | Servers with uneven performance |
| **IP Hash** | Hash of client IP | Session persistence |

- **Default:** Round Robin or Random. New servers start receiving traffic with no special configuration.
- **Persistent connections:** Least Connections, so one server doesn't slowly accumulate them all.

💡 **Weighted Round Robin example**

Weights A = 3, B = 1, C = 1 mean A gets 3 of every 5 requests (60%), and B and C get 1 each (20%).

- Simple version: `A A A B C`, which sends A a burst.
- Smooth version (used by NGINX): `A B A C A`, same ratio but spread out.

Use it when servers have different capacity, or for a canary release (e.g. weight 95 for the old version, 5 for the new one). The weights are usually static, so it won't react if a server slows down; **Weighted Least Connections** handles that better.

💡 **Traps**

- **IP Hash:** users behind one corporate or mobile NAT share an IP and all land on one server. With simple modulo hashing, adding a server also remaps most clients; consistent hashing reduces that.
- **Least Response Time:** a broken server returning instant `500`s looks "fastest" and can attract traffic.
- **Least Connections:** a new, empty server can be flooded at once. Slow start helps.
- **Scaling out doesn't move existing WebSockets.** New servers only get *new* connections. When a server dies, its clients all reconnect together, so use backoff with jitter.
- **Prefer stateless servers to sticky sessions.** Keep session state in Redis or a token, so any server can handle any request.

---

## 7. Real-world implementations

| Type | Examples |
|---|---|
| Hardware | F5 BIG-IP |
| Software | HAProxy, NGINX, Envoy |
| Cloud | AWS ELB (ALB/NLB), Google Cloud Load Balancing, Azure Load Balancer |

- High-end hardware LBs can reach hundreds of millions of requests per second; a software LB is more limited.
- Scaling the LB itself rarely comes up in SWE interviews. If it does, hardware LBs are one valid answer.

💡 **Insights**

- **AWS naming:** ELB is the family name. ALB (L7) and NLB (L4) are members of it.
- **Software LBs scale horizontally.** The per-instance limit is real, but you can run many behind DNS or anycast, often as an L4 tier in front of an L7 tier. In a cloud design this is usually a more natural answer than hardware.

---

## 8. Isn't the LB a single point of failure? 💡

A common follow-up. Ways to handle it:

1. **Active-passive pair** sharing a virtual IP; the standby takes over on failure.
2. **Active-active LBs** behind DNS or anycast.
3. **Managed cloud LB** spread across multiple availability zones.

**One-line answer:** "I'd use a managed LB across multiple AZs, so the LB layer is redundant too."

---

## 9. Interview cheat sheet

| Scenario | Say this |
|---|---|
| Standard REST service | L7 + Round Robin, stateless servers |
| Chat or live updates over WebSocket | L4 + Least Connections |
| SSE | L7 + Least Connections |
| gRPC between services | L7 or client-side LB, not plain L4 |
| Mixed server sizes or canary release | Weighted Round Robin |
| Path-based routing to services | L7 or API Gateway |

**Sample answer**

> "I'll put an L7 load balancer in front of the stateless API servers, using round robin and HTTP health checks. The chat service uses WebSockets, so it gets an L4 load balancer with least connections, because those connections are long-lived."

## 10. Self-check

1. Why does gRPC balance poorly behind an L4 LB?
2. What can an HTTP health check catch that a TCP check can't?
3. Why is Least Connections better than Round Robin for WebSockets?
4. You add two servers to an overloaded WebSocket fleet. Why doesn't load drop immediately?
5. Why is checking the shared DB in a health endpoint risky?

<details>
<summary>Answers</summary>

1. Many requests share one long-lived connection, and L4 pins that connection to one server.
2. An app that accepts connections but returns errors such as `500`.
3. Connections last a long time at different lengths, so equal *assignment* doesn't mean equal *active* connections.
4. Existing connections stay where they are; only new ones reach the new servers.
5. One DB problem fails every server's check at once, so the LB sees no healthy servers.

</details>