# Lab 01: Basic load balancing

## Objective
Publish a web application through a BIG-IP virtual server that spreads traffic across a pool of web servers and removes unhealthy servers automatically with an HTTP health monitor.

## Topology

```mermaid
flowchart LR
    C[Client] -->|HTTP :80| VS[vs_http_web<br/>10.1.10.100:80]
    VS --> P{{pool_web<br/>round robin}}
    P --> S1[web1 10.1.20.11:80]
    P --> S2[web2 10.1.20.12:80]
    P --> S3[web3 10.1.20.13:80]
```

## Prerequisites
- VLANs `external` and `internal` with self IPs configured
- Three backend web servers, each returning a page that shows its own hostname (makes load balancing visible)

## Configuration

### tmsh
```bash
# 1. Health monitor: expects HTTP 200 from /
tmsh create ltm monitor http mon_http_web \
    send "GET / HTTP/1.1\r\nHost: lab.local\r\nConnection: close\r\n\r\n" \
    recv "200 OK" interval 5 timeout 16

# 2. Pool with three members
tmsh create ltm pool pool_web \
    monitor mon_http_web load-balancing-mode round-robin \
    members add { 10.1.20.11:80 10.1.20.12:80 10.1.20.13:80 }

# 3. Virtual server with SNAT automap
tmsh create ltm virtual vs_http_web \
    destination 10.1.10.100:80 ip-protocol tcp \
    profiles add { http tcp } pool pool_web \
    source-address-translation { type automap }

tmsh save sys config
```

### GUI
1. **Local Traffic > Monitors > Create**: type HTTP, send/receive strings as above
2. **Local Traffic > Pools > Create**: add monitor and the three members
3. **Local Traffic > Virtual Servers > Create**: destination, HTTP profile, SNAT Automap, default pool

<!-- TODO: add screenshots to images/ and link them here, e.g. ![pool](images/pool.png) -->

## Verification
<!-- TODO: paste your real output. Do not invent results. -->
```bash
# From the client: each request should hit a different server
for i in 1 2 3 4 5 6; do curl -s http://10.1.10.100/ ; done

# On BIG-IP
tmsh show ltm pool pool_web members
tmsh show ltm virtual vs_http_web
```

**Failover test:** stop the web service on one server and confirm the member turns red/offline and traffic continues on the others.

## Troubleshooting
<!-- TODO: fill with problems you actually hit -->
| Symptom | Cause | Fix |
|---------|-------|-----|
| Pool members down but servers are up | Wrong `recv` string or missing Host header in `send` | Test with `curl -v` from BIG-IP, adjust the monitor |
| Client gets no response | Servers route replies to their own gateway, not BIG-IP | Enable SNAT automap, or set BIG-IP internal self IP as server gateway |

## Lessons learned
<!-- TODO: your own takeaways -->

## References
- [F5: Manual chapter on pools and virtual servers](https://techdocs.f5.com/)
