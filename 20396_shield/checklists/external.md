# External exposure checklist / 外部暴露面清单

- [ ] Open ports inventoried; database/admin ports not internet-reachable
- [ ] TLS valid, not expiring <30 days, HTTPS redirect + HSTS
- [ ] SPF/DKIM/DMARC strict; no dangling subdomains
- [ ] No .git/.env/backup/debug exposed; no directory listing
- [ ] CMS/plugins current; no default-credential pages
- [ ] Security headers present; cloud buckets not public
