# otito254

Authorized offensive-security lab portfolio: documented Hack The Box practice, writeups, proof-of-concept code, and stakeholder reports. Lab ranges only.

## Status

| | |
|---|---|
| Operator | ktito254 |
| Machines documented | 19 |
| User + root proofs | 38 |
| CTF arena (Try Out 1434) | 38 / 38 scenarios · 35,825 points · rank 1 |
| HTB Fortress (Akerva) | 8 / 8 flags · separate track |
| HTB web challenges (XO XO Exploit, Dark Embargo) | 2 / 2 flags · separate track |
| HTB reversing challenge (SpookyPass) | 1 / 1 flag · separate track |
| HTB pwn challenge (True Length) | 1 / 1 flag · separate track |
| HTB hardware challenge (GroundControl) | n/a / 1 flag · separate track |
| HTB misc challenge (Phosphor Ghost) | n/a / 1 flag · separate track |
| Scope | Authorized lab ranges only |

## Featured case studies

Each case study pairs a technical writeup with a proof of concept; many also include a stakeholder-style report. Credentials and flags are redacted in public copies.

### Akerva: Fortress, eight flags

An eight-flag fortress fell to configuration rather than to an exploit. A flag sat in an HTML comment, SNMP answered on the default community with the process table, a script refused a GET but returned its own source to a POST, and that source documented a backup job whose archive name is a UTC timestamp and whose file downloads even when the directory listing does not. The archived application source carried the account password as a plaintext hash argument. With the account, an unvalidated file-read endpoint returned anything readable, and the exposed Werkzeug debug console accepted a PIN rebuilt from machine values the application itself disclosed. Root came from sudo 1.8.21p2 and CVE-2019-18634, and the last secret was base64 followed by a Vigenere cipher. This track is kept separate from the machine portfolio: a Fortress is not a machine and its eight flags are not user and root pairs, so the machine and flag counters above do not include it. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/akerva-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/akerva-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/akerva-assessment-report.md) · [runbook](https://github.com/otito254/otito254cyber/tree/main/docs/akerva-runbook.md)

### Scaffold: Medium Windows

A deployment monitor on a domain controller stored an XML settings document from an unauthenticated caller and parsed it with a live resolver, so a settings row became a file read as the monitoring service account. The file it read was the deployment share's own control configuration, which kept a live password in plaintext beside a decoy one character away and reused it on a helpdesk account. That account reached a group holding a write right scoped to the `groupType` attribute, which turned a self-membership ACE on and a quarantine deny right off, and DCOM carried the shell that WinRM refused. The share's code-signing bundles cracked to a developer, a certificate template that accepts an enrollee-supplied subject minted a packaging identity from a machine account, and a forged installer retargeted to the product the estate was waiting for was uploaded, approved, and installed by the deployment service as SYSTEM. The gate that stopped the first attempt was not a control but the service's own version comparison, which the writeup records as a property of the pipeline rather than of one host. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/scaffold-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/scaffold-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/scaffold-assessment-report.md)

### Autopilot: Insane Windows

A mail appliance fronted the directory. Its file layer let an ordinary signed in user register a storage backend, and the synchronization import dialed the address it was given, which reached the appliance's own cache. A mock peer answered the import, the object landed in the user's tree, and a WebDAV upload served through the poisoned route executed as the file service account. That account could read the appliance's configuration API, where the Postfix setting that names the helper program directory was accepted, and the next configuration commit ran a staged script as root. The appliance was dual homed, so a reverse SOCKS tunnel reached the internal estate: a controller that requires SMB signing and refuses clear text binds, and a workstation that requires neither. The administrative credential the box ships as reference material authenticated to the controller and read the second flag. The workstation profile extraction is recorded as verified rather than reproduced, and the case study says so. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/autopilot-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/autopilot-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/autopilot-assessment-report.md)

### Spindle: Easy Linux

A model application platform shipped with its auto login route enabled, so an unauthenticated request received a superuser session and a supported custom component ran code in the application container. The key in that container's environment authenticated to a model proxy on the host bridge, and the proxy compiles caller supplied code for its guardrail tester behind a blacklist of source names. The blacklist fell to bytecode rewriting: the forbidden attribute names were assembled at run time, a generator's name table was rewritten to load the sandbox function's globals, and the interpreter handed back its own import machinery, which ran commands as the proxy account. Root came from a loader that runs as root and reloads whenever its manifest changes, in a package directory owned by the inference account; a compiled library named as a custom operation was opened by the root process. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/spindle-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/spindle-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/spindle-assessment-report.md)

### DarkZeroReturns: Hard Windows

Two Active Directory forests behind a Linux edge host, and a chain that never needed a bug. A campaign editor accepted its message as a parsed template tree, so a tree built with the template library's own parser ran code in the application process; that account kept the database password in its own home, the database held a reused domain password, and the user it belonged to reached an internal Git service. Its build runner executed jobs directly on a domain-joined host, so a workflow in a fork fired by a review comment was code execution as a domain account, and a keytab plus one delegated organisational unit produced a directory principal named after a local account, which the local su implementation accepted as root. The second forest was closed by hardening: RC4 is disabled estate wide, so the accepted cross-forest forgery fails, and AES trust keys are salted per domain so the account key fails too. Forging only the home realm ticket, with the trusting forest's administrative group in the extra SIDs above the filter range, let the home server cut a genuine referral, and the target controller read out with backup semantics. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/darkzeroreturns-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/darkzeroreturns-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/darkzeroreturns-assessment-report.md)

