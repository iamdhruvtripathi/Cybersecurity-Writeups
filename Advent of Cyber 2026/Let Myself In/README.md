<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 💉 Let Myself In

| **Room Name** | Let Myself In |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 10 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Learn how attackers use SQL injection to bypass logins, and how to prevent it.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e3d53a26-d0c9-4775-b78e-863fb3e87861" />
</p>

It started with an email. A too-good-to-be-true holiday giveaway (a fully paid December off, courtesy of the boss) landed in every inbox in Wareville at once. The whole town packed their bags and left. Every last resident, except McSkidy.

Now she's holding the fort alone from her SOC hall, the nerve centre where every one of the town's systems reports in. She's spent weeks tracking the crew behind the breaches and alerts across Wareville, and by now she knows them by name: the GET Bandits, the web application hackers. Their tricks, their timing, their taste in targets, she's logged all of it.

Which is why the alert now flashing on her board makes her sit forward. The Bandits' signature has surfaced again, this time against the Bank of Wareville Admin Portal: the same move they always open with, an authentication bypass that passes straight through the login page without a valid password. And they didn't just knock and leave. They got in, and they left a stash of their own files sitting on the dashboard behind that login.

McSkidy grins. If the Bandits' files are there for the taking, she's going in after them the exact same way they did. No key. No password. Time to sneak past the front door.

## Solution

### What type of vulnerability allows an attacker to manipulate SQL queries through user input?

- This vulnerability happens when a website or application doesn’t properly check user input before using it in database queries. This can allow someone to change how the query works and access information they shouldn’t be able to see

- Answer: `SQL Injection`

### What is the flag displayed on the admin dashboard after successfully bypassing the login?

- We can use this SQL injection query `' OR 1=1--`. The `'` closes the original text input, `OR 1=1` adds a condition that is always true, and `--` comments out the rest of the query. This can trick the application into accepting the login without checking the correct password

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fa4c30db-6c21-42a4-826d-abe73a500202" />
</p>

- We were successfully able to bypass authentication and get the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2c59bbb9-6131-4397-b67a-88046e1a926a" />
</p>

- Answer: `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`

### What type of SQL query defence treats user input as data rather than executable code?

- This defense separates user input from the SQL command itself, so anything entered is treated as regular data instead of part of the query. This helps prevent attackers from changing how the database executes a query

- Answer: `Parameterised Queries`

### In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line?

- The is used to add a note or explanation in a SQL statement. Anything after it on the same line is ignored by the database

- Answer: `comment`
