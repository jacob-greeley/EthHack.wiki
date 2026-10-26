## Overview


## Task 1 Enumeration

### The following 12 commands are the baseline for linux enumeration


**Command:** 1 Current user, groups, and privileges

```
id; sudo -l

```

**Screenshot:**

<img width="2523" height="269" alt="image" src="https://github.com/user-attachments/assets/fd23f06b-589b-4486-ad54-b8160de3bdf5" />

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

<img width="2849" height="896" alt="image" src="https://github.com/user-attachments/assets/ec5c22da-a78b-4d7b-a3e9-4faf2dbe38f4" />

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

<img width="2727" height="862" alt="image" src="https://github.com/user-attachments/assets/e5d049f3-faac-4c33-8171-16bb9e2acd45" />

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

<img width="2033" height="1038" alt="image" src="https://github.com/user-attachments/assets/21ee7788-114a-4a7d-bb35-907c3234e740" />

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

<img width="1423" height="526" alt="image" src="https://github.com/user-attachments/assets/ed46e98f-5abb-4971-b55d-aa015223c5da" />

<img width="1591" height="416" alt="image" src="https://github.com/user-attachments/assets/2c3ada0b-4951-4b25-93ee-fa64fd149e6c" />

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

<img width="1194" height="1095" alt="image" src="https://github.com/user-attachments/assets/23811555-3eb0-40cc-a781-488e7d66ddb7" />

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

<img width="859" height="87" alt="image" src="https://github.com/user-attachments/assets/5736eb85-f3b2-46bc-bd23-bd6d70c459cb" />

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

<img width="2181" height="1416" alt="image" src="https://github.com/user-attachments/assets/ef4ab7ef-c392-4bf7-8109-5737a0a4ac64" />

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

<img width="2102" height="151" alt="image" src="https://github.com/user-attachments/assets/5926aeb9-acd7-49b8-9812-a564721c1057" />

### With root

<img width="2145" height="514" alt="image" src="https://github.com/user-attachments/assets/3f3518f4-07e0-4499-a120-c4b51a6f0479" />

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

<img width="1126" height="89" alt="image" src="https://github.com/user-attachments/assets/92d71915-d5d0-4f94-aa4f-c9a9ddad76be" />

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

<img width="596" height="86" alt="image" src="https://github.com/user-attachments/assets/ada0804f-8327-4fd5-99f5-246fc04aeeca" />


<img width="780" height="86" alt="image" src="https://github.com/user-attachments/assets/0385b11b-3646-4a09-87a5-08c475a00515" />


### With root

<img width="2632" height="377" alt="image" src="https://github.com/user-attachments/assets/384b3586-7402-40f8-a404-0f8f26522fe5" />


<img width="721" height="119" alt="image" src="https://github.com/user-attachments/assets/5c2bc302-d6e0-444e-8818-0f633a30d8fe" />

**What the Output Reveals to an Attacker:**

Without root sudo smbstatus fails which shows the current user lacks root, running ss -tnp | grep :445 without root would still work for the hacker and it would show connections on port 445 the SMB port, remote IPs and ports, but no process names for other users sockets, if the attacker say any port 455 connections it would mean that SMB is in use and the remote IPs show which hosts are file sharing with this one.

WIth root smbstatus would tell a attacker connected users and their client IPs and machine names, which shares are open, what files are locked or completely open, and the SMB protocol version. The ss -tnp with root adds process name and PID for each connection confirming if smbd is the service behind it.

But for my photos specifically it would tell the hacker that therre are no SMB sessions currently active.

**MITRE ATT&CK:**

T1049 (System Network Connections Discovery)

***
**Command:** 12 System information

```
hostnamectl; uname -a

```

**Screenshot:**

<img width="2340" height="456" alt="image" src="https://github.com/user-attachments/assets/564dc7a5-7b66-4de0-bdc6-943193b2172a" />
**What the Output Reveals to an Attacker:**

Running this command would tell a hacker the kernel version and build date, the OS and version, what the Architecture is, Hostname, and Virtualization.

**MITRE ATT&CK:**

T1082 (System Information Discovery)

***




