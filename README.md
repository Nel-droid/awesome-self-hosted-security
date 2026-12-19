# Awesome Self-Hosted Security [![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@main/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of tools, resources, CVEs, wordlists, and reading for researching
> and hardening self-hosted applications — the kind that run on a homelab VPS or
> behind a VPN in a small shop.

Self-hosted is where the interesting bugs live. The apps are often small Go /
Node / Python / PHP projects run by one or two people, deployed on a cheap
server, and relied on by teams who assume "self-hosted = safe." They're also
where researchers get their first CVEs: the code is readable, the attack surface
is bounded, and the maintainers respond fast.

This list exists because the usual "awesome" lists are either for red-team
offensive tooling at the OS level, or blue-team enterprise products. There is a
gap in between — the self-hosted web app — and that gap is where a lot of real
work happens.

Maintained by **[Eldor Nabijonov](https://nel-droid.github.io/Resume/)**.
Contributions welcome via [pull requests](CONTRIBUTING.md).

---

## Contents

- [Scanning & recon](#scanning--recon)
- [Vulnerability research tooling](#vulnerability-research-tooling)
- [Wordlists & payloads](#wordlists--payloads)
- [Common targets](#common-targets)
- [Notable CVEs in self-hosted software](#notable-cves-in-self-hosted-software)
- [Reading](#reading)
- [Writeups & reports](#writeups--reports)
- [Disclosure platforms](#disclosure-platforms)
- [Hardening for operators](#hardening-for-operators)
- [Related awesome lists](#related-awesome-lists)
- [Contributing](#contributing)
- [License](#license)

---

## Scanning & recon

- [nuclei](https://github.com/projectdiscovery/nuclei) — YAML-templated vulnerability
  scanner. The templates repo is the de-facto index of known CVEs in self-hosted
  apps.
- [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) — the
  official template library. Browse by CVE, CWE, tag, or author.
- [httpx](https://github.com/projectdiscovery/httpx) — fast multi-purpose HTTP
  toolkit. Essential for enumerating paths against a self-hosted target.
- [katana](https://github.com/projectdiscovery/katana) — next-generation crawling
  framework with support for JS parsing.
- [ffuf](https://github.com/ffuf/ffuf) — Go-based web fuzzer. Content discovery,
  parameter mining, auth brute-force (where legal).
- [feroxbuster](https://github.com/epi052/feroxbuster) — Rust-based recursive
  directory discovery.
- [waybackurls](https://github.com/tomnomnom/waybackurls) — pull every known URL
  for a domain from the Wayback Machine. Useful on apps that have shipped docs
  historically.
- [subfinder](https://github.com/projectdiscovery/subfinder) — passive subdomain
  discovery. Finds the staging and dev instances where the auth is weakest.
- [gau](https://github.com/lc/gau) — Get All URLs. Pulls from AlienVault, Wayback,
  Common Crawl.

## Vulnerability research tooling

- [Burp Suite Community](https://portswigger.net/burp/communitydownload) — still
  the baseline. Most self-hosted CVEs are first reproduced here.
- [Caido](https://caido.io) — a modern web proxy. Lighter than Burp, written
  for the vuln-researcher workflow.
- [semgrep](https://semgrep.dev) — code-level static analysis. Finding the same
  bug class across every project in a language is often a semgrep rule.
- [codeql](https://codeql.github.com) — heavier static analysis. GitHub ships
  curated query packs for most mainstream languages.
- [trufflehog](https://github.com/trufflesecurity/trufflehog) — find leaked
  secrets in git history. Routinely finds API keys committed and reverted.
- [gitleaks](https://github.com/gitleaks/gitleaks) — same category, different
  trade-offs. Faster on small repos.
- [sqlmap](https://github.com/sqlmapproject/sqlmap) — still the SQLi answer when
  the target isn't obviously sanitised.
- [jwt_tool](https://github.com/ticarpi/jwt_tool) — JWT signing-method confusion,
  key disclosure, stale-claim exploitation (the bug class behind
  [CVE-2026-71206](https://www.cve.org/CVERecord?id=CVE-2026-71206)).
- [paramspider](https://github.com/devanshbatham/ParamSpider) — parameter
  discovery across a target's historical URLs.

## Wordlists & payloads

- [SecLists](https://github.com/danielmiessler/SecLists) — the superset. Start
  here for anything you don't already have.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) —
  curated payloads by vulnerability class with brief context. Great for a
  researcher trying to remember the exact tcpdump shape of an XXE.
- [Assetnote wordlists](https://wordlists.assetnote.io) — tech-specific wordlists
  derived from real recon data. Smaller than SecLists, higher signal.
- [FUZZING](https://github.com/rezaduty/FUZZING) — specialised wordlists for
  parameter and endpoint discovery.
- [commonspeak2-wordlists](https://github.com/assetnote/commonspeak2-wordlists) —
  wordlists built from BigQuery public datasets. Extremely current.

## Common targets

Apps where self-hosted is the dominant deployment. Known to be worth looking at
from both a researcher and defender angle:

- Bookmark / knowledge managers — [Shiori](https://github.com/go-shiori/shiori),
  [Wallabag](https://github.com/wallabag/wallabag),
  [LinkAce](https://github.com/Kovah/LinkAce),
  [Linkding](https://github.com/sissbruecker/linkding),
  [BookLore](https://github.com/adityachandelgit/BookLore).
- Monitoring & scraping —
  [changedetection.io](https://github.com/dgtlmoon/changedetection.io),
  [Uptime Kuma](https://github.com/louislam/uptime-kuma).
- Project / kanban —
  [Planka](https://github.com/plankanban/planka),
  [Vikunja](https://github.com/go-vikunja/vikunja),
  [Focalboard](https://github.com/mattermost/focalboard).
- Dashboards & admin —
  [Grafana](https://github.com/grafana/grafana),
  [Pi-hole](https://github.com/pi-hole/pi-hole).
- CI / scheduler / orchestration —
  [Rundeck](https://github.com/rundeck/rundeck),
  [Prefect Server](https://github.com/PrefectHQ/prefect).
- Notes & collab —
  [Plainpad](https://github.com/felipelima123/plainpad),
  [Joplin Server](https://github.com/laurent22/joplin),
  [Trilium](https://github.com/zadam/trilium).
- Event / booking —
  [Hi.Events](https://github.com/HiEventsDev/hi.events),
  [Cal.com](https://github.com/calcom/cal.com),
  [AliasVault](https://github.com/lanedirt/AliasVault).
- File / media —
  [Nextcloud](https://github.com/nextcloud/server),
  [Jellyfin](https://github.com/jellyfin/jellyfin).

## Notable CVEs in self-hosted software

A sample of real CVEs in the targets above. Pattern-match on these when you look
at the next similar app — the same mistakes get made.

- [CVE-2026-105835](https://www.cve.org/CVERecord?id=CVE-2026-105835) — Planka
  TOTP brute-force (MFA bypass within validity window).
- [CVE-2026-71206](https://www.cve.org/CVERecord?id=CVE-2026-71206) — Shiori JWT
  payload trusted without DB re-validation ·
  [full writeup](https://github.com/Nel-droid/writeups/blob/main/advisories/shiori-cve-2026-71206.md).
- [CVE-2026-106056](https://www.cve.org/CVERecord?id=CVE-2026-106056) — Rundeck
  OS command injection on Windows nodes via unsanitised job options.
- [CVE-2026-105834](https://www.cve.org/CVERecord?id=CVE-2026-105834) — Rundeck
  path traversal via `resources.source.N.config.file`.
- [CVE-2026-72585](https://www.cve.org/CVERecord?id=CVE-2026-72585) — Grafana
  Editor role deletes protected contact points (incomplete fix for
  CVE-2026-21724).
- [CVE-2026-71203](https://www.cve.org/CVERecord?id=CVE-2026-71203) —
  changedetection.io unauthenticated OpenAPI schema disclosure.
- [CVE-2026-71204](https://www.cve.org/CVERecord?id=CVE-2026-71204) —
  changedetection.io settings blind-merge disables API auth entirely.
- [CVE-2026-71205](https://www.cve.org/CVERecord?id=CVE-2026-71205) —
  changedetection.io login endpoint lacks rate limiting.
- [CVE-2026-73529](https://www.cve.org/CVERecord?id=CVE-2026-73529) — Plainpad
  login endpoint lacks rate limiting.
- [CVE-2026-73525](https://www.cve.org/CVERecord?id=CVE-2026-73525) — Hi.Events
  formula injection in organiser spreadsheet exports.
- [CVE-2026-73528](https://www.cve.org/CVERecord?id=CVE-2026-73528) — BookLore
  missing `@CheckBookAccess` on six `bookId` endpoints.

## Reading

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — the
  single best free course on web vulnerabilities. Every self-hosted bug worth
  finding is adjacent to something covered here.
- [OWASP Top 10](https://owasp.org/Top10/) — still the right starting map of
  the territory.
- [HackTricks](https://book.hacktricks.xyz) — reference encyclopedia. Good for
  "I remember there was a trick with PostgreSQL array operators."
- [The Cybersecurity Canon](https://cybersecuritycanon.com/books/) — curated
  long-form reading, including *The Web Application Hacker's Handbook* and *The
  Tangled Web*.
- [IppSec videos](https://www.youtube.com/@ippsec) — HTB walkthroughs. Pattern
  recognition for exploitation.

## Writeups & reports

- [Project Zero](https://googleprojectzero.blogspot.com) — the standard-setter
  for writeups.
- [Trail of Bits blog](https://blog.trailofbits.com) — long-form, thorough.
- [PortSwigger Research](https://portswigger.net/research) — James Kettle's
  team. Reads like design patterns for how web auth can go wrong.
- [GitHub Security Lab blog](https://github.blog/security/) — plenty of writeups
  on self-hosted open-source bugs.
- [r/netsec](https://www.reddit.com/r/netsec/) — aggregator. Where good writeups
  get amplified.

## Disclosure platforms

- [VulnCheck](https://vulncheck.com) — CNA that will coordinate disclosure for
  self-hosted open-source software.
- [TuranSec](https://turansec.com) — regional CNA.
- [HackerOne](https://hackerone.com) — most programs are for commercial SaaS,
  but a few open-source projects have scope here.
- [Open Bug Bounty](https://www.openbugbounty.org) — free coordinated disclosure
  for web vulnerabilities.
- [huntr](https://huntr.com) — specifically for open-source maintainers.

## Hardening for operators

If you run self-hosted apps and want the researcher's-eye-view of how to not
get caught by the next CVE:

- Put every self-hosted service behind a WireGuard VPN, Tailscale, or
  [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/).
- Treat "self-hosted = less scrutiny" as the risk it is, not a safety
  property. Every app in this list has shipped a critical vulnerability at
  some point.
- Set reverse-proxy-level rate limits ([Caddy](https://caddyserver.com),
  [Traefik](https://traefik.io)) — nearly every app that rate-limits per-IP
  can be bypassed, and nearly none rate-limit per-session.
- Patch cadence: subscribe to the GitHub releases of every self-hosted app
  you run. There is no notification system for CVEs that beats this.
- Keep an SBOM. [Syft](https://github.com/anchore/syft) +
  [Grype](https://github.com/anchore/grype) will tell you when a transitive
  dependency ships a CVE.

## Related awesome lists

- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted)
  — the superset of self-hosted software.
- [awesome-web-security](https://github.com/qazbnm456/awesome-web-security) —
  web security broadly.
- [awesome-ctf](https://github.com/apsdehal/awesome-ctf) — CTF resources, many
  of which translate to self-hosted vuln research.
- [awesome-pentest](https://github.com/enaqx/awesome-pentest) — general
  pentesting resources.

## Contributing

PRs are welcome. The inclusion bar is:

- The item is actively maintained (commit in the last ~12 months).
- It is specifically useful for self-hosted web security research or operation,
  not general-purpose offensive tooling.
- Links use HTTPS and point to canonical repositories, not mirrors.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full checklist.

## License

[CC0](LICENSE). Public domain.
