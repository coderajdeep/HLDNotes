In distributed systems and web applications, **polling** and **long polling** are techniques where the **client repeatedly communicates with the server to find out whether new data is available**.

They are often discussed when comparing them with **WebSockets** and **Server-Sent Events (SSE)**.

---

# 1. Polling

**Polling = Client asks the server periodically: "Do you have anything new?"**

For example, suppose you have a notification system.

The client sends:

```text
Client → Server: Any new notifications?
Server → Client: No
```

After 5 seconds:

```text
Client → Server: Any new notifications?
Server → Client: No
```

After another 5 seconds:

```text
Client → Server: Any new notifications?
Server → Client: Yes, you have 2 new notifications.
```

### Timeline

```text
Client                    Server
  |                         |
  |---- GET /notifications->|
  |<------- [] -------------|
  |                         |
  |       wait 5 sec        |
  |                         |
  |---- GET /notifications->|
  |<------- [] -------------|
  |                         |
  |       wait 5 sec        |
  |                         |
  |---- GET /notifications->|
  |<--- [notification] -----|
```

This is called **short polling** or simply **polling**.

---

# 2. Why do we need polling?

HTTP traditionally follows a request-response model:

```text
Client → Request → Server
Client ← Response ← Server
```

The server doesn't normally initiate a new HTTP response whenever something happens.

Suppose the server gets a new notification at:

```text
10:01:03
```

But the client polls every 10 seconds:

```text
10:01:00 → poll
10:01:10 → poll
```

The client won't know about the notification until `10:01:10`.

Polling solves this by making the client repeatedly ask the server.

---

# 3. Problem with normal polling

Consider:

```text
Every 5 seconds:
Client → Server: Anything new?
Server → Client: No
```

If you have:

```text
1 million clients
```

and each polls every 5 seconds:

```text
1,000,000 / 5 = 200,000 requests/sec
```

Most of those requests may simply return:

```json
[]
```

So you generate a huge amount of unnecessary traffic.

This is one of the major disadvantages of short polling.

---

# 4. Long Polling

**Long polling is a smarter version of polling.**

Instead of immediately responding:

```text
Client → Server: Any new notifications?
Server → Client: No
```

the server says, essentially:

> "I'll keep this request open for a while. If something happens, I'll respond immediately."

For example:

```text
Client                         Server
  |                              |
  |--- GET /notifications ------>|
  |                              |
  |       request remains        |
  |       open / waiting         |
  |                              |
  |                              |
  |       New notification       |
  |             happens          |
  |                              |
  |<--- notification ------------|
  |                              |
```

The client then immediately sends another request:

```text
Client                         Server
  |                              |
  |--- GET /notifications ------>|
  |                              |
  |       waiting...             |
```

---

# 5. Example

Suppose your server has:

```http
GET /messages
```

### Normal polling

Client:

```http
GET /messages
```

Server:

```json
[]
```

Client waits 5 seconds.

```http
GET /messages
```

Server:

```json
[]
```

Client waits another 5 seconds.

```http
GET /messages
```

Server:

```json
[]
```

Eventually:

```http
GET /messages
```

Server:

```json
[
  {
    "id": 101,
    "message": "Hello"
  }
]
```

---

### Long polling

Client:

```http
GET /messages
```

Server:

```text
(waiting...)
```

The HTTP connection remains open.

Then someone sends a message.

Server immediately responds:

```json
[
  {
    "id": 101,
    "message": "Hello"
  }
]
```

Client receives it and immediately starts another request:

```http
GET /messages
```

Server waits again.

---

# 6. Long polling is NOT a permanently open connection

This is an important interview point.

Long polling typically works like this:

```text
Request
   ↓
Server waits
   ↓
Data available OR timeout
   ↓
Response
   ↓
Client makes another request
   ↓
Server waits again
```

So the connection is **temporarily held open**.

For example, server might wait up to:

```text
30 seconds
```

If no data arrives:

```text
Client → GET /messages

        30 seconds...

Server → 204 No Content
```

Then the client immediately makes another request.

---

# 7. Polling vs Long Polling

| | Polling | Long Polling |
|---|---|---|
| Client repeatedly sends requests | Yes | Yes |
| Server waits for data | No | Yes |
| Request frequency | High | Lower |
| Empty responses | Common | Much less common |
| Latency | Depends on polling interval | Usually lower |
| Server connections | Short-lived | Held open temporarily |
| Implementation | Simple | More complex |
| Resource usage | More HTTP requests | Fewer requests but longer-held connections |

---

# 8. Long Polling vs WebSocket

This is especially important for HLD interviews.

### Long polling

```text
Client ───── HTTP request ─────→ Server
       ←──── HTTP response ─────
       ───── HTTP request ─────→
       ←──── HTTP response ─────
       ───── HTTP request ─────→
```

The client repeatedly creates requests.

### WebSocket

After the initial handshake:

```text
Client ═════════════════════════ Server
       ←→ messages both ways ←→
       ←→ messages both ways ←→
       ←→ messages both ways ←→
```

A persistent connection is maintained.

WebSocket supports **bidirectional communication**.

---

# 9. Long Polling vs SSE

SSE is another important comparison.

### Long polling

```text
Client → Request
             ↓
          Server waits
             ↓
Client ← Response
             ↓
Client → New Request
```

### SSE

```text
Client → HTTP Request
             ↓
       Persistent connection
             ↓
Server ─────→ Event
Server ─────→ Event
Server ─────→ Event
Server ─────→ Event
```

SSE is designed for **server → client streaming** over a persistent HTTP connection.

---

# 10. When would you use each?

A simple mental model:

```text
Need occasional updates?
        ↓
    Polling
```

```text
Need near-real-time updates
but don't want WebSocket?
        ↓
   Long Polling
```

```text
Server → Client continuous updates
        ↓
       SSE
```

```text
Client ↔ Server real-time,
bidirectional communication
        ↓
    WebSocket
```

### Examples

**Polling**
- Periodic job-status checking
- Updating dashboards every 30 seconds
- Checking whether a report is ready

**Long polling**
- Older chat applications
- Notifications
- Near-real-time updates where WebSocket isn't available or desired

**SSE**
- Live stock/price feeds
- Server notifications
- Live dashboards
- Streaming status updates

**WebSocket**
- Chat
- Multiplayer games
- Collaborative editing
- Real-time bidding

---

### One-line interview definition

> **Polling** is when the client periodically sends requests to check for new data. **Long polling** improves this by keeping the request open until data becomes available or a timeout occurs, after which the client sends another request.

The key distinction to remember is:

**Polling = "Ask repeatedly."**  
**Long polling = "Ask, then wait for the answer."**

[ChatGPT](https://chatgpt.com/share/6aaa1ccd-43f0-83ee-b74d-38345248670b)
