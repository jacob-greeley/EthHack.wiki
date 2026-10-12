 **Enumeration:**


<img width="559" height="326" alt="image" src="https://github.com/user-attachments/assets/73bbafcc-4d0f-4477-96e5-9c707534e83b" />

### Screenshot 1: Initial access and sudo rights
**What I did:** I logged in to ws-09 over SSH from Kali as `bthomas` (`ssh -p 10009 bthomas@192.168.3.205`), then ran `id; sudo -l` to check my user context and sudo permissions.
**What the screenshot shows:** `id` shows I am `uid=1004(bthomas)`, a member of the `lab` group (1011). `sudo -l` shows bthomas can run `(ALL) NOPASSWD: /usr/bin/find /opt/lab/tools/*`. The rule ends in a wildcard, so extra arguments can be added to `find`, which leads to **V2**.



<img width="706" height="310" alt="image" src="https://github.com/user-attachments/assets/a29e0fcf-a7f3-40b5-9eb8-d7ac6d4a65d0" />

### Screenshot 2: Automated enumeration with LinPEAS
**What I did:** I downloaded LinPEAS from the PEASS-ng GitHub releases and piped it straight into the shell (`curl -sL .../linpeas.sh | sh`) to scan for privilege-escalation paths automatically.
**What the screenshot shows:** LinPEAS starting up on ws-09 as bthomas. I then confirmed its findings with the manual commands below.


<img width="521" height="314" alt="image" src="https://github.com/user-attachments/assets/d4fbb65c-6e5d-4fbb-b748-2fe2825096cc" />


<img width="645" height="363" alt="image" src="https://github.com/user-attachments/assets/6b464c34-5fd9-4c0f-9eff-70b3a69dd052" />



<img width="378" height="383" alt="image" src="https://github.com/user-attachments/assets/db3a44ab-7a11-4e08-bb28-7b611df41b0b" />


### Screenshots 3–5: Manual enumeration
**What I did:** I checked each common privilege-escalation path by hand:

| Command | Purpose |
|---|---|
| `find / -perm -4000 -type f 2>/dev/null` | SUID binaries |
| `ls -la /etc/cron.d/ /etc/crontab` and `grep -R "" /etc/cron.d/` | Scheduled root jobs |
| `find /opt /usr/local /etc -writable -type f 2>/dev/null` | Files bthomas can modify |
| `cat /etc/profile.d/*.sh` | Login-shell environment and PATH |

**What the screenshots show:**
- **SUID (3):** Apart from the standard system binaries, `/opt/lab/bin/python3` is SUID root, which leads to **V7**.
- **Cron (4):** Three non-standard jobs run as root every 5 minutes:
  - `lab-backup` runs `/opt/lab/bin/backup.sh` (**V1**)
  - `lab-rotate` runs `/opt/lab/scripts/rotate.sh` (**V3**)
  - `lab-agent` runs `/opt/lab/bin/agent` (**V4**)
- **Writable files (5):** `/opt/lab/bin/backup.sh` and `/opt/lab/scripts/rotate.sh` are both writable by bthomas, which confirms V1 and V3.
- **Login scripts (5):** `/etc/profile.d/` is where I checked how login shells build PATH, which leads to **V5**.

**Vectors:**


`V1`  



<img width="703" height="205" alt="V1" src="https://github.com/user-attachments/assets/8b7d1fd9-f51f-448f-81cf-0aa3cd6413ab" />



**What I did:** /opt/lab/bin is world-writable (0777) and the root cron job /etc/cron.d/lab-backup runs backup.sh from it every 5 minutes. I replaced backup.sh with a payload that copies /bin/bash to /tmp/rootshell and sets the SUID bit, plus a second payload that writes id output to /tmp/pwned\_1, then waited for cron to run it as root.

**What the screenshot shows:** ls \-la shows /tmp/pwned\_1 and /tmp/rootshell owned by root (rootshell has the SUID bit, \-rwsr-xr-x). I then ran /tmp/rootshell \-p, upgraded to a full root shell with the python3 setuid(0) one-liner, and ran ss \-plunt. The last line is the root@ws-09 prompt, showing root and the hostname.

