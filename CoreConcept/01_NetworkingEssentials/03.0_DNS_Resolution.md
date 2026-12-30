[ChatGPT](https://chatgpt.com/share/6a6c7681-c3c0-83ee-b864-34556f5b75e3)

# How DNS resolution works

## The short version

DNS turns a name such as `www.google.com` into an IP address the browser can connect to. It is a distributed, hierarchical, heavily cached database.

The lookup tries caches first: browser, then OS, then recursive resolver. Only if all three miss does the resolver walk the hierarchy: **root → TLD → authoritative**. The answer is then cached for its TTL.

## Who does what

| Component | What it knows | Example |
| --- | --- | --- |
| Stub resolver (in the OS) | Its own cache, the hosts file, and which resolver to ask | Windows DNS client |
| Recursive resolver | Whatever it has cached; does the full lookup on a miss | ISP resolver, 8.8.8.8, 1.1.1.1 |
| Root server | Which servers run each top-level domain | Servers for `.com`, `.org`, `.in` |
| TLD server | Which name servers are responsible for each domain | `google.com` → `ns1.google.com` |
| Authoritative server | The actual records for the domain | `www.google.com` → `142.250.183.78` |

Root and TLD servers return **referrals**, not the final IP. Only the authoritative server owns the answer.

## Resolution step by step

With every cache empty, the resolver does all the walking:

```mermaid
sequenceDiagram
    participant C as Browser and OS
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative server
    C->>R: 1. IP of www.google.com?
    R->>Root: 2. query
    Root-->>R: 3. ask the .com servers
    R->>TLD: 4. query
    TLD-->>R: 5. ask ns1.google.com
    R->>Auth: 6. query
    Auth-->>R: 7. IP + TTL
    R-->>C: 8. IP + TTL (and caches it)
```

1. **Browser cache.** If it holds an unexpired entry, the lookup ends here with no network request.
2. **OS cache and hosts file.** The browser asks the OS, which checks both.
3. **Recursive resolver.** The OS sends one query to its configured resolver. Popular names are usually already cached here.
4. **Root server.** On a miss, the resolver asks a root server, which refers it to the `.com` servers.
5. **TLD server.** The `.com` server refers it to Google's name servers, such as `ns1.google.com`.
6. **Authoritative server.** Google's name server returns the IP address and a TTL.
7. **Cache and return.** The resolver stores the answer and returns it. The OS and browser cache it too.
8. **Connect.** The browser opens a TCP connection, does the TLS handshake, then sends the HTTP request. With HTTP/3, QUIC over UDP replaces the separate TCP and TLS steps.

**Recursive vs iterative.** The client makes a recursive query: "get me the final answer." The resolver makes iterative queries: each server replies with the answer or a referral to the next one.

**Root is rarely contacted.** Resolvers also cache the referrals. With the `.com` servers already known, a lookup for a new `.com` domain starts at the TLD step.

**Transport.** Classic DNS uses UDP port 53, falling back to TCP when a response is too large. DNS over HTTPS (DoH) and DNS over TLS (DoT) encrypt the query.

## Caching and TTL

TTL (time to live) is how many seconds a record may be cached. The domain owner sets it on the authoritative server.

| TTL | Gain | Cost |
| --- | --- | --- |
| Long, e.g. 86,400 s (1 day) | Fewer lookups, less load, survives short DNS outages | Changes take up to a day to reach everyone |
| Short, e.g. 60 s | Fast failover and traffic shifts | More queries and more frequent lookup latency |

- **The countdown is shared.** If a resolver has held a 300 s record for 200 s, it hands it out with 100 s left.
- **"Propagation" is cache expiry.** Nothing is pushed out; old entries simply time out.
- **TTL is not a guarantee.** Some resolvers and clients hold records longer than they should.
- **Failures are cached too.** A "no such domain" answer (NXDOMAIN) is kept for a while, so a newly created name may not resolve at once.
- **Before a migration,** lower the TTL at least one old-TTL period ahead, switch the IP, then raise it again.

## Record types worth knowing

| Record | Maps | Typical use |
| --- | --- | --- |
| A | Name → IPv4 address | Point a host at a server or load balancer |
| AAAA | Name → IPv6 address | Same, for IPv6 |
| CNAME | Name → another name | Point `www` at a CDN hostname |
| NS | Domain → its name servers | Delegation between levels of the hierarchy |
| MX | Domain → mail servers | Email delivery |
| TXT | Name → free text | Domain verification, SPF |

A CNAME means the resolver must then resolve the target name. It also cannot sit at the root of a domain (`example.com`), which is why AWS Route 53 offers alias records.

## DNS in system design

In an HLD answer, DNS is the first routing decision: it chooses which region, load balancer or CDN edge a user reaches.

- **Why it scales:** each level holds only its own part of the namespace, and caches absorb most queries.
- **Why it survives failures:** domains have several name servers. Root servers use anycast, where many machines share one IP and the network routes to a nearby one.
- **Round robin:** return several IPs to spread load. It is coarse, because DNS does not see server load and caching skews the split.
- **Geo or latency routing:** answer with a region near the user. The authoritative server usually sees the resolver's location, not the user's.
- **Failover:** health checks remove a dead IP, but clients may keep using it until the TTL expires.

**Rule of thumb:** use DNS to pick a region, and a load balancer to pick a server. The load balancer reacts in seconds and is not held back by client caches.

## Interview questions to rehearse

- **Does every lookup hit a root server?** No. Most end in a cache, and resolvers usually already know the TLD servers.
- **Does a root server know Google's IP?** No. It only knows who runs `.com`.
- **Recursive or iterative?** Client to resolver is recursive; resolver to root, TLD and authoritative is iterative.
- **You changed an IP and some users still reach the old server. Why?** Their caches have not expired. Keep the old server running for at least the old TTL.
- **Why not use DNS as the only load balancer?** It cannot see server load, and cached answers delay failover.
- **What if your DNS provider goes down?** Cached users keep working until the TTL expires; then the site is unreachable by name. A second provider reduces the risk.
