<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🔎 Open House

| **Room Name** | Open House |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 5 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Every personalised phishing email started with information somebody left out in the open. Learn to find it the way an attacker would.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0bc2e09e-ccf4-4ca8-a884-8195e52c33aa" />
</p>

Something about that phishing email has been bothering McSkidy all morning. It wasn't a generic scam. Every single person in Wareville got one, and every single one was different. The baker's mentioned her bakery by name. The harbourmaster's knew which boat he owned. The whole town clicked because every email read like it had been written by someone who actually knew them.

Nobody broke into anything to learn all that, and McSkidy is fairly sure the bandits never had to. She thinks the town simply handed it over, one page and one post at a time, and nobody noticed. There is one way to find out, so she opens a browser and starts looking at Wareville the way an attacker would.

## Solution

###  What is the name of the file that tells search engines which pages to skip?

- This text file provides instructions to search engine crawlers about which pages or sections of a website they are allowed or not allowed to access

- Answer: `robots.txt`

### Which username is stored in the report's metadata?

- We can use `exiftool` to check the PDF's metadata and find the username listed as its author

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/bea2fbf6-9581-44a4-b293-fab26ab7fc6b" />
</p>

- Answer: `jfrostwood`

### Which member of Gazette staff does that username belong to?

- We can visit the `/archive` page listed in the `robots.txt` file to find the staff member's real name

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/452bd2fd-2eec-49b2-b742-dfc303310efe" />
</p>

- Answer: `Jamie Frostwood`
