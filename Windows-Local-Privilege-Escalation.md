## Overview

After completing this assignment, I will be able to:

- Run WinPEAS to enumerate a Windows 10 system for misconfigurations
- Interpret WinPEAS output to identify privilege escalation vectors
- Analyze common Windows privilege escalation paths
- Understand remediation strategies for identified vulnerabilities
- Exploit local privilege escalation vulnerabilities

## WinPEAS

The main tool that will be used for this is [WinPEAS](https://github.com/peass-ng/PEASS-ng) or Windows Privilege Escalation Awesome Scripts. This is a open source auditing tool that automates the process of identifying privilege escalation paths on Windows systems. It checks for Kernel vulnerabilities, Misconfigured services, Unquoted service paths, Insecure file/folder permissions, Stored credentials, ALwaysInstallElevated registry settings, Scheduled tasks, Insecure GUI applications, and even more.

## Setup

I will be running commands as Administrator on my Windows 10 VM.

