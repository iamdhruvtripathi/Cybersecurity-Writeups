<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 👁️ Neighbourhood Watch

| **Room Name** | Neighbourhood Watch |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 13 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Wareville has gone dark, but McSkidy's SOC is still online. Read the records sent by town systems and decide which alert needs further investigation.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/843e9441-ad3b-49b7-9531-a237aae93288" />
</p>

The lights flicker once, twice, then Wareville disappears into darkness.

McSkidy's Security Operations Centre (SOC) stays online on its backup generator. On her screens the bank, hospital and school have all stopped reporting, while the Grid Training Centre shows a single alert.

She cannot walk to every computer in town, and she does not need to, because every device, application and security tool keeps records of what it does. The SOC brings those records together in one place, where a single analyst can watch the whole town from one desk, and that idea is our starting point tonight.

## Solution

### Which device started the normal connection?

- We can see below in the log the device that started the connection listed next to `Source:`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2d289f77-0410-4c52-9319-5e76a1923473" />
</p>

- Answer: `SCHOOL-LAPTOP-03`

### Where was the connection going?

- The connection is going to the place listed next to `Destination`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/bfaa31f6-c6ef-4a38-bb8e-d4701e6ea2a6" />
</p>

- Answer: `school.wareville.local`
