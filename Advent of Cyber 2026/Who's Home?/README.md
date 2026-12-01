<p align="center">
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
