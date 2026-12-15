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

### What is the platform that collects logs from across the network and applies detection rules to them?

- This platform gathers log data from different devices and systems across a network. It analyzes the information and looks for unusual activity or possible security threats

- Answer: `SIEM`

### Logs that come from a device itself, such as a laptop or server, are which kind of log source?

- These logs are created directly by individual devices, such as laptops, desktops, or servers. They record activity and events happening on that specific device

- Answer: `host`

### What does a SIEM apply to the collected logs to decide what needs a person's attention?

- A SIEM uses specific conditions to review collected logs and identify unusual or suspicious activity. These help determine which events may need further investigation by a person

- Answer: `detection rules`

### What do we call a stored record of one or more events?

- This is a saved record of an event or activity that happens on a device or system. It helps keep track of what happened and can be reviewed later

- Answer: `log`

### Before any detection rule matches it, what do we call the single generator controller access at 08:05?

- This is a single action recorded at a specific time, such as a generator controller being accessed at 08:05, is an individual occurrence. It represents something that happened before any detection rules evaluate it

- Answer: `Event`

### In Task 3, which document does McSkidy check against the 08:05 generator alert? Enter the name of the document shown just below the alert.

- We can see the name of the document McSkidy checks below

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f0f1669b-51a4-4da8-b9fc-356ee8bbbe93" />
</p>

- Answer: `maintenance schedule`

### Does an alert alone confirm that an incident has happened?

- An alert does not automatically mean a security incident has occurred. It simply means suspicious activity was detected and needs to be reviewed by a security analyst

- Answer: `No`
