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

- This single action recorded at a specific time, such as a generator controller being accessed at 08:05, is an individual occurrence. It represents something that happened before any detection rules evaluate it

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

### Which destination was not approved for GRID-TRAIN-01?

- We know the grid controller connected to an IP address that was not on its approved destination list

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a4138de2-bbbd-4891-b6d3-6468a8f2329b" />
</p>

- Answer: `10.10.24.19`

### In Wareville Watch, find the 08:14 timeline entry for the grid controller. What does the Result column say? Enter the two-word result in lowercase.

- When we look at the timeline table, the 08:14 entry shows that the grid controller stopped sending its heartbeat

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/9b600ed3-15c2-4bd6-8c9a-4b3f7326dfc9" />
</p>

- Answer: `The controller heartbeat stopped`

### In Wareville Watch, after you pin the two timeline entries, which action should McSkidy choose for the alert? Enter the action exactly as it appears on the decision screen.

- The correct action is shown below. The unusual connection and lost heartbeat need further review before confirming an incident

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/8f8c55a7-509e-4cfd-82da-1aef3df133e5" />
</p>

- Answer: `Escalate for investigation`

### In Task 5, find the paragraph beginning “That gap is the difference”. What does McSkidy call the grid activity at this stage? Enter one word from that paragraph.

- The activity shows suspicious behavior, but there is not enough evidence to confirm exactly what happened. It remains something that needs further investigation

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3bcf94ce-35bc-4583-8d8c-ae573842dfbc" />
</p>

- Answer: `lead`

### In Task 5, read the paragraph beginning “A good hand-off keeps two things apart”. Does the evidence support naming who caused the grid activity? Enter yes or no.

- Below, the available evidence shows unusual activity, but it does not identify who caused it. We should avoid making assumptions without proof

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b71f7756-4196-41bd-8034-86068ce8dd45" />
</p>

- Answer: `No`

### Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen?

- Below, we can start by clicking on `Begin patrol`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2e3011c5-380e-46cd-9ce9-bad6e4c3e7a8" />
</p>

- We can see where the connection started by looking next to `Source:`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f4fd7235-3038-41ea-8bbb-de76f520400f" />
</p>

- We can tell where the connection is going by looking next to `Destination:`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/55a8cb85-0e0e-4409-a410-bb7568e80326" />
</p>

- We know this is expected activity because it matches the daily generator status check scheduled for 08:05

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/c59561f8-a340-4a99-8e38-b55d5dfc2885" />
</p>

- Here, we pinned two important pieces of evidence which were the three connections to an unapproved destination and the controller's heartbeat stopping immediately afterward. We escalated the alert because there wasn't enough evidence to confirm what happened or who caused it

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/af26ae47-9221-426d-a36e-437b65ce1778" />
</p>

- We highlighted three important pieces of information to create the hand-off which were the affected asset (GRID-TRAIN-01), the three connections to an unapproved destination before the heartbeat stopped, and the need for further investigation

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2c40bec5-5b20-4de7-a16d-899e86b166e0" />
</p>

- We closed the case successfully and found the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/db18d414-3281-46fb-9786-9ab17200d895" />
</p>

- Answer: `THM{EV1DENCE_B4_CL41MS}`
