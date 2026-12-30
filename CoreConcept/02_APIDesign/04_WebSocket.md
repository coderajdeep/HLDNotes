## WebSocket

**WebSocket** is a communication protocol that provides a **persistent, full-duplex connection** between a client and server over a single TCP connection.

It is useful when both sides need to communicate **in real time**, such as chat, live notifications, multiplayer games, and live dashboards.

### How it works

1. Client first sends an HTTP request asking to **upgrade the connection to WebSocket**.
2. Server accepts the upgrade.
3. The connection becomes a persistent WebSocket connection.
4. Now **both client and server can send messages independently at any time**.

```text
Client                    Server
  |                         |
  |--- HTTP Upgrade ------->|
  |<-- 101 Switching -------|
  |                         |
  |<====== WebSocket ======>|
  |                         |
  |--- message ------------>|
  |<--- message ------------|
  |<--- message ------------|
  |--- message ------------>|
```

### WebSocket vs normal HTTP

| Feature | HTTP | WebSocket |
|---|---|---|
| Connection | Request/response | Persistent |
| Communication | Primarily client → server | Client ↔ Server |
| Server can initiate data | Not directly | Yes |
| Full-duplex | No | **Yes** |
| Real-time communication | Requires techniques like polling/SSE | **Native** |
| Typical use | REST APIs, web pages | Chat, gaming, live updates |

### Important point

WebSocket is **not just a faster HTTP connection**. HTTP is used for the initial handshake, but after the upgrade, communication uses the **WebSocket protocol** over the established TCP connection.

[ChatGPT link](https://chatgpt.com/share/6a9fecc1-5138-83ee-92e3-238c835455e1)


**1. Load balancing**
- An L7 load balancer must support the HTTP `Upgrade`. An L4 one simply forwards TCP, so it is a common, simple choice.
- Balancing happens only at connect time. If you add a new server, existing connections stay where they are, so it sits idle while the old ones remain loaded. **Least connections** usually works better than round robin.

**2. Routing messages across servers**
- If Alice is on server 1 and Bob is on server 7, server 1 can't reach Bob directly.
- The usual fixes are Pub/Sub (such as Redis or Kafka), a registry mapping `userId → server`, or consistent hashing of users to servers.

**In an interview**, a strong design is to keep a thin **WebSocket gateway layer** that only manages connections, with stateless business services behind it. You can then deploy business logic often without dropping users.

Also justify using WebSocket at all: if only the server pushes data, as with notifications or live scores, **SSE** is simpler because it runs over normal HTTP and browsers reconnect automatically. It still holds connections open, though, so many of these challenges remain.

**In short:**

> **WebSocket = persistent + bidirectional + real-time communication between client and server.**
