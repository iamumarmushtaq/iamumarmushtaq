# Umar Mushtaq (`@iamumarmushtaq`)

Building lightweight, offline-first **defensive security CLIs** and **open-source hygiene tools** in standard-library Python.

<p align="left">
  <img src="https://shields.io" alt="Python 3.10+" />
  <img src="https://shields.io" alt="Defensive Security" />
  <img src="https://shields.io" alt="OpenSSF Scorecard" />
  <img src="https://shields.io" alt="MIT License" />
</p>

<p align="left">
  <img height="150" src="https://vercel.app" alt="GitHub Stats" />
  <img height="150" src="https://vercel.app" alt="Top Languages" />
</p>

---

## Defensive Security Suite

### Crypto, Auth & Headers

| Repo | What it does |
| :--- | :--- |
| [`hashveil`](https://github.com) | Verifies local files against SHA-256 digests and checksum files |
| [`keypulse`](https://github.com) | Measures password entropy bits, character pools, and offline crack time |
| [`headerfang`](https://github.com) | Grades saved HTTP response headers or owned URLs for CSP, HSTS, and frame rules |
| [`certdusk`](https://github.com) | Reads local PEM certificates for subject, issuer, SANs, and expiry countdown |
| [`dmarcforge`](https://github.com) | Audits SPF, DKIM selector, and DMARC syntax from TXT record fixtures |
| [`cspanvil`](https://github.com) | Generates preset `Content-Security-Policy` headers with directive notes |
| [`tokenprism`](https://github.com) | Decodes JWT headers and claims offline with algorithm and expiry warnings |

### Logs, Secrets & Host Hygiene

| Repo | What it does |
| :--- | :--- |
| [`nginxsentry`](https://github.com) | Flags top IPs, status spikes, and 401/403 bursts in local Nginx logs |
| [`bastionlog`](https://github.com) | Summarizes failed OpenSSH logins by user, source IP, and hour bucket |
| [`envghost`](https://github.com) | Scans local folders for high-entropy secrets and masks matched values |
| [`ignoreward`](https://github.com) | Checks `.gitignore` files for missing key, `.env`, and cache rules |
| [`cronwarden`](https://github.com) | Explains crontab schedules and flags relative or world-writable paths |
| [`loopbind`](https://github.com) | Spots listeners bound to `0.0.0.0` or `::` in `ss` / `netstat` output |

### Supply Chain, Binary & Repo Standards

| Repo | What it does |
| :--- | :--- |
| [`sbomdrift`](https://github.com) | Diffs CycloneDX or SPDX JSON files for added, removed, and bumped packages |
| [`pinlock`](https://github.com) | Finds unpinned ranges, floating tags, and git branches in dependency files |
| [`permwatch`](https://github.com) | Audits GitHub Actions workflows for missing `permissions:` or `write-all` |
| [`byteprism`](https://github.com) | Inspects Base64 and hex snippets for printable ASCII, length, and entropy |
| [`magictrace`](https://github.com) | Compares file magic bytes against filename extensions |
| [`linkhollow`](https://github.com) | Catches broken relative links, missing anchors, and unused local images |
| [`policyseed`](https://github.com) | Generates a tailored `SECURITY.md` disclosure policy ready to commit |

---

<sub>Initial project scaffolds built with AI assistance; tested and maintained locally.</sub>
