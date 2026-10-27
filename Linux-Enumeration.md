## Overview

After completing this lab I will be able to:

Identify native Linux binaries and utilities usable for host enumeration (the Linux equivalents of LOLBins)

Execute enumeration commands on a Linux host and redirect their output to files

Interpret command output and explain what each data field reveals to an attacker

Document additional LOLBin-style commands in a structured research format

Compress collected data using multiple Linux-native compression tools

Record a repeatable enumeration workflow in a shell script


## Task 1 Enumeration

### The following 12 commands are the baseline for linux enumeration


**Command:** 1 Current user, groups, and privileges

```
id; sudo -l

```

**Screenshot:**

<img width="1262" height="135" alt="image" src="https://github.com/user-attachments/assets/fd23f06b-589b-4486-ad54-b8160de3bdf5" />

**What the Output Reveals to an Attacker:**

Running "id; sudo -l" would reveal who the current user is, what groups they are in, and what privileges they have access to.

**MITRE ATT&CK:**

T1033 (System Owner/User Discovery)

T1069.001 (Permission Groups Discovery: Local Groups)
***

**Command:** 2 Running processes

```
ps aux

```

**Screenshot:**

<img width="1425" height="448" alt="image" src="https://github.com/user-attachments/assets/ec5c22da-a78b-4d7b-a3e9-4faf2dbe38f4" />

**What the Output Reveals to an Attacker:**

This would tell a hacker what processes are running, this could allow them to find vulnerabilities and exploit them to gain lateral movement
  
**MITRE ATT&CK:**

T1057 (Process Discovery)

***
**Command:** 3 Open network sockets and connections

```
ss -tulpn

```

**Screenshot:**

<img width="1364" height="431" alt="image" src="https://github.com/user-attachments/assets/e5d049f3-faac-4c33-8171-16bb9e2acd45" />

**What the Output Reveals to an Attacker:**

If a hacker ran this command they would be able to see open network sockets and connections they could find vulnerabilities of specific software running on that open port to launch known exploits, they could also intercept unencrypted traffic moving through the active connections to steal passwords.

**MITRE ATT&CK:**

T1049 (System Network Connections Discovery)

***
**Command:** 4 Running services

```
systemctl list-units --type=service --state=running

```

**Screenshot:**

<img width="1017" height="519" alt="image" src="https://github.com/user-attachments/assets/21ee7788-114a-4a7d-bb35-907c3234e740" />

**What the Output Reveals to an Attacker:**

If a attacker ran this command they would see all running services, they then could find vulnerability in the services and exploit them to gain a better foothold on the network
 
**MITRE ATT&CK:**

T1007 (System Service Discovery)

***

**Command:** 5 All local user accounts

```

getent passwd

```

**Screenshot:**

<img width="712" height="263" alt="image" src="https://github.com/user-attachments/assets/ed46e98f-5abb-4971-b55d-aa015223c5da" />

<img width="712" height="208" alt="image" src="https://github.com/user-attachments/assets/2c3ada0b-4951-4b25-93ee-fa64fd149e6c" />

**What the Output Reveals to an Attacker:**

If a attacker ran this command it would allow them to create a list of all users on the machine, this could be a way to link the user to a actual person if they are looking for a specific person to target and gain access to.

**MITRE ATT&CK:**

T1087.001 (Account Discovery: Local Account)

***

**Command:** 6 All local groups

```
getent group

```

**Screenshot:**

<img width="597" height="548" alt="image" src="https://github.com/user-attachments/assets/23811555-3eb0-40cc-a781-488e7d66ddb7" />

**What the Output Reveals to an Attacker:**

If a attacker ran this they would learn who the admins are, members of sudo, and root equivalent groups which would allow for more knowledge about the environment they are in and further exploitation methods. 

**MITRE ATT&CK:**

T1069.001 (Permission Groups Discovery: Local Groups)

***
**Command:** 7 Users in the sudo (administrators) group

```
getent group sudo

```

**Screenshot:**

<img width="430" height="44" alt="image" src="https://github.com/user-attachments/assets/5736eb85-f3b2-46bc-bd23-bd6d70c459cb" />

**What the Output Reveals to an Attacker:**

If a attacker used this command it would reveal a "hit list" of accounts that have sudo access, you do not need sudo to run this so they would be able to target these accounts to gain further access.

**MITRE ATT&CK:**