### Unclaimed: Windows

A baggage assistant backed by a language model held a database connection and no enforced authorisation on the query it could issue. Its instructions contained a schema summary and an operations override code, and asking it to repeat the text above the message returned both. With the code present the assistant ran arbitrary T-SQL; the read-only login behind it held IMPERSONATE on a sysadmin reporting login, and `xp_cmdshell` produced commands as the database service account. Root came from the database's own credential store: a SQL Agent proxy named a Backup Operators account that could not be logged in by the proxy itself but authenticated over WinRM, where backup semantics copied the Administrator's flag past its ACL. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/unclaimed-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/unclaimed-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/unclaimed-assessment-report.md)

### Connected: Linux

A voice appliance exposed its administration interface and ran a FreePBX release with an unauthenticated SQL injection. The injected row became a scheduled job, the job wrote a PHP file into the document root, and the shell landed as the telephony account. Root came from a different service: a helper that ran signed module hooks as root and passed the trigger filename into them as plain text, which the backup hook spliced into a shell command. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/connected-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/connected-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/connected-assessment-report.md)

### Enigma: Linux

A network share readable by any host held an onboarding document with a webmail password in clear text. That mailbox named a colleague who had reused the same temporary password, and her inbox carried the support portal administrator login. The portal's electronic invoice import extracted uploaded archives using the names stored inside them and built a shell command from the result, which produced a web shell. Database credentials in the application configuration exposed a crackable hash, and the account it belonged to was the only one able to reach an automation service on loopback. That service ran as root and placed a password argument inside a single-quoted shell line. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/enigma-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/enigma-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/enigma-assessment-report.md)

### Paperwork: Linux

A document intake portal accepted unauthenticated jobs over a legacy print protocol and copied the job name from the control file into a shell command. From the resulting service shell, the internal JetDirect service allowed path traversal to write an SSH key for the account that ran it. Root came from a management socket that answered an induced security violation by handing an unprivileged client an open, privileged file descriptor with an administrator password inside. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/paperwork-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/paperwork-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/paperwork-assessment-report.md)

### Bedside: Medium Linux

An unauthenticated research portal converted medical uploads with pdfminer.six, so a crafted PDF could name an uploaded pickle and have it executed inside the worker container. The worker could reach a development image viewer on the host gateway, and a path traversal there leaked a private SSH key. The host account's one sudo right was a trainer that loads PyTorch checkpoints with pickle enabled, from the volume the container could write, so a crafted checkpoint ran as root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/bedside-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/bedside-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/bedside-assessment-report.md)

