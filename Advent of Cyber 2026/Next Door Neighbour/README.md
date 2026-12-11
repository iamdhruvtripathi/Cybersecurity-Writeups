<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🏘️ Next Door Neighbour

| **Room Name** | Next Door Neighbour |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 9 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Change one number in a web address and read somebody else's private data. Your first proper break-in, and it is easier than you think.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/be4c3e38-559a-4ede-85e0-7a66aa1f0160" />
</p>

## Solution

McSkidy knows who she's dealing with now. The web focus, the way they work through a site endpoint by endpoint, the sheer cheek of it. The GET Bandits.

Which means the next question is how much damage they have already done, and the Gazette's subscriber portal is where she is most worried. Thousands of Wareville residents have accounts on it, with their names, addresses and payment details sitting inside. She still has her own subscriber login, so rather than wait to find out what the bandits managed, she is going to log in as herself and try the first thing they would have tried.

### What is the name of the parameter in the address bar that decides which account is displayed?

- In our case, the name of the parameter is in the URL here

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/55b221dc-0904-4eaa-a308-4a0223f97f15" />
</p>

- Answer: `user_id`

### What flag is stored in the head of security's account notes?

- We can change the value of `user_id` from `54` to `1` and this is a IDOR vulnerability which is where users can access other users data without being authorized to do so. For example, a website keeps track of your account via your user ID in the URL and if there is IDOR, you are able to change that user ID and access other peoples data without verification to access the requested resource

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d3952eff-93c3-46b3-907f-86ae6434e848" />
</p>

- Answer: `THM{n3v3r_ch3ck3d_th3_t1ck3t}`
