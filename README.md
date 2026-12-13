# DuobleInternalNetworkPivoting

Multi-stage penetration test report and walkthrough covering web exploitation, local privilege escalation, double network pivoting with `Ligolo-ng`, and Active Directory compromise (`GROUPP.local`).

## Overview

- **Tester:** imsecure ([github.com/imad457](https://github.com/imad457))
- **Date:** December 7, 2026
- **Assessment Scope:** Kali Linux attacker host (`192.168.56.1`) -> Initial pivot (`192.168.56.11` / `10.0.2.3`) -> Internal host `DC-1` (`10.0.2.4` in `10.0.2.0/24`) -> Domain Controller `Group-DC.GROUPP.local` (`10.0.3.3` in `10.0.3.0/24`)
- **Full Report:** `Multi-Host-Pivot-Report.pdf.docx` (and exported PDF)

## Attack Chain Summary

### 1. Initial Foothold & Privilege Escalation (`192.168.56.11` / `10.0.2.3`)
- Enumerated open services via `Nmap` and accessed guest/authenticated `SMB` shares, uncovering user hints (`helios`, `Zeus`) and the `/h3l105/` WordPress path.
- Identified Local File Inclusion (`LFI`) in the `mail-masta` plugin (`count_of_send.php?pl=`) and chained it with `PHP` payload injection into `/var/mail/helios` over `Postfix SMTP` (port 25) for `RCE` and a shell as `helios`.
- Escalated to `root` by hijacking `PATH` for an unqualified `curl` call inside SUID binary `/opt/statuscheck`, and created a persistent SUID binary (`/usr/local/bin/Mic_system`).

### 2. First Pivot & `DC-1` Compromise (`10.0.2.0/24`)
- Transferred a static `Nmap` binary and the `Ligolo-ng` agent (`linux/amd64`) to `symfonos` (`10.0.2.3`) and established a `TUN` tunnel routing `10.0.2.0/24`.
- Discovered `DC-1` (`10.0.2.4`) running `Drupal 7` on port 80, exploited `Drupalgeddon2` via Metasploit with `Ligolo-ng` `listener_add` port forwarding (`8888` -> `127.0.0.1:5555`) to get a `www-data` shell.
- Added `Cron` persistence (`/tmp/rev.sh`, `/tmp/mycron`), upgraded to a `PTY` shell, read `flag1.txt`, extracted database credentials (`drupaldb` / `dbuser`) from `sites/default/settings.php`, and escalated to `root` via SUID `find` (`find . -exec /bin/sh \; -quit`).

### 3. Double Pivoting & Active Directory Takeover (`10.0.3.0/24`)
- Found interface `eth1` (`10.0.3.2/24`) on `DC-1`, relayed traffic through `Ligolo-ng` into `10.0.3.0/24`, and scanned `Group-DC.GROUPP.local` (`10.0.3.3`).
- Enumerated user `vulfilip` with `Kerbrute`, pulled Group Policy Preference (`Groups.xml`) from `SYSVOL`, and decrypted the `cpassword` via `gpp-decrypt` (`!!ImpossibleToCrack@ThisWasntThatHardWasIt?1`).
- Listed domain accounts via `NetExec` (`nxc`), performed `Kerberoasting` against `Administrator` (`impacket-GetUserSPNs`), and cracked the `krb5tgs` hash offline using `John the Ripper` (`try61604.S`).
- Verified administrative access (`ADMIN$`, `C$`, `SYSVOL`, `NETLOGON`), ran a `DCSync` attack (`impacket-secretsdump`) to extract the `krbtgt` NTLM hash (`6b92adfa70ae88bcaf33f0cada353991`), and forged/injected a `Golden Ticket` (`fakeadmin.ccache`) via `impacket-ticketer` and `KRB5CCNAME`.

## Key Findings & Practical Fixes

- **SQL & Credential Exposure:** Queried `users` on `DC-1`'s `MySQL` database (`admin` and `Fred` hashes) and read password policy settings (`GptTmpl.inf`).
- **Ligolo-ng File Descriptors:** Hit open-file limits during heavy scanning/forwarding; resolved with `ulimit -n 65535`.
- **Architecture Mismatch:** `DC-1` ran `i686` (32-bit); switching to the `linux/386` `Ligolo-ng` agent resolved execution failures.
- **Kerberos Clock Skew:** Addressed `KRB_AP_ERR_SKEW` time drift between Kali and `10.0.3.3` prior to ticket requests.

## Core Remediation

- Disable anonymous `SMB` access and remove plaintext credentials, notes, or `cpassword` attributes from shares and `SYSVOL`.
- Patch vulnerable web apps and plugins (`mail-masta`, `Drupal 7`), validate file inclusion inputs, and lock down config files (`sites/default/settings.php`) and `MySQL` permissions.
- Audit `SUID` binaries, call binaries using absolute paths with sanitized `PATH` variables, and restrict outbound/inter-subnet routing and `TUN` tunneling.
- Remove unnecessary `SPN`s, enforce strong `25+` character service passwords, enable `AES` Kerberos encryption, rotate `krbtgt` twice after compromise, monitor `DCSync`, and enforce `NTP` time sync.
