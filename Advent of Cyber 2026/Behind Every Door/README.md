<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🚪 Behind Every Door

| **Room Name** | Behind Every Door |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 8 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Everyone in Wareville got the same email. Except McSkidy. Learn to spot phishing before it gets you.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/23728767-78d0-4db3-bdf5-b2011503f44c" />
</p>

McSkidy has been watching the GET Bandits' pattern for a few days now. Every target so far has had one thing in common: a website. Echo and Techo don't kick down doors; they click around websites until they find the one door nobody remembered to lock.

Their next target looks like it's The Wareville Gazette, the town's local newspaper site. Before the bandits get there first, McSkidy wants to check the Gazette's website herself and see what's hiding behind the homepage.

She's brought you into her SOC hall to help. Today, you're learning the trick the bandits use to find pages that were never supposed to be found.

## Solution

### What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?

- This technique involves using an automated tool to test thousands of possible file and folder names on a website. It helps identify hidden directories, sensitive files, or resources that aren't publicly linked or easily discoverable through normal website navigation

- Answer: `directory brute-forcing`

### What is the path of the hidden admin panel that Gobuster discovered?

- Using `gobuster dir -u http://10.67.144.175 -w /usr/share/wordlists/dirb/common.txt`, we brute force directory and file names using the `common.txt` wordlist. This helps us discover a page that isn't publicly linked anywhere on the website

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/cf29781f-12ea-4b95-bc72-cd429e72f7b4" />
</p>

- Answer: `admin`

### What is the admin password disclosed in the `config.env` file?

- Using `gobuster dir -u http://10.67.144.175 -w /usr/share/wordlists/dirb/common.txt -x .env`, we search for files with the `.env` extension. This reveals a file named `config.env`, which we can access by adding its path to the end of the URL

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a640a00c-9483-4e8d-b850-6e12f4d04b68" />
</p>

- Opening the file allows us to view the stored password

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/8144706d-f2a3-4215-bf49-4dc3f39b0700" />
</p>

- Answer: `Gazette2026!`

### What is the flag value after logging in to the admin panel's dashboard?

- Logging into the website with the username as `admin` and password as `Gazette2026!` allows us the get the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/887c274e-1838-4a99-b5ed-4882ea008224" />
</p>

- Answer: `THM{WEBSITE_HACKED001}`

### Liked today's task? Check out the Enumeration & Brute Force  room to practice enumeration in a similar but different environment!

- Answer: `No answer needed`
