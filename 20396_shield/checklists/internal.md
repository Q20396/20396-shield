# Internal server checklist / 服务器内部清单

- [ ] OS/packages patched; no end-of-life software
- [ ] MFA on admin/VPN/panel; SSH key-only; unused accounts removed
- [ ] Database private-only, least-privilege app account, no remote root
- [ ] Secrets outside web root and repos; rotation on staff departure
- [ ] Backups off-site + immutable/offline copy; restore drill dated
- [ ] Logs retained and reviewed; alerts on admin login
