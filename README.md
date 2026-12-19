# Security research and advisories

Vulnerability research and coordinated-disclosure advisories by **Dilanka Kaushal Hewage (`r3vpwnx`)**,
Senior Red Team Operator.

- Site and full write-ups: https://r3vpwnx.space
- Every CVE with its NVD, OSV, VulnCheck and GitHub advisory links: https://r3vpwnx.space/mentions/
- Contact: dilankakaushalhewage@gmail.com

## At a glance

| | |
|---|---|
| CVEs credited | **50+** (full list in [CVES.md](CVES.md)) |
| Published GitHub Security Advisories | **27** (10 of them without a published CVE) |
| Long-form write-ups | **56** at https://r3vpwnx.space/research/ |
| Organizations | US Department of Health and Human Services (Head Start), NIST, DOE / Argonne National Laboratory (Advanced Photon Source), EleutherAI, rOpenSci, HoloViz, Comet ML |

Classes: code execution through unsafe deserialization (pickle, YAML, torch.load) and `eval`, OS command and
argument injection, SQL injection, broken access control and cross-tenant IDOR, sandbox escapes, path
traversal, DNS-rebinding authentication bypass, and memory safety.

Counts are verified against the CVE Program's API (published records that credit me) and the GitHub
Advisory Database; last checked 2026-12-19.

## Selected research

The findings I would point a reviewer to first. Every record is listed in [CVES.md](CVES.md).

| ID | Project | Vulnerability | CVSS 3.1 | Write-up |
|---|---|---|---|---|
| [GHSA-gj23-q73w-3hp4](https://github.com/HHS/Head-Start-TTADP/security/advisories/GHSA-gj23-q73w-3hp4) | Head Start TTADP (US HHS) | Low-privilege SQL injection giving full database read and write, plus cross-region IDOR | 8.8 | [write-up](https://r3vpwnx.space/research/head-start-ttadp-sqli-and-grant-authz/) |
| [CVE-2026-129855](https://www.cve.org/CVERecord?id=CVE-2026-129855) / [CVE-2026-129854](https://www.cve.org/CVERecord?id=CVE-2026-129854) | RedAmon | Unauthenticated root shell over the terminal WebSocket, plus cross-tenant control of agent sessions | 8.8 | [write-up](https://r3vpwnx.space/research/redamon-unauth-pty-and-session-bola/) |
| [CVE-2026-154724](https://www.cve.org/CVERecord?id=CVE-2026-154724) | Agentica | AI agent sandbox escape via a nested repository's `core.fsmonitor` | 8.8 | - |
| [GHSA-g4w3-ff5h-3c7q](https://github.com/sqlfluff/sqlfluff/security/advisories/GHSA-g4w3-ff5h-3c7q) | SQLFluff | Bypass of the `--library-path none` safety control to code execution | 8.4 | - |
| [CVE-2026-149833](https://www.cve.org/CVERecord?id=CVE-2026-149833) | gptme | AI agent shell auto-approval bypass via `${_@P}` prompt expansion | 7.5 | [write-up](https://r3vpwnx.space/research/gptme-shell-allowlist-prompt-expansion-bypass/) |
| [CVE-2026-151902](https://www.cve.org/CVERecord?id=CVE-2026-151902) | CountBot | Authentication bypass via DNS rebinding leading to RCE | 7.5 | - |
| [CVE-2026-144453](https://www.cve.org/CVERecord?id=CVE-2026-144453) | AgentCrew | SSRF and local file read via MCP schema `$ref` resolution | 6.5 | [write-up](https://r3vpwnx.space/research/agentcrew-mcp-schema-ref-ssrf-file-read/) |
| [CVE-2026-155367](https://www.cve.org/CVERecord?id=CVE-2026-155367) | EleutherAI lm-evaluation-harness | Code injection via the SCORE math grader | 7.8 | - |
| [GHSA-ppf5-4gw2-37j9](https://github.com/AdvancedPhotonSource/GSAS-II/security/advisories/GHSA-ppf5-4gw2-37j9) | GSAS-II (DOE / Argonne) | Code execution when opening a project file (.gpx) | 8.8 | [write-up](https://r3vpwnx.space/research/gsas-ii-gpx-pickle-rce/) |
| [CVE-2026-120833](https://www.cve.org/CVERecord?id=CVE-2026-120833) | labbench (NIST) | Code execution when reading a data file (pickle auto-dispatch) | 7.8 | [write-up](https://r3vpwnx.space/research/labbench-read-pickle-rce/) |
| [CVE-2026-134704](https://www.cve.org/CVERecord?id=CVE-2026-134704) | OpenShot Video Editor | Code execution when opening a legacy project file | 7.8 | [write-up](https://r3vpwnx.space/research/openshot-osp-pickle-rce/) |
| [CVE-2026-118692](https://www.cve.org/CVERecord?id=CVE-2026-118692) | CherryTree | OS command injection via the custom web link action | 7.0 | [write-up](https://r3vpwnx.space/research/cherrytree-weblink-cmdinjection/) |
| [CVE-2026-123095](https://www.cve.org/CVERecord?id=CVE-2026-123095) | mpv | Playlist entry injection via `ytdl_hook` newlines | 7.5 | [write-up](https://r3vpwnx.space/research/mpv-ytdl-playlist-injection/) |
| [CVE-2026-120252](https://www.cve.org/CVERecord?id=CVE-2026-120252) | imagecodecs | Stack buffer overflow in the lossless JPEG decoder | 5.5 | [write-up](https://r3vpwnx.space/research/imagecodecs-decoder-dos/) |

## Repository layout

Write-ups are published on https://r3vpwnx.space/research/. `templates/advisory-README.md` is the section
order every advisory follows (Summary, Details, PoC, Impact, Fix, Timeline, Credit). Proof-of-concept code
is minimal and non-destructive: it proves execution with a marker, never a harmful payload.

## Disclosure policy

Coordinated disclosure by default. Vendor first, a reasonable window, then public
write-up and (where applicable) a CVE via the CNA or MITRE. If a vendor disputes
or declines to fix, the write-up still represents their position fairly and links
any independent identifier (CVE) rather than editorializing.

## License

- Write-ups and prose: CC BY 4.0 (attribution).
- Code and proof-of-concept scripts: MIT.

See `LICENSE` (code) and the note above for prose. All content is for authorized
security testing and education only.
