<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🔑 Key Under the Mat

| **Room Name** | Key Under the Mat |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 2 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Save Wareville from weak passwords on the elves’ accounts.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a47a91af-6f86-4122-97ff-e7d0de4689e8" />
</p>

McSkidy's SOC dashboard had been blinking non-stop since dawn. Dozens of alerts poured in overnight, but one alert made her stomach drop: unauthorised access confirmed on SleighTrack, the town's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and tampered with shipment routes for three entire regions. If this was not contained fast, Christmas deliveries would be thrown into chaos.

McSkidy started investigating and the picture became painfully clear. The compromised accounts all shared one thing in common: truly terrible passwords. Elf Frosty's password was snowflake123. Elf Jingle had gone with santa. Elf Tinsel, perhaps the most creative of the bunch, chose wareville1. Not a single one of these passwords would have slowed down even the most amateur attacker.

With the immediate incident contained, McSkidy turns to you. Before the team can draft training materials to teach stronger password policies for every elf in Wareville, you need to understand exactly why those passwords failed and what makes a password truly strong.

## Solution

### Which attacker technique reuses the same leaked password across multiple services?

- This is when attackers resuse stolen username/password pairs across multiple services

- Answer: `Credential Stuffing`

### What is the name of the error users make when they create passwords such as: `qwerty`, `tyuiop`?

- The name of the error is `Keyboard walk pattern` where people create a password by typing adjacent keys in a predictable sequence across a keyboard

- Answer: `Keyboard walk pattern`

### What is the most important best practice you should use in a password?

- It is important to make the password long making it harder for the attacker to guess/crack

- Answer: `Length`

### What is the name of the password you can't forget when you are using a password manager?

- This password is the password to the password manager which generates a unique random password for all accounts and keeps everything secure

- Answer: `master password`

### What is the flag for `The Break-In` challenge?

- We will select to play `The Break-In`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/aaf4d422-e1b5-4ef2-b62d-b2658cdd6f69" />
</p>

- This password gets caught in the second option because pairing a simple word like `Sunset` with a year is one of the first patterns hackers look for

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/55780b12-6c5f-4077-bb37-c85b74ab693d" />
</p>

- We can see our answer was right

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/02ed6559-dd92-4d10-8e33-2b093565c77b" />
</p>

- This password gets caught in the symbol swaps check because replacing letters with predictable characters like `@` and `0` in `P@ssw0rd!` doesn't actually disguise the word from cracking tools

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2929b3fa-fe4e-4128-9d73-c84352e39c20" />
</p>

- We can see the explanation below

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/966d26fc-13df-4e13-b407-dc3553ae4c18" />
</p>

- We got all 20 answers right and received the flag at the end

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3ef37060-c5fb-4f8d-bf07-ba31e045acdd" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/447baa61-3637-4f62-884b-872fc9d80558" />
</p>

- Answer: `THM{Ch3ckl1st_B34ts_H4ck3rs}`

### What is the flag for `The Stalker's Notebook` challenge?

- Here, we can click each one of her posts and it helps us come up with a password. Once we run the guesses, we get a match

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/8e1e8d48-fbcd-4b85-b0de-b6e6aacc8abb" />
</p>

- The third option is the only safe choice because using completely random words prevents an attacker from guessing the password using personal details from Elf Maya's life

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/998f9246-e878-428b-91ec-097c054102f3" />
</p>

- I first tried `Bessie2015` taking his graduation class year and his mustang's name

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f6111c7c-07d7-4b6f-802a-d2581ce801b3" />
</p>

- Somehow by luck I got it first try

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b68de30d-f97b-4833-a2ec-c18b2d98d8f0" />
</p>

- Again, first try here via her cat name and her marriage year which I assume was `2019`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1905639e-53ea-49d9-9acf-42a9fefd1b6d" />
</p>

- This one was a bit tricky but I tried his year they won the state championship which was `2011` and his name and eventually got it. We then get the flag completing this minigame

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/662eeb56-36bc-4fdb-b145-ccf111735a36" />
</p>

- Answer: `THM{Y0ur_P0st5_4r3_Clu35}`

###

- Since people reuse passwords across different accounts, we can take advantage of this situation. I tried to get into his mailbox using his/her password and were successfully able to login

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0713b6ab-94ac-4bc0-b3c7-b0c0863cc335" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1ac32c4f-203c-49b0-aa38-f5d902f69d12" />
</p>

- However, we could not log into his/her bank

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e44e650b-1500-4447-b6ba-b76236f210bf" />
</p>

- I was successfully able to login to his/her snapchat account

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e3beff86-6113-428e-a428-578589d18ad2" />
</p>

- However, I was unsuccessful trying to login to the shop mart account

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/ca00fd28-1fa3-4748-a4bb-3aeedbb6e210" />
</p>

- There is one more account but it has 2FA. I tried to enter a random code such as `123456`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1d2b680a-2da2-490d-80bb-38e0dfee632b" />
</p>

- Obviously it did not work

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/627dcd76-1959-4e6d-90c2-224e3c273ca4" />
</p>

- We know it went to Elf Sam's own phone so we could not have known the code

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/890b67db-0a78-452d-b98e-ecd272e1e488" />
</p>

- I created the following master password `uuuuu85%123TrynothAckm3`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/39a203b5-d593-420f-b47e-3f1488468785" />
</p>

- We can now generate a new unique password for his mailbox, snapgram and pizzago accounts

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1a1004e6-3155-495a-a7a1-84e380bce382" />
</p>

- We tried credential stuffing again but obviously it did not work as the passwords had become stronger and different for each account

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f5ff81a2-8718-43c9-9ec9-c97d4b0503aa" />
</p>

- We finished all three mini games and received the flag for the last challenge

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3d0e87a8-2907-4ae8-bd67-98903b77cb9a" />
</p>

- Answer: `THM{MFA_St0ps_Br34ch3s}`