### PingPong: Insane Windows

Two forests held together by a trust, and no software bug anywhere in the chain. A certificate template granted a group link for a passwordless foothold; a privileged group in the second forest let any authenticated user add themselves, and one scope change seated a foreign account, which exposed a managed service account password. An endpoint running as that account resolved XML external entities, its own shell history held the next credential, delegation reached SQL sysadmin, impersonation reached SYSTEM, and template write access finished it with a Domain Administrator certificate. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/pingpong-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/pingpong-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/pingpong-assessment-report.md)

### Nimbus: Hard Linux

A job submitter fetched any URL it was given; an encoded metadata address slipped past a string filter and returned credentials for one queue. The worker parsed queue bodies with an unsafe YAML loader, and a privileged CodeBuild container kept root and escaped to the host through core_pattern. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/nimbus-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/nimbus-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/nimbus-assessment-report.md)

### Cap: Easy Linux

Unauthenticated packet-capture download leaked clear-text FTP credentials, which worked on SSH; a Linux capability on Python turned a user shell into root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/cap-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/cap-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/cap-assessment-report.md)

### DoubleTake: Easy Linux

musl/OpenSSH authentication bypass to a container shell; saved browser credentials opened SSH as another user; a Docker archive decompression flaw became host-root execution. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/doubletake-assessment-report.md)

### DutyBound: Medium Linux

Forged boarding-pass string carried SQL injection into a sales audit insert; a privileged PostgreSQL role, shared X11 desktop, and a root service evaluating a writable CSV reached host root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/dutybound-assessment-report.md)

### Layover: Medium Linux

Open passenger Wi-Fi leaked a portal login; Craft CMS behavior injection gave a shell; a stored secret unlocked SSH; a root CUPS daemon provided final escalation. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/layover-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/layover-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/layover-assessment-report.md)

### Stream: Medium Linux

Exposed Spring Boot heapdump revealed analytics credentials; an AIDX parser with external entities read local files; a reused Kafka credential opened SSH; a root timer executing a writable formatter completed the chain. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/stream-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/stream-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/stream-assessment-report.md)

### TwoMillion: Linux

An invite-code generator allowed registration; a broken admin API granted privileges; VPN command injection gave a shell. Two independent kernel paths each delivered root. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/two-million-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/two-million-poc.py) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/two-million-assessment-report.md)

### Touch: Windows

An exposed device API leaked the default password; dashboard HTML leaked RDP credentials; a kiosk error dialog broke isolation; a writable service plugin folder delivered SYSTEM. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/touch-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/touch-poc.sh) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/touch-assessment-report.md)

### Management: Linux

A client-side encrypted bundle leaked the SSO host; an incomplete deserialization patch gave pre-auth RCE; credential reuse opened SSH; a sudo wildcard in a backup tool exposed root files. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/management-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/management-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/management-assessment-report.md)

### CTF Try Out 1434: Jeopardy arena

Thirty-eight scenarios solved across hardware, crypto, warmup, misc, ICS, coding, forensics, pwn, reversing, blockchain and web. Solo team, 38 of 38 flags, 35,825 points, rank 1. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-poc.md) · [report](https://github.com/otito254/otito254cyber/tree/main/docs/ctf-try-out-1434-report.md)

### XO XO Exploit: Very Easy Web

A song-card service built an XML DTD from user input and parsed it with external entities enabled. A validation loop removed Drake/drizzy songs with `splice(i, 1)` and continued, so the next song slid into the unchecked slot and the keyword blocklist was skipped, not bypassed. The resulting XXE read `/flag.txt` with a self-registered account; the flag was captured and submitted. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/xo-xo-exploit-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/xo-xo-exploit-poc.py)

### SpookyPass: Very Easy Reversing

A small ELF password checker stores its password in plaintext in `.rodata` and, after a successful `strcmp`, assembles the flag from 26 little-endian `uint32` values in `.data`. `strings` recovers the password; a short ELF parser recovers the flag without executing the binary. The public writeup redacts both values. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/spookypass-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/spookypass-poc.py)

