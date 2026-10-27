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

[Linux Enumeration 1}(linuxenum1.sh)

### Real threat actors enumerating a Linux host go further than the 12 commands above, the following commands go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and defenses that are in the way. 

**Command:** 13 Sudo privileges granted to the current account, including NOPASSWD entries

```
sudo -l; sudo grep -r NOPASSWD /etc/sudoers /etc/sudoers.d/
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1069.001 (Permission Groups Discovery: Local Groups)

T1548.003 (Abuse Elevation Control Mechanism: Sudo and Sudo Caching) - what the findings enable

***

**Command:** 14 Logged-in users, active sessions, and login history

```
w; last -a | head -20
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1033 (System Owner/User Discovery)

***

**Command:** 15 Shell command history left behind by local users

```
cat ~/.bash_history; sudo sh -c 'cat /home/*/.bash_history /root/.bash_history'
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1552.003 (Unsecured Credentials: Shell History)

***

**Command:** 16 Environment variables of the current shell and running processes

```
env; sudo sh -c 'cat /proc/*/environ' | tr '\0' '\n'
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1082 (System Information Discovery)

T1552 (Unsecured Credentials)

***

**Command:** 17 SUID and SGID binaries on the filesystem

```
find / -perm /6000 -type f 2>/dev/null
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1548.001 (Abuse Elevation Control Mechanism: Setuid and Setgid) - what the findings enable

***

**Command:** 18 File capabilities assigned to installed binaries

```
getcap -r / 2>/dev/null
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1548 (Abuse Elevation Control Mechanism) - what the findings enable

***

**Command:** 19 Scheduled tasks: cron jobs and systemd timers

```
crontab -l; cat /etc/crontab; ls -la /etc/cron.*; systemctl list-timers --all
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1053.003 (Scheduled Task/Job: Cron)

T1053.006 (Scheduled Task/Job: Systemd Timers)

***

**Command:** 20 Installed security tools and EDR agents, and whether they are running

```
dpkg -l | grep -iE 'falcon|sentinel|osquery|auditd|wazuh|ossec|clamav|elastic|mdatp|apparmor|fail2ban'; systemctl list-units --type=service | grep -iE 'falcon|sentinel|osquery|auditd|wazuh|ossec|clam|elastic|mdatp|fail2ban'
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1518.001 (Software Discovery: Security Software Discovery)

***

**Command:** 21 Installed software package inventory

```
dpkg -l; snap list
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1518 (Software Discovery)

***

**Command:** 22 Kernel version and build information

```
uname -r; cat /proc/version
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Command:** 23 Mounted filesystems and free disk space

```
df -h; findmnt
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***

**Command:** 24 SSH keys, authorized_keys files, and SSH client/server configuration

```
ls -la ~/.ssh; sudo find / \( -name "id_*" -o -name authorized_keys \) 2>/dev/null; cat /etc/ssh/sshd_config; cat ~/.ssh/config
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1552.004 (Unsecured Credentials: Private Keys)

T1098.004 (Account Manipulation: SSH Authorized Keys) - what the findings enable

***

**Command:** 25 Password hash store - permissions and readability

```
ls -l /etc/passwd /etc/shadow /etc/gshadow; cat /etc/shadow
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1003.008 (OS Credential Dumping: /etc/passwd and /etc/shadow)

***

**Command:** 26 Authentication events and failed login attempts recorded in system logs

```
sudo grep -E "Failed password|Invalid user|Accepted" /var/log/auth.log; sudo lastb | head -20
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1654 (Log Enumeration)

***

**Command:** 27 Running containers and container runtime socket permissions

```
docker ps -a; ls -l /var/run/docker.sock
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1613 (Container and Resource Discovery)

***

**Command:** 28 SELinux or AppArmor status

```
sudo aa-status; sestatus
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1518.001 (Software Discovery: Security Software Discovery)

***

**Command:** 29 Exported NFS / network file shares

```
cat /etc/exports; showmount -e localhost; smbclient -L localhost -N
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1135 (Network Share Discovery)

***

**Command:** 30 Hostname, FQDN, and configured domain membership

```
hostname; hostname -f; dnsdomainname; realm list
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1082 (System Information Discovery)

T1016 (System Network Configuration Discovery)

***

**Command:** 31 World-writable files and directories in system locations

```
find /etc /usr /opt /var /bin /sbin -perm -0002 ! -type l 2>/dev/null
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1574 (Hijack Execution Flow) - what the findings enable

***

**Command:** 32 Files opened by running processes, including deleted-but-still-open files

```
sudo lsof; sudo lsof +L1
```

**Screenshot:**

**What the Output Reveals to an Attacker:**

**MITRE ATT&CK:**

T1083 (File and Directory Discovery)

T1057 (Process Discovery)

***




