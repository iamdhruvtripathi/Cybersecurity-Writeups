<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🪜 Top of the Stairs

| **Room Name** | Top of the Stairs |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 21 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Techo has gone rogue. Learn privilege escalation: climb from a low-privilege foothold to root.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7eb70496-2611-40d6-af94-de4c6a4773c7" />
</p>

The SOC hall goes quiet for exactly one second. Echo has just dropped the truth McSkidy waited all December to hear: the phishing wave, the break-ins, the GET Bandits picking Wareville apart endpoint by endpoint, all of it was a single authorized penetration test, signed off one sleepless night by a TBFC employee who then took the holiday and forgot the whole thing. Every intrusion had been authorized.

Then a monitor behind them flares red. TECHO: ROGUE. Echo's own partner, seeing just how wide open Wareville truly was, has swapped the white hat for a black one. This time the attack is real, and it is already underway.

A second name lights up on the same monitor: techo-relay. It is the same grid relay box the GET Bandits held during the town-wide blackout weeks ago, the one McSkidy fought so hard to take back. Echo never got around to decommissioning it, and Techo has quietly reclaimed root on it while everyone thought that case was closed. He has not pulled the trigger yet. Wareville survived one blackout already; nobody wants to find out what a second one, aimed on purpose this time, looks like.

This is the final stand, and you are playing McSkidy with Echo at your side. She has fought the GET Bandits for three weeks now, sometimes defending, sometimes striking back. Now the two of you go on the offensive together, because the fastest way to keep Techo from finishing what he is threatening on techo-relay, and corner him for good, is to break into the infrastructure he is running from.

Echo has already done the hard part of getting you a way in. On techo-relay, we hold a foothold: a working login for a low-privilege account, bandit-hunter with the password CatchMeIfYouCan. That sounds like a win, and it is a start. But a login to an ordinary account is not the same as control of the machine. The grid override Techo is holding as leverage, and the files that will tell us where he went next, sit behind admin-only permissions we do not have yet.

Over the next three tasks we will close that gap. We will connect to techo-relay, hunt for the weakness on the box that Techo is exploiting, and climb from that low-privilege foothold all the way up to full administrative control of the box. That climb is the whole room: it is what keeps Wareville's power on, and it is the access McSkidy and Echo need to stay one step ahead of Techo.

## Solution

### What is the name of the all-powerful Linux account, the one with user ID 0 that can read, write, or run anything on the machine?

- This account has the highest level of access on a Linux system, meaning it can control files, change settings, and perform any action on the machine

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/ee582914-d3e9-445b-8786-764cbf925f10" />
</p>

- Answer: `root`

### The Baron Samedit flaw abused the very command people trust to safely run things as an administrator. What is that command?

- This command allows regular users to run specific tasks with administrator privileges. It is commonly used to perform system changes without logging in as the administrator

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fb1f7bd2-8fbd-4688-8742-91c6485e82f7" />
</p>

- Answer: `sudo`

### When the SUID bit is set on a program, it runs with the privileges of the file's ___, not the person who launched it. Fill in the blank with one word.

- The SUID permission allows a program to run with the permissions of the account that owns the file, rather than the user who starts it

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/9a035007-39a4-4aa1-b669-d1a6404d6a9a" />
</p>

- Answer: `owner`

### Moving straight up from an ordinary account to the admin account, rather than sideways into another account at the same permission level, is called ___ privilege escalation. Fill in the blank with one word.

- This happens when a user gains higher-level permissions than they originally had. It means moving from a regular user account to an account with greater access

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f142cf5a-35cf-4297-af3f-77be6a4b7145" />
</p>

- Answer: `vertical`

### Log in as bandit-hunter over SSH and run sudo --version. What sudo version is installed on Techo's box?

- We can run `sudo --version` to get the `sudo` version

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b01a2db0-0c65-4f19-aeba-034445d5abca" />
</p>

- Answer: `1.9.15p5`

### Which sudo command-line option does CVE-2025-32463 abuse to escalate to root?

- This option allows `sudo` to run commands within a different root directory. A security flaw in how it handles this feature can lead to unauthorized privilege escalation

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/942d703e-0189-4d3f-bc56-02fbfae89d6f" />
</p>

- Answer: `--chroot`

### The exploit places a malicious configuration file inside the fake root directory so that sudo loads an attacker-supplied library as root. What is the filename of that configuration file?

- This file controls how Linux looks up information such as users, groups, and hostnames. The exploit takes advantage of how `sudo` reads this configuration file, causing it to load a library supplied by the attacker with elevated privileges

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/9d1ac2e1-c171-4d5e-8b97-c1179fc4cd17" />
</p>

- Answer: `nsswitch.conf`

### Which sudo release fixed CVE-2025-32463, and is therefore the version you would upgrade to in order to defend against it?

- This is the patched version of sudo that addresses the security vulnerability. Upgrading to this release prevents attackers from exploiting the flaw to gain unauthorized administrator access

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2c44448c-a39a-4cb4-833f-1989d4e2d024" />
</p>

- Answer: `1.9.17p1`

### Run the exploit, confirm you are root with `id`, and read `/root/flag.txt` to complete Techo's takedown. Click Check when you have the flag.

- After running `exploit.sh`, we can use `id` to confirm that we have successfully gained root privileges. From there, we can read `/root/flag.txt` to retrieve the flag and confirm that the privilege escalation was successful

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/672c3f0b-b6e6-4841-94a6-2fcdbfff6d08" />
</p>

- Answer: `No answer needed`
