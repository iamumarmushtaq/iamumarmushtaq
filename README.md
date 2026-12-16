<div align="center">

```text
██╗   ██╗███╗   ███╗ █████╗ ██████╗
██║   ██║████╗ ████║██╔══██╗██╔══██╗
██║   ██║██╔████╔██║███████║██████╔╝
██║   ██║██║╚██╔╝██║██╔══██║██╔══██╗
╚██████╔╝██║ ╚═╝ ██║██║  ██║██║  ██║
 ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝
```

<a href="https://github.com/iamumarmushtaq">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=39FF14&center=true&vCenter=true&width=620&lines=%3E+video+editor+%2B+AI+freak;%3E+yapcoder%3A+writes+code+between+renders;%3E+shipping+defensive+security+tools;%3E+30+repos.+0+dependencies.+344+tests." alt="video editor + AI freak, yapcoder, shipping defensive security tools" />
</a>

<br/>

![Python](https://img.shields.io/badge/python-3.10%2B-0d1117?style=for-the-badge&logo=python&logoColor=39FF14)
![Defensive Security](https://img.shields.io/badge/defensive-security-0d1117?style=for-the-badge&logo=letsencrypt&logoColor=39FF14)
![Dependencies](https://img.shields.io/badge/dependencies-0-0d1117?style=for-the-badge&logo=pypi&logoColor=39FF14)
![Tests](https://img.shields.io/badge/tests-344_passing-0d1117?style=for-the-badge&logo=githubactions&logoColor=39FF14)
![OpenSSF Scorecard](https://img.shields.io/badge/OpenSSF-Scorecard-0d1117?style=for-the-badge&logo=openssf&logoColor=39FF14)
![License](https://img.shields.io/badge/license-MIT-0d1117?style=for-the-badge&logo=opensourceinitiative&logoColor=39FF14)

</div>

```console
umar@yapcoder:~$ whoami
Umar Mushtaq. Video editor + AI freak. Punjab, Pakistan.

umar@yapcoder:~$ cat ~/.stack
python  ffmpeg  remotion  three.js  git  claude

umar@yapcoder:~$ ls ~/security-suite | wc -l
30

umar@yapcoder:~$ ./run-all-tests.sh
[ OK ] 30/30 tools   344 tests passed   0 dependencies

umar@yapcoder:~$ cat ~/security-suite/RULES.md
defensive only · offline first · your own files, logs and domains · no exploits
```

## `> ls ~/security-suite`

Small CLI tools for blue teams and open-source maintainers. Standard-library Python, one file each, tests and CI on every repo.

### `// new: AI-era & supply-chain`

| tool | what it does |
| :--- | :--- |
| [`leaked-key-fixer`](https://github.com/iamumarmushtaq/leaked-key-fixer) | Found a leaked key? Get the exact revoke link and a clean-up plan, history included |
| [`attack-checker`](https://github.com/iamumarmushtaq/attack-checker) | Were you hit by the 2025 npm attacks (chalk/debug, Shai-Hulud)? Checks lockfiles and leftovers |
| [`slopsquat-guard`](https://github.com/iamumarmushtaq/slopsquat-guard) | Catch fake packages an AI made up before you install them |
| [`hidden-prompt-scanner`](https://github.com/iamumarmushtaq/hidden-prompt-scanner) | Hidden text and invisible characters in AI agent instruction files |
| [`cert-lifetime-readiness`](https://github.com/iamumarmushtaq/cert-lifetime-readiness) | Will your TLS certs survive the 200, 100 and 47 day limits coming from 2026? |

### `// heavy hitters`

| tool | what it does |
| :--- | :--- |
| [`repo-hygiene-scanner`](https://github.com/iamumarmushtaq/repo-hygiene-scanner) | Grade a repo A to F for leaked secrets, risky workflows and missing files, with SARIF |
| [`osv-dependency-auditor`](https://github.com/iamumarmushtaq/osv-dependency-auditor) | Known vulns in pinned Python, npm and Go deps via OSV, online or fully offline |
| [`file-integrity-monitor`](https://github.com/iamumarmushtaq/file-integrity-monitor) | HMAC-signed baseline of a folder; catch added, changed and permission-flipped files |
| [`auth-log-anomaly-detector`](https://github.com/iamumarmushtaq/auth-log-anomaly-detector) | Brute force, password spraying, odd-hour logins and sudo misuse in auth and web logs |
| [`pwned-password-checker`](https://github.com/iamumarmushtaq/pwned-password-checker) | Check passwords against Have I Been Pwned with k-anonymity, never sending them |

### `// crypto, auth & web`

| tool | what it does |
| :--- | :--- |
| [`sha256-release-verifier`](https://github.com/iamumarmushtaq/sha256-release-verifier) | Verify downloads against SHA-256 digests and `SHA256SUMS` files |
| [`password-entropy-cli`](https://github.com/iamumarmushtaq/password-entropy-cli) | Entropy, crack time and pattern checks for password policies |
| [`http-header-auditor`](https://github.com/iamumarmushtaq/http-header-auditor) | Grade CSP, HSTS, clickjacking and cookie headers from A to F |
| [`tls-cert-expiry-checker`](https://github.com/iamumarmushtaq/tls-cert-expiry-checker) | Expiry countdown, SANs and hostname match for local certificates |
| [`csp-policy-builder`](https://github.com/iamumarmushtaq/csp-policy-builder) | Build a Content-Security-Policy from safe presets, for nginx, Apache or meta |
| [`jwt-claims-offline-decoder`](https://github.com/iamumarmushtaq/jwt-claims-offline-decoder) | Decode JWTs offline and flag `alg:none`, expiry and risky claims |
| [`dns-spf-dmarc-inspector`](https://github.com/iamumarmushtaq/dns-spf-dmarc-inspector) | Grade SPF, DKIM and DMARC records, lookup limits and key sizes |

### `// logs & host hygiene`

| tool | what it does |
| :--- | :--- |
| [`nginx-failed-login-parser`](https://github.com/iamumarmushtaq/nginx-failed-login-parser) | Failed logins and brute-force bursts in Nginx access logs |
| [`ssh-auth-log-summary`](https://github.com/iamumarmushtaq/ssh-auth-log-summary) | SSH brute force, fail-then-success and root logins from `auth.log` |
| [`cron-schedule-auditor`](https://github.com/iamumarmushtaq/cron-schedule-auditor) | Crontab in plain English, plus risky paths and `curl \| sh` jobs |
| [`ports-bind-localhost-checker`](https://github.com/iamumarmushtaq/ports-bind-localhost-checker) | Databases and dev servers listening on `0.0.0.0` instead of localhost |

### `// secrets & repo hygiene`

| tool | what it does |
| :--- | :--- |
| [`env-secret-leak-checker`](https://github.com/iamumarmushtaq/env-secret-leak-checker) | Leaked keys and tokens in a project, every value masked |
| [`gitignore-safety-linter`](https://github.com/iamumarmushtaq/gitignore-safety-linter) | Prove `.gitignore` really hides `.env`, keys and state files |
| [`markdown-dead-link-checker`](https://github.com/iamumarmushtaq/markdown-dead-link-checker) | Broken links, anchors and images in your docs, offline |
| [`security-md-template-generator`](https://github.com/iamumarmushtaq/security-md-template-generator) | Write a `SECURITY.md` in one command, or lint the one you have |

### `// supply chain & forensics`

| tool | what it does |
| :--- | :--- |
| [`sbom-json-diff-viewer`](https://github.com/iamumarmushtaq/sbom-json-diff-viewer) | Diff CycloneDX or SPDX SBOMs: bumps, downgrades, license changes |
| [`dependency-pinning-checker`](https://github.com/iamumarmushtaq/dependency-pinning-checker) | Unpinned packages, `:latest` images and mutable Actions refs |
| [`github-actions-permission-audit`](https://github.com/iamumarmushtaq/github-actions-permission-audit) | Over-privileged tokens, pwn requests and script injection, with SARIF |
| [`base64-hex-safe-inspector`](https://github.com/iamumarmushtaq/base64-hex-safe-inspector) | See what is inside a Base64 or hex blob without running it |
| [`file-magic-bytes-checker`](https://github.com/iamumarmushtaq/file-magic-bytes-checker) | Catch an `.exe` pretending to be a `.pdf` by its magic bytes |

## `> cat ~/socials`

<a href="https://instagram.com/iumarmushtaq"><img src="https://img.shields.io/badge/instagram-iumarmushtaq-0d1117?style=for-the-badge&logo=instagram&logoColor=39FF14" alt="Instagram" /></a>
<a href="https://www.tiktok.com/@iumarmushtaq"><img src="https://img.shields.io/badge/tiktok-iumarmushtaq-0d1117?style=for-the-badge&logo=tiktok&logoColor=39FF14" alt="TikTok" /></a>
<a href="https://x.com/iumarmushtaq"><img src="https://img.shields.io/badge/x-iumarmushtaq-0d1117?style=for-the-badge&logo=x&logoColor=39FF14" alt="X" /></a>

<div align="center">

<img src="https://komarev.com/ghpvc/?username=iamumarmushtaq&style=for-the-badge&color=39FF14&label=PROFILE+VIEWS" alt="profile views" />

<sub>Every tool is defensive and works on your own files, logs and domains.</sub>

</div>
