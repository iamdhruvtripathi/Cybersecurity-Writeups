<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🔐 The Pickpocket

| **Room Name** | The Pickpocket |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 14 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
See how an info stealer lifts saved browser passwords, and learn the habits that stop it.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0b6463a1-9c77-4907-bd4e-c796c1552f64" />
</p>

It's "Blackout" week in Wareville. The GET Bandits, Echo and Techo, have cut the town's power, and McSkidy is working by the glow of a backup generator, picking through the tools the Bandits left behind.

On one recovered machine, she finds something small and unremarkable: a tiny program that had been sitting quietly in the background, doing nothing you could see or hear. But it wasn't doing nothing. It had been lifting the saved passwords out of people's web browsers, one machine at a time, all across town. That is how the Bandits managed to stroll into every computer in Wareville as if they owned it.

That little program is a piece of malware, and today you're going to help McSkidy understand exactly what it is and how the town can shut it down. Don't worry: there's no complicated code to pull apart here. This is about awareness. By the end, you'll know what this kind of thing does, why it works, and the handful of simple habits that stop it cold.

## Solution

### What two words is "malware" short for?

- This refers to harmful programs or files designed to damage a computer, steal personal information, or gain access to a system without permission

- Answer: `Malicious Software`

### Which type of malware pretends to be something safe so that you'll open it?

- This disguises itself as a harmless or useful file or program to trick someone into opening or downloading it. Once opened, it can harm the computer or give attackers unauthorized access

- Answer: `Trojan`

### Which type of malware quietly watches and steals your data? (One word)

- This secretly monitors your activity and collects personal information without your knowledge or permission

- Answer: `Spyware`

### According to this task, what should you use instead of your browser to store your passwords? (Two words)

- This is a safer way to keep your passwords organized and protected instead of saving them directly in your browser

- Answer: `Password Manager`

### What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in? (Two words, or its three-letter abbreviation)

- This adds an extra layer of security by requiring another form of verification, such as a code sent to your phone, along with your password when logging in

- Answer: `Multi-Factor Authentication`

### The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word)

- This means the password protection key is stored in the same place as the saved passwords, making it easier for malware on the device to access them

- Answer: `Computer`

### Is a cracked copy of expensive software a safe way to save money? (Yea/Nay)

- Cracked software is not safe because it can contain hidden malware that may steal your information or harm your computer. It's always better to download software from trusted sources

- Answer: `Nay`

### What is the flag hidden among the stolen logins?

- We can run the password stealer and check the stolen login details and find that one of the entries is actually a hidden flag instead of a regular password

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/5e1e7a82-e435-46cc-9764-560072743dfa" />
</p>

- Answer: `THM{y0ur_br0ws3r_sp1lls_secr3ts}`

### When you pointed the tool at the password manager vault, what did it manage to steal? (One word)

- We can see that the tool was unable to steal anything from the password manager vault, showing that it offers better protection for saved passwords

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/55e296a6-db2f-4c8a-86dd-b00d8f6cffab" />
</p>

- Answer: `Nothing`

### I understand what an info stealer is, and I know the habits that stop it!

- Answer: `No answer needed`
