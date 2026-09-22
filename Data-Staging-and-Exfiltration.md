## Overview

After this lab I will be able to:

Use Living Off the Land Binaries (LOLBins) to enumerate host information and collect data
Compress collected data using multiple Windows-native and third-party tools
Establish a reverse shell and exfiltrate compressed archives via Meterpreter
Decompress archives on the c2 server and verify data integrity
Exfiltrate data using non-standard protocols (ICMP, DNS, SMTP) to evade detection
Document each technique with screenshots and explain its value to an attacker


## Task 1

| # | Description | Binary/ command |
|---|---|---|
| 1 | Current user, groups, and privileges | `whoami /all` |
| 2 | Running processes | `tasklist /v` |
| 3 | Open network sockets and connections | `netstat -ano` |
| 4 | Running services | `net start` |
| 5 | All local user accounts | `net user` |
| 6 | All local groups | `net localgroup` |
| 7 | Users in the Administrators group | `net localgroup administrators` |
| 8 | Network configuration (IP, gateway, DNS) | `ipconfig /all` |
| 9 | Firewall policies | `netsh advfirewall firewall show rule name=all` |
| 10 | ARP table | `arp -a` |
| 11 | SMB sessions | `net use` |
| 12 | System information | `systeminfo` |

Here is the script with all the commands in it

