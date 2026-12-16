# F5 BIG-IP Hands-on Lab Portfolio

Hands-on lab projects I built to practice and demonstrate **F5 BIG-IP** skills: LTM, GTM (DNS), ASM (Advanced WAF), and APM.
Every lab follows the same structure: objective, topology, configuration (tmsh and GUI), verification, troubleshooting, and lessons learned.

> All IP addresses, hostnames, and certificates in this repository are lab values or documentation ranges (RFC 5737).
> No production configuration, credentials, or license keys are published.

## Skills demonstrated

| Area | Topics |
|------|--------|
| Traffic management (LTM) | Virtual servers, pools, health monitors, load-balancing methods, persistence, SSL offload, iRules |
| Global traffic (GTM / BIG-IP DNS) | Wide IPs, data centers, GSLB methods, DNS listeners *(coming soon)* |
| Application security (ASM / Advanced WAF) | Security policies, attack signatures, learning mode, violations *(coming soon)* |
| Access (APM) | Access policies, authentication, SSO, VPN / web access *(coming soon)* |
| Tools | tmsh, Configuration Utility (GUI), tcpdump, curl, Linux |

## Lab index

### LTM: Local Traffic Manager

| # | Lab | Topics | Status |
|---|-----|--------|--------|
| 01 | [Basic load balancing](LTM/01-basic-load-balancing/) | Virtual server, pool, HTTP monitor, round robin | 🚧 In progress |
| 02 | [Session persistence](LTM/02-persistence/) | Cookie persistence, source address affinity | 🚧 In progress |
| 03 | [SSL offload](LTM/03-ssl-offload/) | Client SSL profile, certificate, HTTP to HTTPS redirect | 🚧 In progress |
| 04 | [iRules basics](LTM/04-irules-basics/) | HTTP_REQUEST, URI-based pool selection, header insert | 🚧 In progress |

### GTM, ASM, APM

| Module | Status |
|--------|--------|
| [GTM / BIG-IP DNS](GTM/) | ⏳ Coming soon |
| [ASM / Advanced WAF](ASM/) | ⏳ Coming soon |
| [APM](APM/) | ⏳ Coming soon |

## Lab environment

| Component | Details |
|-----------|---------|
| BIG-IP | BIG-IP VE `<version>` *(fill in)* |
| Hypervisor | `<VMware Workstation / EVE-NG / GNS3 / ...>` *(fill in)* |
| Backend servers | `<e.g. Ubuntu + nginx>` *(fill in)* |
| Client | `<e.g. Windows / Linux with curl>` *(fill in)* |

## Repository structure

```
.
├── README.md                     # This page
├── docs/
│   ├── lab-template.md           # Template used for every lab
│   └── sanitization-checklist.md # What to remove before publishing
├── LTM/                          # Local Traffic Manager labs
├── GTM/                          # BIG-IP DNS labs (coming soon)
├── ASM/                          # Advanced WAF labs (coming soon)
└── APM/                          # Access Policy Manager labs (coming soon)
```

## About me

Network / security engineer focused on application delivery and security.
- LinkedIn: `<your LinkedIn URL>`
- Certifications: `<e.g. F5 101 (in progress)>`
