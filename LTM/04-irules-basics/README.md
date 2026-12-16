# Lab 04: iRules basics

## Objective
Use iRules to make traffic decisions the GUI cannot: send `/api/*` requests to a separate pool, insert the client IP in a header, and log requests.

## Topology

```mermaid
flowchart LR
    C[Client] --> VS[vs_https_web]
    VS -->|/api/*| PA{{pool_api<br/>web3}}
    VS -->|everything else| PW{{pool_web<br/>web1, web2}}
```

## Configuration

### iRule: `irule_uri_routing`
```tcl
when HTTP_REQUEST {
    # Pass the real client IP to the backend (SNAT hides it)
    HTTP::header replace X-Forwarded-For [IP::client_addr]

    switch -glob [string tolower [HTTP::uri]] {
        "/api/*" {
            pool pool_api
        }
        default {
            pool pool_web
        }
    }
    log local0. "Client [IP::client_addr] requested [HTTP::host][HTTP::uri]"
}
```

### tmsh
```bash
tmsh create ltm pool pool_api monitor mon_http_web members add { 10.1.20.13:80 }
# Create the iRule in GUI: Local Traffic > iRules > Create (paste the code above)
tmsh modify ltm virtual vs_https_web rules { irule_uri_routing }
tmsh save sys config
```

## Verification
<!-- TODO: paste your real output -->
```bash
curl -sk https://10.1.10.100/          # served by web1/web2
curl -sk https://10.1.10.100/api/test  # served by web3

# Log output on BIG-IP
tail -f /var/log/ltm | grep requested
```

## Troubleshooting
<!-- TODO -->
| Symptom | Cause | Fix |
|---------|-------|-----|
| iRule rejected on save | `HTTP_REQUEST` used without HTTP profile | Add `http` profile to the virtual server |
| /api goes to wrong pool | Case-sensitive URI match | Use `string tolower` as above |

## Lessons learned
<!-- TODO: e.g. iRule vs. LTM policy, performance cost of logging every request -->

## References
- [F5 iRules reference (clouddocs)](https://clouddocs.f5.com/api/irules/)
