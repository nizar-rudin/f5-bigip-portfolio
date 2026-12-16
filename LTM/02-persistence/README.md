# Lab 02: Session persistence

## Objective
Keep a client on the same backend server for the length of a session, comparing **cookie persistence** (layer 7) with **source address affinity** (layer 4), and understand when to use each.

## Topology
Same as [Lab 01](../01-basic-load-balancing/). Builds on `vs_http_web` and `pool_web`.

```mermaid
flowchart LR
    C[Client] -->|1st request| VS[vs_http_web]
    VS -->|Set-Cookie: BIGipServerpool_web| C
    C -->|next requests with cookie| VS
    VS --> S2[same server: web2]
```

## Configuration

### tmsh
```bash
# Option A: cookie insert persistence
tmsh create ltm persistence cookie persist_cookie_web \
    defaults-from cookie method insert expiration 0
tmsh modify ltm virtual vs_http_web persist replace-all-with { persist_cookie_web }

# Option B: source address affinity (with cookie as fallback)
tmsh create ltm persistence source-addr persist_src_web \
    defaults-from source_addr timeout 300 mask 255.255.255.255
tmsh modify ltm virtual vs_http_web \
    persist replace-all-with { persist_cookie_web } fallback-persistence persist_src_web

tmsh save sys config
```

### GUI
1. **Local Traffic > Profiles > Persistence > Create** (Cookie / Source Address Affinity)
2. **Virtual Server > Resources**: set Default Persistence Profile and Fallback Persistence Profile

## Verification
<!-- TODO: paste your real output -->
```bash
# Without a cookie jar: different servers
for i in 1 2 3; do curl -s http://10.1.10.100/; done

# With a cookie jar: same server every time
curl -s -c jar.txt http://10.1.10.100/
for i in 1 2 3; do curl -s -b jar.txt http://10.1.10.100/; done
cat jar.txt   # shows BIGipServerpool_web cookie

# Persistence table on BIG-IP
tmsh show ltm persistence persist-records
```

## Troubleshooting
<!-- TODO -->
| Symptom | Cause | Fix |
|---------|-------|-----|
| Cookie persistence not working | No HTTP profile on the virtual server | Add the `http` profile |
| All users stick to one server | Clients behind one NAT IP with source address persistence | Use cookie persistence instead |

## Lessons learned
<!-- TODO: e.g. why source-addr is a problem behind NAT, what the BIGipServer cookie value encodes -->

## References
- [F5 Knowledge Center: persistence profiles](https://my.f5.com/) (search "cookie persistence")