`V2`  


<img width="348" height="67" alt="V2" src="https://github.com/user-attachments/assets/fffcdf5c-0fe2-49d5-9c73-c315d6d35057" />


**What I did:** sudo \-l showed bthomas can run /usr/bin/find /opt/lab/tools/\* as root with NOPASSWD. Because the rule ends in a wildcard, I could append extra arguments, so I used find's \-exec option to launch bash \-p as root.

**What the screenshot shows:** starting from the bthomas@ws-09 prompt, sudo find /opt/lab/tools/ \-exec /bin/bash \-p \\; drops into a root shell. id returns uid=0(root), and I saved it to /tmp/pwned\_2.

`V3`  

<img width="464" height="131" alt="V3" src="https://github.com/user-attachments/assets/082883e4-d6b7-4cb5-9e7a-6e292a40a678" />



**What I did:** /opt/lab/scripts/rotate.sh is world-writable and is run as root by /etc/cron.d/lab-rotate. I overwrote its contents with a payload that copies /bin/bash to /tmp/rootshell and sets the SUID bit, then waited for cron to run it.

**What the screenshot shows:** /tmp/rootshell \-p gives euid=0(root) (uid stays bthomas). The python3 setuid(0) one-liner upgrades to full root, and id shows uid=0(root). /tmp/pwned\_3 is root-owned, and cat rotate.sh shows the payload I wrote.

`V4`  

<img width="469" height="102" alt="V4" src="https://github.com/user-attachments/assets/fb60a3d0-5f2c-4b88-b9f1-ff2ab81677a8" />



**What I did:** /etc/cron.d/lab-agent runs /opt/lab/bin/agent as root, but that file did not exist and the directory is writable. I created /opt/lab/bin/agent with the SUID-shell payload, made it executable, and waited for cron to run it.

**What the screenshot shows:** /tmp/rootshell \-p gives euid=0(root), the python3 setuid(0) one-liner gives uid=0(root), and cat /opt/lab/bin/agent shows the script I created.

`V5`  

<img width="915" height="385" alt="V5" src="https://github.com/user-attachments/assets/af93fcf7-4bea-4e76-a9e8-f16df89f539b" />



**What I did:** /etc/profile.d/lab-path.sh puts /opt/lab/bin at the front of PATH for every login shell. I created a fake ls at /opt/lab/bin/ls that creates the SUID shell and then runs the real /usr/bin/ls, so a login shell that runs ls executes my payload first.

**What the screenshot shows:** /tmp/rootshell \-p and id (euid=0), the python3 setuid(0) upgrade with id showing uid=0(root), /tmp/pwned\_5 containing root's id, cat /etc/profile.d/lab-path.sh showing the PATH change, and cat /opt/lab/bin/ls showing my hijack script.

`V6`  


<img width="828" height="685" alt="V6" src="https://github.com/user-attachments/assets/2c6e1a00-763d-466b-9203-29ae508154c2" />


**What I did:** /etc/update-motd.d/ is world-writable, and pam\_motd runs every script in it as root at each SSH login. I added 99-lab-pwn with the SUID-shell payload, then logged in over SSH as bthomas to trigger it.

**What the screenshot shows:** the SSH login to ws-09 as bthomas, ls \-la showing a fresh root-owned SUID /tmp/rootshell (22:18), /tmp/rootshell \-p, the python3 setuid(0) upgrade, id showing uid=0(root), and cat /etc/update-motd.d/99-lab-pwn showing my script.

`V7`  

<img width="417" height="50" alt="V7" src="https://github.com/user-attachments/assets/5715ac3b-a5ab-460e-8e90-b685b3337631" />






**What I did:** /opt/lab/bin/python3 has the SUID bit set and is owned by root. I used it to call os.setuid(0) and then spawn bash, which gives a root shell in one command.

**What the screenshot shows:** the python3 one-liner run as bthomas, then id showing uid=0(root) at the root@ws-09 prompt.

