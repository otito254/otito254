# otito254

Design direction: taken from the portfolio's DESIGN.md (terminal-status palette, ENERGY 2 / RHYTHM 2 / MOTION 1; evidence first, no marketing layer). See the design system at otito254/otito254cyber.

Authorized offensive-security lab portfolio: documented Hack The Box practice, writeups, proof-of-concept code, and stakeholder reports. Lab ranges only.

## Status

| | |
|---|---|
| Operator | ktito254 |
| Machines documented | 05 |
| User + root proofs | 10 |
| CTF arena (Try Out 1434) | 11 / 38 scenarios · 8,925 points · rank 483 |
| Scope | Authorized lab ranges only |

## Featured case studies

Each case study pairs a technical writeup with a proof of concept and a stakeholder-style report. Credentials and flags are redacted in public copies.

### Cap — Easy Linux
Unauthenticated packet-capture download leaked clear-text FTP credentials, which worked on SSH; a Linux capability on Python turned a user shell into root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/cap-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/cap-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/cap-assessment-report.md)

### DoubleTake — Easy Linux
musl/OpenSSH authentication bypass to a container shell; saved browser credentials opened SSH as another user; a Docker archive decompression flaw became host-root execution. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-assessment-report.md)

### DutyBound — Medium Linux
Forged boarding-pass string carried SQL injection into a sales audit insert; a privileged PostgreSQL role, shared X11 desktop, and a root service evaluating a writable CSV reached host root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-assessment-report.md)

### Layover — Medium Linux
Open passenger Wi-Fi leaked a portal login; Craft CMS behavior injection gave a shell; a stored secret unlocked SSH; a root CUPS daemon provided final escalation. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/layover-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/layover-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/layover-assessment-report.md)

### Stream — Medium Linux
Exposed Spring Boot heapdump revealed analytics credentials; an AIDX parser with external entities read local files; a reused Kafka credential opened SSH; a root timer executing a writable formatter completed the chain. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/stream-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/stream-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/stream-assessment-report.md)

### CTF Try Out 1434 — Jeopardy arena
VHDL backdoors, Gerber layer inspection, classical ciphers, per-character service oracles, and UART boot-log decoding with Logic 2 automation. Solo team, 11 of 38 flags. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-report.md)

## How I work

1. **Reconnaissance:** Verify reachability, enumerate services, map the surface before touching anything.
2. **Foothold:** Use only validated weaknesses; document exact evidence of access.
3. **Escalation:** Check permissions, capabilities, and configuration before reaching for exploits.
4. **Reporting:** Translate findings into business impact with prioritized remediation and detection ideas.
5. **Proof of concept:** Reproduce the chain in a script so findings are verifiable.
6. **Scope discipline:** Authorized ranges only. No destructive actions. No credential handling outside the lab.

## Toolkit

Nmap · Wireshark / tshark · cURL · Paramiko · Linux capabilities · Nikto / ffuf · OpenVPN · Python PoC · Bash · Markdown reporting · MITRE ATT&CK

## Rules

- Authorized lab ranges only. No production or third-party systems.
- No secrets, flags, or personal data in public files.
- Every claim is backed by recorded command output.

## Portfolio

Full static portfolio: [otito254/otito254cyber](https://github.com/otito254/otito254cyber) — landing page, case studies, design system, and marketing copy.

---

Public writeups are treated as hypotheses, not evidence. This is a reproducible record of how I work, not a list of boxes.
