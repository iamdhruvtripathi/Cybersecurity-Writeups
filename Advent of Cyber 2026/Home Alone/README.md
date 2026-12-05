<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🐧 /home Alone

| **Room Name** | /home Alone |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 4 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Discover the secret of Christmas past by learning the basics of the Linux CLI.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/763cbf34-7676-4ea6-b374-2d4b9c3baf2a" />
</p>

With Wareville deserted, McSkidy has spent the last few hours doing the least glamorous job in cybersecurity: an inventory. If she's going to defend this town alone, she needs to know exactly what's plugged in, what's running, and what can be weaponized. One machine at a time, she's been walking the Wareville Data Centre, cataloguing everything into her SOC inventory.

Most of it was exactly what she'd expect. But then she spots something tucked in the back corner: an old test machine, dusty, quiet, clearly not touched in a long time. She still has the login for it, from... whenever this was. She can't quite remember.

## Solution

### What is the secret revealed in the script file?

- We checked `notes.txt` on the server and found a messy dev log for a chatbot named ECTO1. Looks like the developer left it running over the holidays without any guardrails in place

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/59d66500-5aa5-4c97-aaef-7ecea4d9a689" />
</p>

- We checked the running services on ECTO1-WEB and confirmed `apache2.service` is actively running. That led us to check its exact status next

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/071ada8d-0a1b-4813-9f51-9b8b62aa09d7" />
</p>

- I checked the status of `apache2` and confirmed it's active and has been running continuously since November 2025. Next, we'll look into the web root to see what files it's serving

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fcee5d9a-76b3-43d1-a8b5-cda7caa5256d" />
</p>

- We navigated to `/var/www/ecto1` and checked the files inside, finding a script called `call-ecto1.sh`. Grepping through it for `THM` revealed the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/6d6e1536-00ce-41b1-a849-e7d15f0b0905" />
</p>

- Answer: `THM{m3rry_chr1stm4s_mcsk1dy}`
