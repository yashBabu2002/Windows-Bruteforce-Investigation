# Windows Brute Force & Privilege Escalation Investigation

## Project Overview
This project demonstrates how a SOC analyst can detect a Windows RDP brute force attack using Windows Event Logs.

## Lab Setup

Victim Machine: Windows VM  
Attacker Machine: Parrot Security OS
Attack Tool: Hydra

## Attack Simulation

A brute force attack was launched from Parrot Security OS targeting the Windows RDP service.

Command used:

hydra -l testuser1 -P rdp_passwords_list.txt rdp://192.168.183.135

## Log Analysis

The following Windows Event IDs were analyzed:

4625 — Failed login attempts  
4624 — Successful login  
4672 — Privileged login

## Detection Findings

Failed Login Attempts: 7  
Successful Login: Yes  
Privileged Access: Yes

## Attack Pattern

4625 → Failed login attempts  
4624 → Successful login  
4672 → Privileged privileges assigned

## MITRE ATT&CK Mapping

T1110 — Brute Force  
T1078 — Valid Accounts

## Mitigation

The attacker IP address was blocked using Windows Firewall.