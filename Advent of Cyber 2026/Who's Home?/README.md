<img width="1102" height="791" alt="image" src="https://github.com/user-attachments/assets/ad8b337d-0006-42df-960c-9387e2aa8960" /><img width="1101" height="791" alt="image" src="https://github.com/user-attachments/assets/87a238ef-16d5-4224-b7f7-d5c086bc40e9" /><p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🏠 Who's Home?

| **Room Name** | Who's Home? |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 1 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
McSkidy isn't alone in Wareville. Can she find out who's home by assessing user accounts?
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b4417308-e252-4dab-869c-c1d2d31d2078" />
</p>

McSkidy stops and takes a deep breath. She has managed to regain access to her SOC (Security Operations Centre), but it seems her worries were true... she's HOME ALONE! With everyone gone, she would expect the cyberspace across Wareville to be silent, but that's not quite the case. From her SOC she has detected signs that she's not quite alone here. This could mean either one of her townspeople also did not fall for the suspicious holiday offer, or... we have an unwanted guest in Wareville. 

One that means the town harm, and McSkidy is the only one able to stand in their way. Time to get your detective hat on, or a Santa hat if you wish; it is Christmas after all. Whatever you're sporting on your head, it's time to put it to use and figure out who's active by assessing User Accounts. However, before we discuss user accounts we must first understand operating systems.

## Solution

### What tells hardware what to do?

- The OS sits between the user and the hardware. Every time you open an app or save a file, you're asking the OS, and the OS makes it happen. Common OS's include Windows, macOS and Linux

- Answer: `Operating System`

### Which group gives an account full control of a Windows machine?

- Administrator accounts can install software, change settings, create, change, or disable other accounts. This gives them full control of a Windows machine

- Answer: `Administrators`

### Which tool shows a record of events on a Windows machine?

- Event Viewer records important events as they happen, each with an Event ID

- Answer: `Event Viewer`

### What Event ID shows a successful login?

- Event ID `4624` shows that an account successfully logged in

- Answer: `4624`

### Who is the Employee of the Month?

- We can open `Local Users and Groups` and click `Users` to see all the accounts
  
<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3a6962c0-112e-42d3-a358-0b9797d2a53b" />
</p>

- We can then click `Groups` and open `Administrators` to see which accounts have admin privileges. I also looked through `Backup Operators`, `Guests` and `Users`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/cf5fc789-d40b-45e6-a469-2f997fd9356b" />
</p>

- Now that we have a sense of who is here and what groups they belong to opened up `Mail` and we can see who is the `Employee of the Month` at the top

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3a205961-77e4-47b0-9d30-874d96fec6ed" />
</p>

- Answer: `Vihari`

### Who is the new intern?

- After clicking around, I clicked on `Notice Board` and we can see who the new intern is

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7e14594c-c2a6-4c96-b905-884c9b329d49" />
</p>

- Answer: `Buzz`

### What is the flag you receive after disabling the imposter's account?

- Looking within the `18:00 on 30 Nov` to `08:00 on 1 Dec` timeframe, we can see three logons that took place overnight

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/ec73be2c-013b-4c72-8fae-e7eb7e9a0f88" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b6651d7e-27e3-4e23-b65a-c10dd19d0eb4" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/ff798775-0ea2-4907-b66c-4c1dfd73c3c3" />
</p>

- Looking at the `Notice Board`, we know that `svc_backup` is legitimate because backups run every night at `2:00 AM` and we confirmed this via Event Viewer

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e8a3d939-194c-4a0c-98e7-1d62dafc77a7" />
</p>

- Checking `Mail`, we see an email from HR confirming that vihari is the IT Lead and has permission to log in remotely over the holidays, which clears his/her logon

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/77707ff9-b28a-47a3-b53d-6bd2aceba7ed" />
</p>

- Filtering for Event ID `4720`, we can see that buzz was created by vihari during normal work hours (`10:05:22`), which matches the `Notice Board` mentioning him as a new intern

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a3505894-ee21-4b6b-9c6a-f5ed5c27650d" />
</p>

- I also checked the other two events. We can see that holly was created by vihari during normal work hours, and she's mentioned in the Notice board as well

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/6f7136c7-78f3-492f-8321-ad8d30cf9fdc" />
</p>

- The account betti_user was created late at night (`23:47:36`) using the built-in Administrator account which Vihari's Notice Board note explicitly warned is for emergencies only and nobody should be using, has no alibi in Mail or on the Notice Board, and logged in remotely at `03:12:47`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/cf95f7ef-7874-4f1c-9465-1c093374b3cc" />
</p>

- All of this suspicion points to `betti_user`, as she has no alibi anywhere and her late night creation and overnight remote login are suspicious

- We can go to `Local User and Groups` and disable her account

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/928eb90d-0719-4a03-a556-0ab2d6725934" />
</p>

- Below, we receive the flag completing the challenge and getting rid of the imposter

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/8f5e625d-d119-4a57-8167-d222f23cf412" />
</p>

- Answer: `THM{b3tt1_d4ngs_l0ck3d_0ut}`
