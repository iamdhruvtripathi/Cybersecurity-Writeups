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
