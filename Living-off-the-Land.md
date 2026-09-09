## Overview

The main Outcomes of this lab is to:

- Identify Living Off the Land Binaries from real-world threat intelligence advisories
- Execute common LOLBins on a Windows system and capture their output
- Interpret LOLBin output and explain what each data field reveals to an attacker
- Map LOLBin abuse techniques to the MITRE ATT&CK framework
- Detect LOLBin abuse through Windows event logs and command-line monitoring
- Document LOLBin capabilities in a structured threat intelligence format


## LOLBins Identified in Volt Typhoon Living-off-the-Land Advisories

**Sources:**
1. [NSA/CISA/FBI/ACSC/CCCS/NCSC-NZ/NCSC-UK, *People's Republic of China State-Sponsored Cyber Actor Living off the Land to Evade Detection*, June 2023 (U/OO/156893-23 | PP-23-1143)](https://media.defense.gov/2023/May/24/2003229517/-1/-1/0/CSA_Living_off_the_Land.PDF)
2. [CISA/NSA/FBI/ACSC/CCCS/NCSC-NZ/NCSC-UK, *PRC State-Sponsored Actors Compromise and Maintain Persistent Access to U.S. Critical Infrastructure*, ACSC, first published 8 Feb 2024](https://www.cyber.gov.au/about-us/view-all-content/alerts-and-advisories/prc-state-sponsored-actors-compromise-and-maintain-persistent-access-us-critical-infrastructure)

## LOLBins Table
| # | Binary | Legitimate Function | Observed Abuse | ATT&CK ID(s) | CSA-1 Cite | CSA-2 Cite |
|---|---|---|---|---|---|---|
| 1 | **wmic.exe** | CLI front end for WMI; queries/manages system config, hardware, processes. | Spawns `ntdsutil` via `wmic process call create` to dump the AD database; enumerates volumes/services for discovery. | **T1047** | p.5–6, `wmic process call create "ntdsutil..."` | "Credential Access" step 3 |
| 2 | **ntdsutil.exe** | Built-in AD maintenance utility for domain controllers. | Creates installation-media copy of `ntds.dit` + SYSTEM/SECURITY hives from a Volume Shadow Copy for offline cracking. | **T1003.003** | pp.6–8, full subsection | Table 13 |
| 3 | **vssadmin.exe** | Manages Volume Shadow Copy Service (VSS) for backups. | `vssadmin create shadow /for=C:` bypasses the file lock on live `ntds.dit`. | **T1006** | p.6, `vssadmin create shadow /for=C:` | "Credential Access"; Table 11 (not in tool grid) |
| 4 | **netsh.exe** | Native network config shell; manages firewall/interfaces. | `netsh interface portproxy add v4tov4` creates a stealth port-forward backdoor. | **T1090.001**, **T1112** | pp.8–9, portproxy add example | "Command and Control" (PRTG pivot) |
| 5 | **PowerShell** | Native scripting/automation shell. | `Get-EventLog security -instanceid 4624` to find successful logons; also runs FRP proxies. | **T1059.001** | p.10, `Get-EventLog` example | Table 2 (console history); Table 3 (`logins.ps1`) |
| 6 | **reg.exe** | Native registry editor CLI. | `reg query` for stored remote-access creds; `reg save hklm\sam` to dump SAM. | **T1012**, **T1003.002** | p.12, `reg save hklm\sam ss.dat` | Tool grid only, no example |
| 7 | **cmd.exe** | Native command interpreter/shell. | Wraps nearly every other command; redirects output to disguise activity. | **T1059.003** | p.5, tagged `[T1059.003]` | Table 8; tool grid |
| 8 | **net.exe** | Manages users, groups, shares, connections. | `net localgroup administrators`, `net group "Domain Admins" /dom` for privilege enumeration. | **T1069.002**, **T1087.001** | p.11, enumeration list | "net user and quser for user account information" |
| 9 | **tasklist.exe** | Native process-listing tool. | `tasklist /v` for detailed process listing. | **T1057** | p.11, enumeration list | `tasklist /v` → `taskkill /f /im rdpservice.exe` |
| 10 | **whoami.exe** | Displays current user/domain/SID/privileges. | Confirms account/privilege level post-lateral-movement. | **T1033** | pp.11, 13, `wmic ... cmd /c whoami` | Tool grid; Table 13 |
| 11 | **netstat.exe** | Lists active TCP/UDP connections. | `netstat -ano` to identify other compromised hosts. | **T1049** | p.11, enumeration list | Table 2, incl. actor's typo `netstta -ano` |
| 12 | **ping.exe** | Native ICMP echo/reachability test. | `ping -n 1 <IP>` for internal network mapping. | **T1016.001** | p.13, `ping –a –n 1 <IP>` | Table 2; "Discovery" narrative |


## Questions

**Which LOLBin appears in both advisories?**

A majority of all of the LOLBins I found appear somewhere in both. I was able to find 21 different LOLBins. 

There were 11 that had command examples in both, that being wmic, ntdsutil, netsh, PowerShell, net, cmd.exe, tasklist, whoami, netstat, ping, and ipconfig

There were 8 that had Real commands in CSA fro m 2023 only but were name dropped in the second source those binaries being: vssadmin, reg.exe, dnscmd, ldifde, make cab, wevtutil, systeminfo, and xcopy

In the first source I was able to find three that werent mentioned in the second source those being 
In both sources 2 only had a name drop and I was not able to find any command example anywhere, those two being certutil and nltest

There was only one that I was able to find in the second source and not the first, that binary is quser.exe

**Why do state-sponsored actors prefer LOLBins over custom malware?**

LOLBins are legitimate pre installed system tools that allow state sponsored actors to hide their activity inside of a normal computers traffic. It is a lot harder to detect, the LOLBins are already there on the system and by using built in tools they can save time because they do not need to build custom malware that probably would just be blocked anyways.

**What is the "living off the land" naming convention based on?**

From what I have gathered it is based on the survivalist concept of relying entirely on the local environment and available resources for the ability to survive rather than depending on external supply lines.

## Discovery and Reconnaissance LOLBin Execution


