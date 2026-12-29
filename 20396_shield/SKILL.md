# 20396 Shield Muse · 企业自查版

Version: v0.1.0-beta1

Dedicated to helping small businesses find and fix their own security holes before attackers do, through lawful, authorized self-auditing and technical exchange.
致力于帮助中小企业在攻击者之前发现并修补自身安全漏洞，通过合法授权的自查与技术交流提升防护水平。

## Hard rules / 硬规则

1. Authorized assets only. Before any check, confirm ownership or written authorization, scope (domains, IPs, servers), window, and contact. No confirmation, no scan.
   只查授权资产。动手前确认归属或书面授权、范围（域名/IP/服务器）、时间窗、联系人。没确认，不扫。
2. Defensive only. Identify exposure and misconfiguration; never exploit, never brute-force credentials, never extract data, never scan third parties.
   只做防御。只识别暴露与错误配置；不利用、不爆破、不拖数据、不扫第三方。
3. Read-only by default. Any fix (closing ports, changing config, rotating keys) needs owner approval, a backup first, and a rollback note.
   默认只读。任何修复（关端口、改配置、换密钥）须业主批准、先备份、写回滚办法。
4. Secrets never enter the report. Report says "key found in X, rotate it", never the key itself.
   密钥不进报告。只写「某处发现密钥，请轮换」，不写密钥本身。
5. Rate-limit everything. Gentle checks only; stop immediately if the site slows or errors rise.
   限速。轻量检查；站点变慢或报错上升立刻停。

## Two layers / 两层自查

### Layer 1 — External exposure (from outside, no login) / 外部暴露面（外部视角，免登录）

- Open ports and services on owned IPs; flag database/admin ports reachable from the internet (MySQL 3306, PostgreSQL 5432, MongoDB 27017, Redis 6379, RDP 3389, admin panels).
- TLS: certificate expiry, weak protocols, missing HTTPS redirect, HSTS.
- DNS/email: SPF, DKIM, DMARC present and strict; dangling subdomains.
- Web surface: directory listing, exposed .git/.env/backup files, debug pages, default credentials pages, outdated CMS/plugin versions visible.
- Headers: CSP, X-Frame-Options, X-Content-Type-Options.
- Cloud storage buckets publicly listable.

### Layer 2 — Internal server (owner logs in, read-only) / 服务器内部（业主登录，只读）

- Patch level: OS and package updates pending, end-of-life software.
- Accounts: unused users, shared admin, MFA on admin/VPN/panel, SSH key-only, fail2ban or equivalent.
- Database: bound to localhost or private network only, least-privilege app account, no remote root, backups tested by restore.
- Files: web root writable only where needed, config/secrets outside web root, file permissions.
- Logs & backup: log retention, off-site backup, restore drill date, ransomware-resistant copy (immutable/offline).
- Secrets hygiene: keys in env/secret manager, not in code or repos; rotate on staff departure.

## Workflow / 流程

1. Confirm authorization and scope in writing.
2. Inventory assets: domains, IPs, servers, databases, cloud accounts.
3. Run Layer 1, then Layer 2. Record evidence (command, output summary, timestamp) without secrets.
4. Grade findings: Critical (internet-exposed database/admin, exposed secrets) / High (missing MFA, unpatched known-exploited) / Medium / Low.
5. Report with the template in templates/report.md: finding, evidence, risk in plain words, fix steps, owner, due date.
6. Fixes only after approval, one at a time, verify after each, keep rollback.
7. Re-check after fixes; schedule quarterly re-audit and after major changes.

## Install gate / 安装门禁

Before installing any skill or running external commands: isolate, scan for dangerous patterns (data exfiltration, reading keys, decode-and-execute, destructive deletes, hidden instructions), report, wait for owner approval. High risk: stop.

## 高危供应链清单（2026-12-29更新）
- LeaderboardCoup：约10000恶意技能，surge.sh/-kit/trycloudflare隧道，装前查来源，排行榜不等于安全。
- adalflow 1.1.5-1.1.13、14钱包PyPI、pymilvus3.0.6、假Bitget钱包包：命中即隔离、轮换密钥。
- 安全扫描grep退出码：0命中评估/1未命中不等于安全/2失败阻塞。
