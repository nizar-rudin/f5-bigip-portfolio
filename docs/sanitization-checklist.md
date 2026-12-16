# Sanitization checklist (before every commit)

This repository is **public**. Check every file and screenshot before pushing.

- [ ] **Passwords**: no admin/root passwords, no `encrypted` password hashes from `bigip.conf`
- [ ] **License**: no registration key, base key, or dossier
- [ ] **Private keys**: never commit `.key` files; certificates should be self-signed lab certs only
- [ ] **IP addresses**: replace real or work IPs with lab ranges (10.x, 192.168.x) or documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24)
- [ ] **Hostnames and domains**: no company names; use `example.com` / `lab.local`
- [ ] **Screenshots**: crop or blur serial numbers, license info, real IPs, usernames
- [ ] **Backup files**: never commit `.ucs`, `.qkview`, or full `bigip.conf` exports
- [ ] **Work data**: nothing copied from an employer or customer environment
