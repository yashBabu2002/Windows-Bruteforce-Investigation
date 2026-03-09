# Incident Report

## Incident Title
Windows RDP Brute Force Attack


## Affected System
Windows VM  
IP Address: 192.168.183.135

## Attack Description
Multiple failed RDP login attempts were detected from a single source IP address.  
The attacker attempted password guessing to gain unauthorized access to the system.

## Evidence

Failed Logins (Event ID 4625): 7 attempts

Successful Login (Event ID 4624): Yes

Privileged Login (Event ID 4672): Yes

Attacker IP Address: 192.168.183.45

## Attack Timeline

1. Multiple failed login attempts detected
2. Successful RDP login achieved
3. Privileged access assigned

## MITRE ATT&CK Mapping

T1110 — Brute Force  
T1078 — Valid Accounts

## Response Actions

Blocked attacker IP using Windows Firewall.

## Recommendations

Enable strong password policies  
Enable account lockout policy  
Monitor authentication logs