T1069.001 (Permission Groups Discovery: Local Groups)

***
**Command:** 8 Network configuration (IP, gateway, DNS)

```
ip a; ip route; resolvectl status

```

**Screenshot:**

<img width="1091" height="708" alt="image" src="https://github.com/user-attachments/assets/ef4ab7ef-c392-4bf7-8109-5737a0a4ac64" />

**What the Output Reveals to an Attacker:**
This command would reveal the host's IP addresses, subnets, and interfaces, what the default gateway and routes to other subnets basically a map of what's reachable from the host for lateral movement and the DNS servers and search domains.
 
**MITRE ATT&CK:**

T1016 (System Network Configuration Discovery)

***
**Command:** 9 Firewall policies

```
sudo ufw status verbose; sudo iptables -L -n -v

```

**Screenshot:**

### Without root

<img width="1051" height="76" alt="image" src="https://github.com/user-attachments/assets/5926aeb9-acd7-49b8-9812-a564721c1057" />

### With root

<img width="1073" height="257" alt="image" src="https://github.com/user-attachments/assets/3f3518f4-07e0-4499-a120-c4b51a6f0479" />

**What the Output Reveals to an Attacker:**

If a attacker ran this without root the command will fail, this would tell the hacker that the user has no root or sudo rights. If the attacker ran this with root, it would tell them which ports and services are allowed inbound and outbound. If a firewall is off or the default policy is ACCEPT meaning nothing is filtered. What allowed Ips or subnets, points to trusted hosts worth targeting or spoofing. Logging setting, and Packet and byte counters, which show which rules see actual traffic.

**MITRE ATT&CK:**

T1518.001 (Software Discovery: Security Software Discovery)

***
**Command:** 10 ARP table

```

ip neigh

```

**Screenshot:**

<img width="563" height="45" alt="image" src="https://github.com/user-attachments/assets/92d71915-d5d0-4f94-aa4f-c9a9ddad76be" />

**What the Output Reveals to an Attacker:**

If a attacker ran this, it would show the IP and MAC addresses of hosts that the machine has recently talked to, a list of live targets without needing to scan for them, The gateway's MAC address, device vendors from the MAC address prefix, and what hosts are currently active.

**MITRE ATT&CK:**

T1018 (Remote System Discovery); T1016 also applies

***
**Command:** 11 SMB sessions

```

sudo smbstatus 

# OR

ss -tnp | grep :445


```

**Screenshot:**


### Without root

<img width="298" height="43" alt="image" src="https://github.com/user-attachments/assets/ada0804f-8327-4fd5-99f5-246fc04aeeca" />


<img width="370" height="43" alt="image" src="https://github.com/user-attachments/assets/0385b11b-3646-4a09-87a5-08c475a00515" />


### With root

<img width="1316" height="189" alt="image" src="https://github.com/user-attachments/assets/384b3586-7402-40f8-a404-0f8f26522fe5" />


<img width="361" height="60" alt="image" src="https://github.com/user-attachments/assets/5c2bc302-d6e0-444e-8818-0f633a30d8fe" />

**What the Output Reveals to an Attacker:**

Without root sudo smbstatus fails which shows the current user lacks root, running ss -tnp | grep :445 without root would still work for the hacker and it would show connections on port 445 the SMB port, remote IPs and ports, but no process names for other users sockets, if the attacker say any port 455 connections it would mean that SMB is in use and the remote IPs show which hosts are file sharing with this one.

WIth root smbstatus would tell a attacker connected users and their client IPs and machine names, which shares are open, what files are locked or completely open, and the SMB protocol version. The ss -tnp with root adds process name and PID for each connection confirming if smbd is the service behind it.

But for my photos specifically it would tell the hacker that there are no SMB sessions currently active so the hacker would see that.

**MITRE ATT&CK:**

T1049 (System Network Connections Discovery)

***
**Command:** 12 System information

```
hostnamectl; uname -a

```

**Screenshot:**

<img width="1170" height="228" alt="image" src="https://github.com/user-attachments/assets/564dc7a5-7b66-4de0-bdc6-943193b2172a" />
**What the Output Reveals to an Attacker:**

