# LTM: Local Traffic Manager labs

| # | Lab | What it shows |
|---|-----|---------------|
| 01 | [Basic load balancing](01-basic-load-balancing/) | Building a virtual server, pool, and HTTP health monitor |
| 02 | [Session persistence](02-persistence/) | Keeping a client on the same server with cookie and source-address persistence |
| 03 | [SSL offload](03-ssl-offload/) | Terminating HTTPS on BIG-IP and redirecting HTTP to HTTPS |
| 04 | [iRules basics](04-irules-basics/) | Routing traffic by URI and inserting headers with iRules |

## Shared lab topology

```mermaid
flowchart LR
    C[Client<br/>10.1.10.50] --- EXT((external VLAN<br/>10.1.10.0/24))
    EXT --- BIG[BIG-IP VE<br/>self 10.1.10.5 / 10.1.20.5]
    BIG --- INT((internal VLAN<br/>10.1.20.0/24))
    INT --- S1[web1 10.1.20.11]
    INT --- S2[web2 10.1.20.12]
    INT --- S3[web3 10.1.20.13]
```

> IPs above are placeholders. Replace them with your own lab addressing.
