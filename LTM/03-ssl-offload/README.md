# Lab 03: SSL offload

## Objective
Terminate HTTPS on the BIG-IP (client SSL profile) so backend servers receive plain HTTP, and redirect all HTTP requests to HTTPS.

## Topology

```mermaid
flowchart LR
    C[Client] -->|HTTPS :443| VS443[vs_https_web<br/>10.1.10.100:443<br/>clientssl]
    C -->|HTTP :80| VS80[vs_http_redirect<br/>10.1.10.100:80]
    VS80 -->|301 to https://| C
    VS443 -->|HTTP :80| P{{pool_web}}
```

## Configuration

### tmsh
```bash
# 1. Lab certificate (self-signed, lab only). In the GUI: System > Certificate Management > SSL Certificate List > Create
#    Import or create cert "lab.local" + key "lab.local"

# 2. Client SSL profile
tmsh create ltm profile client-ssl clientssl_lab \
    defaults-from clientssl cert-key-chain replace-all-with { lab { cert lab.local key lab.local } }

# 3. HTTPS virtual server
tmsh create ltm virtual vs_https_web \
    destination 10.1.10.100:443 ip-protocol tcp \
    profiles add { tcp http clientssl_lab { context clientside } } \
    pool pool_web persist replace-all-with { persist_cookie_web } \
    source-address-translation { type automap }

# 4. HTTP to HTTPS redirect, using the built-in iRule
tmsh modify ltm virtual vs_http_web pool none rules { _sys_https_redirect }

tmsh save sys config
```

## Verification
<!-- TODO: paste your real output -->
```bash
curl -I http://10.1.10.100/          # expect 301/302 with Location: https://...
curl -vk https://10.1.10.100/        # shows TLS handshake and lab certificate
openssl s_client -connect 10.1.10.100:443 -servername lab.local </dev/null

tmsh show ltm profile client-ssl clientssl_lab
```

## Troubleshooting
<!-- TODO -->
| Symptom | Cause | Fix |
|---------|-------|-----|
| Browser warning | Self-signed certificate | Expected in a lab; import the lab CA on the client to remove it |
| Redirect loop | Backend app also redirects to HTTPS | Insert `X-Forwarded-Proto: https` header or disable redirect on the app |

## Lessons learned
<!-- TODO: e.g. offload vs. bridging (serverssl), CPU savings, inspection for ASM later -->

## References
- [F5: SSL traffic management](https://techdocs.f5.com/)