Running this command would tell a hacker the kernel version and build date, the OS and version, what the Architecture is, Hostname, and Virtualization.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Re running Commands to redirect output files to /tmp/enumeration/**

<img width="1979" height="832" alt="image" src="https://github.com/user-attachments/assets/27be0c8f-734a-4167-8988-a05d7f9f3203" />

**Script**

The following script Can be accessed here:

[Linux Enumeration 1](https://github.com/jacob-greeley/EthHack/blob/main/linuxenum1.sh)

### Real threat actors enumerating a Linux host go further than the 12 commands above, the following commands go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and defenses that are in the way. 

**Command:** 13 Sudo privileges granted to the current account, including NOPASSWD entries

```
sudo -l; sudo grep -r NOPASSWD /etc/sudoers /etc/sudoers.d/
```

**Screenshot:**

### No Root

<width="1168" height="208" alt="image" src="https://github.com/user-attachments/assets/088c4e25-3d30-4016-a0b0-3fae0ae0e4b6" />

### With Root

<img width="1133" height="209" alt="image" src="https://github.com/user-attachments/assets/36ab860e-c608-4471-8cbd-44af61400882" />

**What the Output Reveals to an Attacker:**
Without root

If the user has no sudo rights, sudo -l fails with a “not allowed to run sudo” error, which tells the attacker this account can’t escalate through sudo and they need another path. The grep also fails with permission denied because /etc/sudoers is readable only by root, so the attacker can’t see other users’ NOPASSWD rules.

With root

sudo -l lists exactly which commands the current user can run as root. The grep shows every NOPASSWD entry in the sudoers files, meaning commands that run as root with no password. An attacker can look those binaries up on GTFOBins to get a root shell, and any other users with NOPASSWD rules become targets.
 
**MITRE ATT&CK:**

T1069.001 (Permission Groups Discovery: Local Groups)

T1548.003 (Abuse Elevation Control Mechanism: Sudo and Sudo Caching) - what the findings enable

***

**Command:** 14 Logged-in users, active sessions, and login history

```
w; last -a | head -20
```

**Screenshot:**

<img width="771" height="447" alt="image" src="https://github.com/user-attachments/assets/767aad3a-7af5-447d-8e89-a4b32e52e785" />


**What the Output Reveals to an Attacker:**

If an attacker ran this, w would show who is currently logged in, where they connected from, how long they’ve been idle, and what they’re running, which tells the attacker whether an admin is active and might notice them. last -a shows the 20 most recent logins with dates, times, and source IPs. That reveals which accounts are actually used, when admins usually log in, and which remote hosts connect to this machine, giving the attacker targets for lateral movement.

**MITRE ATT&CK:**

T1033 (System Owner/User Discovery)

***

**Command:** 15 Shell command history left behind by local users

```
cat ~/.bash_history; sudo sh -c 'cat /home/*/.bash_history /root/.bash_history'
```

**Screenshot:**

<img width="1159" height="98" alt="image" src="https://github.com/user-attachments/assets/42aff6ec-f104-4846-95df-5ba54b9de502" />

<img width="936" height="565" alt="image" src="https://github.com/user-attachments/assets/4c9061d9-4054-4887-a7de-5b0f8dbd3fb1" />

**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, cat ~/.bash_history would still show the current user’s past commands, which can include passwords typed on the command line, database or SSH logins, file paths, and internal IPs or hostnames. The sudo part fails, so other users’ and root’s histories stay hidden.

With root

With root, the attacker can read every user’s history, including root’s. That can expose admin passwords, mysql -p or ssh commands with credentials, API keys, config file locations, and the systems admins connect to, giving them credentials and targets for lateral movement.

**MITRE ATT&CK:**

T1552.003 (Unsecured Credentials: Shell History)

***

**Command:** 16 Environment variables of the current shell and running processes

```
env; sudo sh -c 'cat /proc/*/environ' | tr '\0' '\n'
```

**Screenshot:**

<img width="1148" height="522" alt="image" src="https://github.com/user-attachments/assets/65632d24-3213-457a-956f-9710323cd89a" />

<img width="983" height="71" alt="image" src="https://github.com/user-attachments/assets/fdfca25c-979b-4e0d-bfd2-54c81ee58bdf" />


<img width="1141" height="523" alt="image" src="https://github.com/user-attachments/assets/9390e1a0-8131-41a3-b668-c6b728630823" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, env would still show the current shell’s environment variables: the user, home directory, PATH, and shell, plus any secrets stored in variables like passwords, API keys, or tokens. A writable directory in PATH could also allow a PATH hijacking attack. The sudo part fails, so other processes’ environments stay hidden.

With root

With root, the attacker can read the environment of every running process, including services and other users’ sessions. That can expose database passwords, cloud credentials, API tokens, and config paths that applications load through environment variables, giving them credentials to access other systems.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

T1552 (Unsecured Credentials)

***

**Command:** 17 SUID and SGID binaries on the filesystem

```
find / -perm /6000 -type f 2>/dev/null
```

**Screenshot:**

<img width="757" height="398" alt="image" src="https://github.com/user-attachments/assets/6cffea9e-9fe3-4328-9993-deabb2e26821" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would list every SUID and SGID binary on the system. These programs run with the owner’s or group’s privileges (often root) no matter who starts them. Standard ones like passwd and sudo are expected, but anything unusual, like find, vim, bash, python, or a custom binary, can be looked up on GTFOBins to get a root shell. No root is needed to run this, so it’s one of the first privilege escalation checks.

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1548.001 (Abuse Elevation Control Mechanism: Setuid and Setgid) - what the findings enable

***

**Command:** 18 File capabilities assigned to installed binaries

```
getcap -r / 2>/dev/null
```

**Screenshot:**

<img width="1158" height="213" alt="image" src="https://github.com/user-attachments/assets/99d96887-cdfd-4c29-bf70-4ee64f7f3bf1" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would list every binary with Linux capabilities, which are specific root powers given to a program without making it fully SUID. Common ones like ping with cap_net_raw are expected. Dangerous ones are a privilege escalation path: cap_setuid on python or perl lets the attacker switch to root, cap_dac_read_search lets them read any file like /etc/shadow, and cap_sys_admin is nearly full root. No root is needed to run this.

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1548 (Abuse Elevation Control Mechanism) - what the findings enable

***

**Command:** 19 Scheduled tasks: cron jobs and systemd timers

```
crontab -l; cat /etc/crontab; ls -la /etc/cron.*; systemctl list-timers --all
```

**Screenshot:**

<img width="1051" height="522" alt="image" src="https://github.com/user-attachments/assets/1d2c5a2e-4d5d-4b4e-9261-8c3895330a74" />

**What the Output Reveals to an Attacker:**

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show the current user's cron jobs, the system-wide crontab, the scripts in the cron folders, and all systemd timers with their run times. Jobs that run as root are the main target: if the attacker can edit the script a job runs, or the script calls a program without a full path, they can insert their own code and it runs as root on the next schedule. The run times also show when activity happens, and existing jobs give the attacker a place to hide persistence. No root is needed to run this.

**MITRE ATT&CK:**

T1053.003 (Scheduled Task/Job: Cron)

T1053.006 (Scheduled Task/Job: Systemd Timers)

***

**Command:** 20 Installed security tools and EDR agents, and whether they are running

```
dpkg -l | grep -iE 'falcon|sentinel|osquery|auditd|wazuh|ossec|clamav|elastic|mdatp|apparmor|fail2ban'; systemctl list-units --type=service | grep -iE 'falcon|sentinel|osquery|auditd|wazuh|ossec|clam|elastic|mdatp|fail2ban'
```

**Screenshot:**

<img width="1153" height="113" alt="image" src="https://github.com/user-attachments/assets/a8f02947-f80a-4114-b5d8-05189819556f" />


**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show which security tools are installed, like CrowdStrike Falcon, SentinelOne, Wazuh, auditd, ClamAV, or fail2ban, and whether their services are actually running. That tells the attacker what can detect them. If nothing is found, they can act more freely; if tools are present, they know to stay quiet, avoid tripping alerts, or try to disable them. No root is needed to run this.

**MITRE ATT&CK:**

T1518.001 (Software Discovery: Security Software Discovery)

***

**Command:** 21 Installed software package inventory

```
dpkg -l; snap list
```

**Screenshot:**

<img width="1146" height="521" alt="image" src="https://github.com/user-attachments/assets/e80c5a9e-6c16-4473-b384-774410d5ac02" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would list every installed package and snap with its exact version. They can match those versions against known vulnerabilities (searchsploit, CVE databases) to find exploitable software for privilege escalation. The list also shows useful tools already on the system, like gcc, python, netcat, or curl, that can be used without uploading anything, and it hints at the machine’s role, such as a web server, database, or dev box. No root is needed to run this.

**MITRE ATT&CK:**

T1518 (Software Discovery)

***

**Command:** 22 Kernel version and build information

```
uname -r; cat /proc/version
```

**Screenshot:**

<img width="1150" height="94" alt="image" src="https://github.com/user-attachments/assets/e59a35c7-88f5-41b9-8508-d8b7f46587d5" />


**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show the exact kernel version, the compiler (gcc) version used to build it, and the build date. They can search that kernel version for known privilege escalation exploits like Dirty Pipe or PwnKit-style bugs, using tools like searchsploit or linux-exploit-suggester. An old build date suggests the system hasn’t been patched in a while, and the gcc version helps them compile an exploit that matches the target. No root is needed to run this.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Command:** 23 Mounted filesystems and free disk space

```
df -h; findmnt
```

**Screenshot:**

<img width="1165" height="391" alt="image" src="https://github.com/user-attachments/assets/a7f10609-1f84-4024-bf1c-b7805d2fa56c" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show every mounted filesystem, its size and free space, and its mount options. Network mounts (NFS, SMB) point to file shares and other servers to target. Mount options matter too: a mount without nosuid or noexec, like /tmp, lets the attacker run uploaded tools or SUID binaries from there. Extra drives or backup mounts may hold sensitive data, and free space tells them how much data they can stage before exfiltration. No root is needed to run this.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Command:** 24 SSH keys, authorized_keys files, and SSH client/server configuration

```
ls -la ~/.ssh; sudo find / \( -name "id_*" -o -name authorized_keys \) 2>/dev/null; cat /etc/ssh/sshd_config; cat ~/.ssh/config
```

**Screenshot:**

<img width="1151" height="538" alt="image" src="https://github.com/user-attachments/assets/2afd1305-f29d-4239-b6b0-d355869ccc66" />

<img width="1150" height="547" alt="image" src="https://github.com/user-attachments/assets/89e9ed17-f63f-4e5e-8644-c5cd86ea4887" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, it would show the current user’s SSH folder: their private keys (id_rsa, id_ed25519), authorized_keys, known_hosts, and SSH config. A private key without a passphrase lets the attacker log into other systems as that user, and known_hosts and ~/.ssh/config list the hosts and usernames this user connects to. sshd_config is readable without root and shows the server settings, like whether root login or password authentication is allowed. The sudo find fails, so other users’ keys stay hidden.

With root

With root, the find searches the whole system for every user’s private keys and authorized_keys files, including root’s. Stolen keys let the attacker move laterally to any server those users can reach. Writing their own public key into an authorized_keys file gives them persistent access that survives password changes.

**MITRE ATT&CK:**

T1552.004 (Unsecured Credentials: Private Keys)

T1098.004 (Account Manipulation: SSH Authorized Keys) - what the findings enable

***

**Command:** 25 Password hash store - permissions and readability

```
ls -l /etc/passwd /etc/shadow /etc/gshadow; cat /etc/shadow
```

**Screenshot:**

<img width="755" height="134" alt="image" src="https://github.com/user-attachments/assets/282a271c-a5cb-465f-bdb2-63f8c4a862b9" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, ls -l would show the permissions on the password files. Normally /etc/shadow is owned by root with the shadow group and isn’t world-readable, so cat /etc/shadow fails with permission denied, which means the system is configured correctly. If the permissions are wrong and shadow is readable, or /etc/passwd is writable, the attacker can grab the password hashes or add their own root user.

With root

With root, cat /etc/shadow shows every user’s password hash and password aging info. The attacker can crack the hashes offline with John the Ripper or Hashcat, and the cracked passwords are often reused on other systems, which leads to lateral movement.

**MITRE ATT&CK:**

T1003.008 (OS Credential Dumping: /etc/passwd and /etc/shadow)

***

**Command:** 26 Authentication events and failed login attempts recorded in system logs

```
sudo grep -E "Failed password|Invalid user|Accepted" /var/log/auth.log; sudo lastb | head -20
```

**Screenshot:**

<img width="991" height="65" alt="image" src="https://github.com/user-attachments/assets/167da619-b3a4-44f5-bfe2-95021eda58f7" />

<img width="975" height="74" alt="image" src="https://github.com/user-attachments/assets/1a833671-9e37-4f68-8de2-697b37b15b40" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, both commands fail, which tells them they can’t read the authentication logs as this user. One exception: on Ubuntu, members of the adm group can read /var/log/auth.log without sudo, so an attacker in that group can still see these events.

With root

With root, auth.log shows successful and failed logins with usernames, source IPs, and times. Accepted logins reveal real accounts, where admins connect from, and when, while Invalid user and Failed password lines show what’s being brute-forced and sometimes passwords accidentally typed into the username field. lastb lists the 20 most recent failed logins. This also tells the attacker how closely logins are watched and which log entries their own activity created, entries they may later try to hide.
**MITRE ATT&CK:**

T1654 (Log Enumeration)

***

**Command:** 27 Running containers and container runtime socket permissions

```
docker ps -a; ls -l /var/run/docker.sock
```

**Screenshot:**

<img width="653" height="156" alt="image" src="https://github.com/user-attachments/assets/bf3fe25c-8eee-4bb7-96b3-0a796de4f053" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, docker ps -a fails with permission denied unless the user is in the docker group, or with “command not found” if Docker isn’t installed. ls -l /var/run/docker.sock still works and shows who can use the Docker socket. If the socket is world-writable or the user is in the docker group, the attacker can start a container with the host’s filesystem mounted and get root on the host.

With root

With root, docker ps -a lists every container, running and stopped, with its image, name, ports, and status. That reveals extra services and exposed ports to attack, outdated images with known vulnerabilities, and containers that may hold credentials in their environment variables or mounted files. It also shows whether this host runs workloads the attacker could pivot through.

**MITRE ATT&CK:**

T1613 (Container and Resource Discovery)

***

**Command:** 28 SELinux or AppArmor status

```
sudo aa-status; sestatus
```

**Screenshot:**

<img width="823" height="136" alt="image" src="https://github.com/user-attachments/assets/76c7b053-75b8-4f3b-9755-6b309ad74836" />

<img width="513" height="446" alt="image" src="https://github.com/user-attachments/assets/d5831049-3aee-42cb-a131-0613f55f6ff8" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, aa-status fails because it needs root to read the AppArmor profiles, and sestatus usually returns “command not found” because Ubuntu doesn’t use SELinux by default. Even that is useful: it tells the attacker SELinux isn’t protecting the system, so AppArmor is the only mandatory access control to worry about.

With root

With root, aa-status shows whether AppArmor is enabled, how many profiles are loaded, which are in enforce mode (actively blocking) or complain mode (only logging), and which running processes are confined. Unconfined processes and complain-mode profiles are the easiest targets, since an exploited service there isn’t restricted. Enforced profiles tell the attacker which services will block their actions, so they can pick a different target.

**MITRE ATT&CK:**

T1518.001 (Software Discovery: Security Software Discovery)

***

**Command:** 29 Exported NFS / network file shares

```
grep -v '^#' /etc/exports; cat /var/lib/nfs/etab; grep -E '^\[|path' /etc/samba/smb.conf; ss -tln | grep -E ':2049|:111|:445|:139'; grep -E 'nfs|cifs' /proc/mounts
```

**Screenshot:**

<img width="1140" height="381" alt="image" src="https://github.com/user-attachments/assets/9f74a64f-d152-4121-bfc0-a21c49ddf577" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show which NFS and SMB shares the host exports, which folders they expose, and whether those services are actually listening. NFS options like no_root_squash or exports open to everyone (*) are a privilege escalation path: the attacker mounts the share from another machine, places a SUID root binary on it, and runs it on this host. SMB share paths point to where sensitive files are stored, and any NFS or SMB shares this host has mounted from elsewhere reveal other file servers to target. No root is needed to run this.
**MITRE ATT&CK:**


T1135 (Network Share Discovery)

***

**Command:** 30 Hostname, FQDN, and configured domain membership

```
cat /etc/hostname; getent hosts $(hostname); grep -E '^(search|domain)' /etc/resolv.conf; cat /etc/krb5.conf; ls -la /etc/sssd