[12 Enumeration Commands Script](https://github.com/jacob-greeley/EthHack/blob/main/enum12.ps1)

**Note it was updated to include the five extra commands plus the commands to archive them**

Here are the output files for each command:

[Output Files](https://github.com/jacob-greeley/EthHack/tree/main/OutputsForCommands)

**1. Command:** `schtasks /query /fo LIST /v`

**Photo Proof:**

<img width="621" height="517" alt="image" src="https://github.com/user-attachments/assets/7caf379f-3382-45f0-8a04-88e1f7d93f6a" />


**What it does:** Gathers all scheduled tasks, their triggers, and the account and path they run as.

**What an attacker gains:** It will tell a hacker what tasks are running as SYSTEM and administrator with weak file and folder permissions.

---

**2. Command:** `net accounts`

**Photo Proof:** 

<img width="533" height="245" alt="image" src="https://github.com/user-attachments/assets/f9334896-c987-4286-af36-b51a629ad052" />


**What it does:** Gathers the password policy, like what the min length, lockout threshold, and max age is.

**What an attacker gains:** It would tell a hacker how aggressively they can password spray or use brute force before triggering a lockout.

---

**3. Command:** `Get-CimInstance Win32_Process | Select Name, ProcessId, CommandLine`

**Photo Proof:** 

<img width="616" height="483" alt="image" src="https://github.com/user-attachments/assets/ac196767-0305-425d-b9c3-008e3acacaa8" />


**What it does:** Gathers PID and full command lines of running processes.

**What an attacker gains:** Because it shows the command lines, it could reveal leaked passwords, API keys, or connection strings passed as arguments — making it more useful to an attacker than `tasklist`.

---

**4. Command:** `wmic product get name,version,vendor`

**Photo Proof:** 

<img width="622" height="169" alt="image" src="https://github.com/user-attachments/assets/c8471976-fa64-4fb1-8b39-a813edff0f00" />


**What it does:** Gathers any installed third-party software and versions.

**What an attacker gains:** It identifies outdated software with known CVEs to hackers.

---

**5. Command:** `net view /all`

**Photo Proof:** 

<img width="332" height="54" alt="image" src="https://github.com/user-attachments/assets/2342abba-63a6-4b30-b01e-af9eca06d90f" />


**What it does:** Gathers other visible hosts and shared resources on the network.

**What an attacker gains:** It creates a quick target list for lateral movement, and the shares could expose sensitive files directly.

### Compression tools and commands

**1. Command:**
```
7za.exe a -tzip $OutFolder\output_7za.zip $OutFolder\*.txt
```
**Photo Proof:** 

<img width="599" height="290" alt="image" src="https://github.com/user-attachments/assets/87ccd33b-6cb7-4144-8953-257b2cfc1fc1" />


---

**2. Command:**
```
tar -czvf $OutFolder\output_tar.tar.gz -C $OutFolder *.txt
```
**Photo Proof:** 

<img width="608" height="255" alt="image" src="https://github.com/user-attachments/assets/34dac57c-eaad-4838-926e-7beca02760aa" />


---

**3. Command:**
```
Compress-Archive -Path $OutFolder\*.txt -DestinationPath $OutFolder\output_compressarchive.zip
```
**Photo Proof:** 

<img width="624" height="119" alt="image" src="https://github.com/user-attachments/assets/b4901067-f32b-413d-9506-542c1ac1b341" />


---

**4. Command:**
```
$ddfPath = "$Outfolder\archive.ddf"
$ddfContent = @"
.OPTION EXPLICIT
.Set CabinetNameTemplate=output_makecab.cab
.Set DiskDirectory1=$OutFolder
.Set Cabinet=on
.Set Compress=on
"@
Get-ChildItem $OutFolder\*.txt | Foreach-Object {
    $ddfContent += "`n`"$($_.FullName)`""
}
$ddfContent | Out-File $ddfPath -Encoding ASCII
makecab /F $ddfPath
```
**Photo Proof:** 

<img width="598" height="397" alt="image" src="https://github.com/user-attachments/assets/939c5c0d-3d17-49b6-9fde-70d8c675a025" />


## Task 2

**1. Photo Proof:** 

<img width="522" height="158" alt="image" src="https://github.com/user-attachments/assets/97782c40-41c6-4a41-9371-2e9ee090ad22" />

Shows the meterpreter session is established

---

**2. Photo Proof:** 

<img width="524" height="237" alt="image" src="https://github.com/user-attachments/assets/638344e5-468f-4fbb-b4b1-c5c1631a0891" />

Shows the download of each archive

---

**3. Photo Proof:** 

<img width="404" height="103" alt="image" src="https://github.com/user-attachments/assets/04870c37-94ef-4618-948a-0cc43a3ae72b" />

Shows the output of ls -la that all files transferred with correct sizes

---

**4. Photo Proof:** 

<img width="452" height="318" alt="image" src="https://github.com/user-attachments/assets/4581a17a-6bf0-44dd-851d-bfc263416a60" />

With Windows to confirm

# Task 3

Video of file decompression:


https://github.com/user-attachments/assets/6c25b458-a8d9-4b6d-b126-9827d92faca7




**Questions to Answer:**

**Which archive format produced the smallest file?**

**Photo Proof:** 

<img width="478" height="71" alt="image" src="https://github.com/user-attachments/assets/5fcbfe8e-579d-4471-84e3-9de397120c5e" />


Makecab produced the smallest file, coming in at 37 KB. Tar was only 38 KB, then Compress-Archive at 41 KB, and the biggest was 7zip at 43 KB.

---

**Which compression tool was easiest to use?**

Honestly, for command line I found Compress-Archive to be the easiest because it was built in. Tar was fairly simple too but had a few options that I had to get right. 7zip was a hassle because I had to download it from the internet, and makecab was the hardest to use because it isn't made for a bunch of files, so it takes more work to get the same result.

# Task 4

Video of Non-Standard Exfiltration Methods:


https://github.com/user-attachments/assets/ba84befd-ff29-4e53-a15b-cba760257fee

I highly recommend you check Out [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) They were very helpful in this process.

Here is the Links to the listeners and commands for ICMP and HTTP:

[ICMP Listener](https://github.com/jacob-greeley/EthHack/blob/main/ICMPListener.py)

[ICMP Command for Windows](https://github.com/jacob-greeley/EthHack/blob/main/ICMPfromatomicredteam.ps1)

[HTTP Listener](https://github.com/jacob-greeley/EthHack/blob/main/HttpListener.py)

[HTTP Commands for Windows](https://github.com/jacob-greeley/EthHack/blob/main/HttpListener.py)

