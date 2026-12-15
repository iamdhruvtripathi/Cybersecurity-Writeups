<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🍪 Last Cookie Standing

| **Room Name** | Last Cookie Standing |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 12 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Help McSkidy find a race condition causing duplicate investigation tokens.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/37a72367-63bf-457e-bfc9-ebb2ff9da525" />
</p>

McSkidy’s Christmas season is not going as planned. Wareville should be full of lights, music, hot drinks, and last-minute gift shopping. Instead, the streets are quiet, the SOC Hall glows in the darkness, and suspicious web traffic moves across the town like footprints in fresh snow.

At first, the attacks seemed random: hidden pages, broken access controls, suspicious login attempts, and unusual web requests. As more alerts arrive, however, a pattern begins to emerge. The GET Bandits are systematically working through Wareville’s web applications, testing them endpoint by endpoint.

McSkidy monitoring suspicious web traffic in Wareville.

One system in particular catches McSkidy’s attention: the Wareville Incident Review Portal.

The portal helps McSkidy review suspicious activity reports during the ongoing holiday incident. Its AI-assisted incident reviewer classifies each report and recommends whether a temporary investigation token should be issued. Under normal conditions, each report should receive only one token.

However, the portal records reveal something unusual: a single report has generated multiple valid investigation tokens. Rather than bypassing security checks, the GET Bandits exploited a timing flaw in the backend's token-generation process.

This is a race condition, where concurrent requests can pass the same validation before the system updates its state, allowing an operation intended to occur once to execute multiple times.

## Solution

### What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time?

- This happens when multiple requests access or change the same resource at almost the same time, causing unexpected results or conflicts

- Answer: `Race condition`

### What makes a race condition possible when several requests reach the same resource before the backend updates its state?

- Multiple requests arrive so close together that they all see the same old information before the backend has time to update it

- Answer: `Timing`

### How many investigation tokens should one report generate?

- Each report should have only one investigation token, even if multiple requests try to process it

- Answer: `One`

### What HTTP method is used to issue the token?

- This method is used to send a request to the backend to create or issue a new investigation token

- Answer: `POST`

### Is the AI classifier the root cause of this vulnerability (yea/nay)?

- The AI classifier only recommends whether a token should be issued. The actual vulnerability is in the backend, where multiple requests can generate duplicate tokens

- Answer: `Nay`

### What flag is revealed after you generate multiple investigation tokens for the same report?

- I copy and pasted a script TryHackMe gave me into a Python file named `race_condition_script.py`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7b44cefd-77d1-4b81-a7ee-d07c1e2f2131" />
</p>

- I ran the script and we can see it generated multiple requests at the same time giving us the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/da525b7d-4e47-41e9-87f1-afb91de4e76a" />
</p>

- Answer: `THM{one_token_too_many}`