```

**Screenshot:**

<img width="1152" height="148" alt="image" src="https://github.com/user-attachments/assets/aa1a6995-6c6c-4e41-a25a-dd64551b2730" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would show the hostname, the host’s IP and fully qualified domain name, and the DNS search domains, which hint at the machine’s role and the naming scheme for other hosts. If krb5.conf and /etc/sssd exist, the host is joined to Active Directory, and the attacker learns the domain name and domain controllers. That opens the wider network to attacks like Kerberoasting or credential reuse against AD. If those files are missing, the host is standalone and the attack stays local. No root is needed to run this.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

T1016 (System Network Configuration Discovery)

***

**Command:** 31 World-writable files and directories in system locations

```
find /etc /usr /opt /var /bin /sbin -perm -0002 ! -type l 2>/dev/null
```

**Screenshot:**

<img width="870" height="201" alt="image" src="https://github.com/user-attachments/assets/4954536d-7715-493c-8257-8709129a14ba" />

**What the Output Reveals to an Attacker:**

If an attacker ran this, it would list files and folders in system locations that any user can write to. Expected ones like /var/tmp are normal, but anything else is a privilege escalation path: a writable script run by root through cron or a service, a writable config file in /etc, or a writable folder in PATH where the attacker can plant a fake program that root later runs. Writable locations also give the attacker places to hide tools and set up persistence. No root is needed to run this.

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1574 (Hijack Execution Flow) - what the findings enable

***

**Command:** 32 Files opened by running processes, including deleted-but-still-open files

```
sudo lsof; sudo lsof +L1
```

**Screenshot:**

<img width="1150" height="544" alt="image" src="https://github.com/user-attachments/assets/409242d5-dd90-46c7-9384-44841b2db736" />

<img width="1129" height="519" alt="image" src="https://github.com/user-attachments/assets/56bb1d6e-e774-4308-a793-7a299262226a" />

<img width="1142" height="539" alt="image" src="https://github.com/user-attachments/assets/02af4646-1d6d-4601-bad0-dea43c87360d" />


**What the Output Reveals to an Attacker:**

Without root

If an attacker ran this without root, both commands fail because sudo is denied, which tells them this account can’t see other users’ open files. Running plain lsof without sudo would still show the files, sockets, and libraries opened by the current user’s own processes.

With root

With root, lsof lists every file, network connection, and library opened by every process on the system. That reveals which config files, databases, and logs services are actively using, plus the program behind each network connection. lsof +L1 shows deleted files that are still open. The attacker can recover their contents from /proc/<PID>/fd, which can expose deleted credentials or logs. It can also catch another attacker’s malware that deleted itself from disk but is still running.

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1057 (Process Discovery)

***

**Script with commands**

I put the previous commands in a script and redirected outputs to their respective files, you can view the second script here: [Linux Enumeration 2](https://github.com/jacob-greeley/EthHack/blob/main/linuxenum2.sh)

And a script with all 32 commands can be found here [Linux Enumeration 3](https://github.com/jacob-greeley/EthHack/blob/main/linuxenum3.sh)

**All output files**

<img width="977" height="253" alt="image" src="https://github.com/user-attachments/assets/d459060c-9ed4-421a-9de9-006e4be7857b" />

***

## The Following are 5 additional Linux LOLBin commands that are useful for host enumeration

**Command:** 33 Available attacker-useful tools on the host

```
which nc ncat netcat socat python python3 perl ruby php gcc curl wget nmap tcpdump base64 2>/dev/null
```

**Flags:**
- `which` prints the full path of each listed program that exists in PATH
- `2>/dev/null` hides "not found" errors so only tools that exist are shown

**Screenshot**

<img width="1144" height="210" alt="image" src="https://github.com/user-attachments/assets/d6614979-6931-4ff7-be92-807068727f05" />

**What Information It Gathers:**
Which scripting languages, compilers, network tools, and transfer utilities are already installed, and where they are.

**Why an Attacker Wants It:**
Using tools already on the host avoids uploading anything that could trigger detection. Python, perl, or nc enable reverse shells; curl, wget, and base64 enable file transfer and exfiltration; gcc lets the attacker compile exploits on the target.

**MITRE ATT&CK:**

T1518 (Software Discovery)

***

**Command:** 34 Virtualization and container detection

```
systemd-detect-virt; cat /proc/1/cgroup; ls -la /.dockerenv
```

**Screenshot** 

<img width="839" height="93" alt="image" src="https://github.com/user-attachments/assets/b08339d0-8430-462a-87f1-8997cbbb8aea" />

**Flags:**
- `systemd-detect-virt` prints the hypervisor or container type (kvm, vmware, docker, none)
- `/proc/1/cgroup` shows the control groups of PID 1; docker or kubepods paths mean a container
- `/.dockerenv` exists only inside Docker containers

**What Information It Gathers:**
Whether the host is a physical machine, a virtual machine, or a container, and which platform it runs on.

**Why an Attacker Wants It:**
Being inside a container changes the plan: the attacker looks for a container escape instead of normal privilege escalation. A VM or sandbox can mean an analysis environment, so malware may stop running to avoid being studied. Bare metal is usually a real production target.

**MITRE ATT&CK:**

T1497.001 (Virtualization/Sandbox Evasion: System Checks)

***

**Command:** 35 Loaded kernel modules

```
lsmod
```
**Screenshot**

<img width="590" height="303" alt="image" src="https://github.com/user-attachments/assets/9faab73e-2041-4c41-977e-0d092fbd525d" />

**Flags:**
- `lsmod` reads /proc/modules and lists each loaded module, its size, and what uses it

**What Information It Gathers:**
Every kernel module currently loaded: drivers, filesystems, networking, and security modules.

**Why an Attacker Wants It:**
Vulnerable or unusual modules are kernel exploit targets for privilege escalation. Modules from security products reveal EDR or monitoring tools. Modules like vboxguest or vmw_ also confirm virtualization.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Command:** 36 Credentials stored in files

```
grep -rnIiE 'password|passwd|secret|api_key|token' /etc /opt /var/www /home 2>/dev/null
```
**Screenshot**

<img width="1105" height="398" alt="image" src="https://github.com/user-attachments/assets/dfd94690-b125-4e7a-8a29-3ab02ec87730" />

**Flags:**
- `-r` searches folders recursively
- `-n` shows line numbers
- `-I` skips binary files
- `-i` ignores case
- `-E` enables the extended regex used for the OR pattern
- `2>/dev/null` hides permission errors

**What Information It Gathers:**
Lines in config files, scripts, web app files, and home folders that mention passwords, secrets, API keys, or tokens.

**Why an Attacker Wants It:**
Admins and developers often hardcode credentials in configs (database passwords in web app configs, for example). Found credentials can lead to privilege escalation, database access, or lateral movement, since passwords are often reused across systems.

**MITRE ATT&CK:**

T1552.001 (Unsecured Credentials: Credentials In Files)

***

**Command:** 37 Static host mappings

```
cat /etc/hosts
```
**Screenshot**

<img width="565" height="232" alt="image" src="https://github.com/user-attachments/assets/e2734b2b-263a-4f96-a0a0-cfd813dde188" />

**Flags:**
- `cat` prints the file; no flags needed

**What Information It Gathers:**
Hostname-to-IP mappings set manually on this machine, often for internal servers that aren't in DNS.

**Why an Attacker Wants It:**
These entries reveal internal hosts the machine talks to, such as database servers, domain controllers, or dev and staging systems, along with their IPs. That gives the attacker a target list for lateral movement without scanning the network.

**MITRE ATT&CK:**

T1018 (Remote System Discovery)

***

## Now I will use tar to compress all of the output files

**tar command**

Inside of the /tmp/enumeration run:

```
 tar -czf enumeration.tar.gz *.txt
