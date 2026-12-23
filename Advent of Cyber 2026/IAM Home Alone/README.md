<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# ☁️ IAM Home Alone

| **Room Name** | IAM Home Alone |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 23 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Learn basic AWS enumeration and privilege escalation to regain access to your cloud.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/4d7c2e18-b449-4314-ae68-dc779c6e612c" />
</p>

"We finally know where he's hiding," Echo says, looking at the screen. "The Power Plant. That's his base of operations."

"Great, let's go!" McSkidy adds.

"Not so fast," says Echo, frowning at the screen. "The systems are in lockdown, and the controls are in a cloud account. It looks like Techo locked us out."

"Of course he did. But..." says McSkidy, tapping her chin. "...I think I have an old temp account somewhere. Maybe that could help."

## Solution

- We can see below how many IAM users exist

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b2eba8d7-d603-47f4-868f-7bd4334e2e16" />
</p>

- Answer: `6`

### What is the name of the first role you found?

- We can see below that the policy allows our user (`256860209833`) to request access to the `PowerPlantAuditRole` role, meaning we can temporarily take on that role and use the permissions assigned to it

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3c8ee8f5-845b-4a22-80a0-0153fb0b832f" />
</p>

- Answer: `PowerPlantAuditRole`

### What is the access code you found inside the vault?

- We can open `passwords.txt` inside this S3 bucket

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e7453958-a853-4e98-bdaf-6d2cb193bb12" />
</p>

- Downloading the file, we see the access code

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/5343e706-4883-47bf-8a83-6173d0c999ca" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2dff57ac-4c44-469a-8fcf-4d3a73e6e5b2" />
</p>

- Answer: `TechoWasHere99`

### What is the name of the second role, the one found in the vault file?

- For this one, we can click on `ops-access.txt`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/6d704721-259e-438d-bf7a-e4a0eadfdbe1" />
</p>

- Downloading and opening the file we can see the name of the second role

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0916badc-84a9-4b0f-b3a2-fdc5db5029cc" />
</p>

- Answer: `PowerPlantOpsRole`

### What is the flag returned once the Power Plant is unlocked?

- We searched for the AWS Lambda service and clicked on `PowerPlantUnlock` function

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1e646f3c-3293-4b0e-bc06-05c4aa08a946" />
</p>

- Clicking the `Test` button before this, we can create a new test event named `PowerPlantUnlock`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7cd3d627-0e67-4933-97a8-827bf83c33dc" />
</p>

- However, when we did run the function, it said everything was locked

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a683df72-cf0a-4141-a82a-098b5fb1b9bc" />
</p>

- What we can do instead is include the password that we found earlier in `passwords.txt` as an input

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b2127bbe-e0a0-4eae-a98b-51185bb43677" />
</p>

- I ran the lambda function again and we were successfully able to unlock the power plant alongside getting the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/85a6e4e6-a330-4389-bdbb-42f441078144" />
</p>

- Answer: `THM{th3_f1n4l_sh0wd0wn}`