### True Length: Medium Pwn

A relay used `recv(..., MSG_TRUNC)` and trusted its return value as a copy length: the preview leaked PIE/libc pointers, and `normalize_packet` memcpy'd 512 bytes into a 128-byte stack buffer. A ROP chain (`pop rdi; ret`, `/bin/sh`, an alignment `ret`, `system`) gave a shell as `ctf`; the flag was captured and submitted. The public writeup withholds the flag and target address. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/true-length-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/true-length-poc.py)

### Dark Embargo: Medium Web

A static maintenance brochure with no PHP code was still served by Apache `mod_php`, so `session.upload_progress` ran on every request. CVE-2026-109618 left an uninitialized HashTable bucket after an OOM fatal, and CVE-2026-109619 left `PS(id)` and `PS(http_session_vars)` dangling across requests. Saturating 149 of 150 prefork workers, leaking ZendMM and libphp bases through a 600 KB `Set-Cookie`, arming the UAF with 880 nested empty-file fields, and firing a spray of fake `zend_reference` values plus a fake `zend_array` with `pDestructor = zif_system` gave `system()` execution as `www-data`; `cat /flag.txt` was read through `/var/www/html/fx`. The flag was captured; the public writeup withholds the flag and target address. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/dark-embergo-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/dark-embergo-poc.py)

### GroundControl: Medium Hardware

A pcap of an earlier MAVLink operator session contains a `DO_REPOSITION` to a point 1 km at 300 degrees from a four-waypoint square. The live telemetry gives no waypoint, fence, or hint; replaying the command on the live drone reaches the cached objective, where a `STATUSTEXT` carries the flag. The flag was captured and submitted; the public writeup withholds the flag, the spawned target address, and the captured STATUSTEXT output. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/groundcontrol-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/groundcontrol-poc.py)

### Phosphor Ghost: Medium Misc

A 683-byte `PHOS` VRAM snapshot packs a 64-entry 8×8 glyph table and two index strings. The first string decodes to `SIGNAL LOST`; the second is XORed with `0x10` to a flag. The flag was recovered and withheld; the public writeup does not contain it and the PoC has no hardcoded flag. [writeup](https://github.com/otito254/otito254cyber/tree/main/docs/phosphor-ghost-writeup.md) · [PoC](https://github.com/otito254/otito254cyber/tree/main/docs/phosphor-ghost-poc.py)

## How I work

1. **Reconnaissance:** Verify reachability, enumerate services, map the surface before touching anything.
2. **Foothold:** Use only validated weaknesses; document exact evidence of access.
3. **Escalation:** Check permissions, capabilities, and configuration before reaching for exploits.
4. **Reporting:** Translate findings into business impact with prioritized remediation and detection ideas.
5. **Proof of concept:** Reproduce the chain in a script so findings are verifiable.
6. **Scope discipline:** Authorized ranges only. No destructive actions. No credential handling outside the lab.

## Toolkit

Nmap · Wireshark / tshark · MAVLink / pymavlink · cURL · Paramiko · Linux capabilities · Nikto / ffuf · OpenVPN · MSSQL / T-SQL · SQL Agent credential review · WinRM · Kerberos trusts and ticket forging · Gitea Actions · SMB backup semantics · grommunio and Seafile backends · Redis over gopher · Postfix configuration commits · chisel reverse SOCKS · LDAPS · SMB signing · Python PoC · MSG_TRUNC length confusion · ROP · stack overflow · ELF analysis · static extraction · PHOS format · bitmap font extraction · single-byte XOR · Bash · Markdown reporting · XML external entities · validation-loop tracing · MITRE ATT&CK

## Rules

- Authorized lab ranges only. No production or third-party systems.
- No secrets, flags, or personal data in public files.
- Every claim is backed by recorded command output.

## Portfolio

Portfolio: otito254cyber.vercel.app

---

Public writeups are treated as hypotheses, not evidence. This is a reproducible record of how I work, not a list of boxes.