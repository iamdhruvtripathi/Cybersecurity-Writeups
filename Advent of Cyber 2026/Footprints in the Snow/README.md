<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 👣 Footprints in the Snow

| **Room Name** | Footprints in the Snow |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 16 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Help McSkidy trace an SSH brute-force attack through Linux authentication logs.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/ca763ccc-31fc-4651-a7e8-a4d028736fc2" />
</p>

The town of Wareville is under attack again. The GET Bandits have found a forgotten server connected to the town's network, and they are trying to break into it. McSkidy's SOC team detected hundreds of failed login attempts coming from an unknown machine, but before they could block the attacker, the system was compromised.

Inside the server is valuable information about the attackers' next move. The only way to uncover whether the threat actor successfully logged into the environment is to investigate the login attempts, understand how attackers break into systems, and recover the credentials they used.

Your mission is to help McSkidy investigate the compromised server, understand how brute-force attacks work, and learn how defenders detect and prevent them.

## Solution

### What UID number do you see after running the id command on the compromised host?

- We can determine the user identity and privilege level on the compromised host by running the `id` command in the terminal. Looking below, we can see our assigned User ID listed right after `uid=`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3929a881-a97f-4834-ad72-32520c982dc6" />
</p>

- Answer: `1002`

### Which tool do attackers regularly use for brute-force attacks?

- Brute-force attacks involve repeatedly trying different usernames and passwords until the correct login details are found. Attackers use automated tools to make this process faster

- Answer: `hydra`

### Was the server actually under a brute-force attack? (Answer Format: Yea/Nay)

- Using `grep "Failed password" auth.log.1`, we can see hundreds of failed login attempts against accounts such as `it-support` and `it-backup`. This suggests someone was repeatedly trying different passwords to gain access to the server, indicating a brute-force attack

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/97cc2b3a-eab7-4f98-b722-ed47e2d157ff" />
</p>

- Answer: `Yea`

### Which IP address was used for the brute-force attack?

- The IP address responsible for the brute-force attack can be identified by looking at the source IP shown next to the failed login attempts below

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/330444d0-761b-4636-9e8c-4a5b7619bc69" />
</p>

- Answer: `192.168.130.54`

### Which users were targeted by the brute-force attack? List them in alphabetical order.

- From the previous screenshot, we know there was the `it-support` and `it-backup` account but scrolling all the way down gives us the third account being targeted as well

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/313aefdc-8774-48cd-8e70-3119055cc544" />
</p>

- Answer: `it-admin, it-backup, it-support`

### Which of the user accounts actually exists on the system?

- By reviewing the log entries, we can see that `it-support` is the only account that actually exists on the system. The other two accounts are marked as `invalid user`, meaning they do not exist

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/613c1623-b68c-4611-adb1-f8867f4f4d76" />
</p>

- Answer: `it-support`

### When was the active user's password first cracked during the brute-force attack? (Answer Format: YYYY-MM-DD HH:MM:SS)

- By filtering for accepted passwords with `grep "Accepted password" auth.log.1`, we can see the first time the user's password was successfully cracked

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7ec2a317-c15a-41e6-8708-a98ebe65deec" />
</p>

- Answer: `2026-07-28 10:27:29`
