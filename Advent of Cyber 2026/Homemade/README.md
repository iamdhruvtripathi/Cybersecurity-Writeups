<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🏡 Homemade

| **Room Name** | Homemade |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 18 |
| **Difficulty** | 🟡 Medium |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Medium

Description:
Learn what Living Off the Land (LOTL) attacks are, then help McSkidy investigate an attacker abusing it to stay under the radar.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e0d70675-956b-4173-975e-6ba0f52461ef" />
</p>

You are McSkidy, working alone from your SOC hall on generator power. An EDR alert just fired for unusual outbound network activity from WAREVILLE-DSKTP-007, a workstation belonging to Marge Reeves, a control-room technician. No antivirus alerts preceded it.

Your job is to walk backward through the logs, stage by stage, and reconstruct exactly what the GET Bandits did to this machine before the blackout.

## Solution

### What is the name of the project that catalogs known Windows LOLBins and their documented abuse techniques?

- This project is a reference that documents built-in Windows tools that can be misused for malicious purposes. It helps security researchers and IT professionals understand how these tools can be abused and recognize suspicious activity in Windows environments

- Answer: `LOLBAS`

### Which process is the parent of `powershell.exe` in the Sysmon log?

- Looking at the Sysmon Event ID `1` log which shows process creation details, we can see below the parent process below next to `ParentImage:` field

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b0efa112-eb2d-4388-a43b-11dac42ae235" />
</p>

- Answer: `explorer.exe`