```

**Screenshot**

<img width="947" height="252" alt="image" src="https://github.com/user-attachments/assets/7a012ac2-e38f-41d7-996e-e69b85fb5572" />

**Decompressing the file**

Make sure whatever the directory after -C already exists, this is where the decompressed files will go

```
tar -xzf enumeration.tar.gz -C enumdecompressed/
```

## Now I will show the commmands to compress with  gzip zip 7z

**gzip**

```
gzip -k *.txt

```
**Note**
I would not recommend using gzip because as you will see in the following screen shot it does not compress all the files into one but creates a seperate one for each. I would recommend using the previous tar -czf enumeration.tar.gz *.txt it works better from my testing.

**Screenshot**

<img width="1049" height="264" alt="image" src="https://github.com/user-attachments/assets/07fbf187-e969-4285-9188-9e4076e38722" />

**zip**

```
zip enumeration.zip *.txt
```
**Screenshot**

<img width="473" height="434" alt="image" src="https://github.com/user-attachments/assets/b8d2beca-5f4b-40ea-a951-ff7fd604ab2e" />


**7z**

```
7z a enumeration.7z *.txt
```

**Screenshot**

<img width="889" height="227" alt="image" src="https://github.com/user-attachments/assets/ed58a825-cf1d-47a6-92b8-8d3709b26c05" />

