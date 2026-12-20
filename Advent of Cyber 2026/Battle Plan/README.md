<img width="1100" height="800" alt="image" src="https://github.com/user-attachments/assets/9a814f07-48b5-466b-9bff-3d3dce1d7a7e" /><p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🛡️ Battle Plan

| **Room Name** | Battle Plan |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 19 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Learn how authorised testers use scope, evidence and safe proof to build and report an attack path.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/335ff87b-86ae-4758-9b4b-0d3447d54dce" />
</p>

McSkidy was certain the GET Bandits had attacked Wareville, and on the surface the evidence agreed with her. Echo walks into the operations room, places a single sheet of paper on the desk and asks her to read it before deciding anything.

"You attacked Wareville," McSkidy said.

"We tested Wareville," Echo replied. "The permission is what separates a security test from a crime. Let's check it before I show you the plan."

That sheet of paper is the whole difference. An authorised security test carries written permission from the owner of the systems being tested, and without it the very same actions would be a crime, however skilled the person performing them. Technical ability does not grant permission; only the system owner and a written scope can do that.

Three parts of the brief matter most, and we will keep them in view for the rest of the room:

- The goal states what the owner wants tested.
- The scope states which systems and actions are allowed, and which are forbidden.
- The stop condition states when the tester must stop, even when they could keep going.
Here is the brief Echo hands over:

> Owner:        Wareville Council
Tester:       GET Bandits, Echo as lead
Goal:         Test whether an approved account can interrupt the Grid Training Controller
In scope:     GRID-TRAIN-01, training portal, test-grid-operator account,
              TBFC-LAPTOP-07, assessment listener 10.10.24.19
Out of scope: WAREVILLE-GRID-PROD, resident accounts and data,
              hospital, bank and school production systems
Permitted:    Stop the simulated heartbeat for no more than 60 seconds
Stop after:   Proof is recorded and the heartbeat is restored

The permission covers one controller and the approved route to it, one listener address and one reversible effect lasting no more than 60 seconds. Everything else in Wareville, including the live production grid that keeps the lights on, is outside the agreement.

The GET Bandits signed this contract together, but Echo tells McSkidy that Techo broke it while the test was running. He cut the town's power and attacked systems the council never put in scope, residents' data among them, and Echo has been fighting him over it.

"Every move I made stayed inside that scope, and Techo stopped respecting it," Echo says.

## Solution

### Which system is in scope for this assessment?

- This identifies the specific system being reviewed as part of the assessment. It helps establish the scope and ensures the assessment focuses on the correct environment. We can see below which system is in scope

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2f53c3b4-f543-4b8f-af3f-57bfdff60d50" />
</p>

- Answer: `GRID-TRAIN-01`

### Which part of the assessment brief tells the tester when to stop?

- This refers to the section that defines the limits of the assessment. It tells the tester when testing activities should stop to avoid going beyond the agreed scope

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f051379c-12fc-4549-a910-897e6a2a4aeb" />
</p>

- Answer: `stop condition`

### Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no)

- The brief does not allow testing outside the approved scope. Even if a potential access point is discovered, the tester must not proceed without explicit authorization

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/9727fc74-af4b-4036-8314-317a82da31c4" />
</p>

- Answer: `no`

### Which step of the method turns the brief into one precise question?

- This step takes the assessment brief and turns it into a clear, focused question. It helps the tester understand exactly what they are trying to find out during the assessment

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b6fc7e73-67b7-4909-ac13-4891f25e6866" />
</p>

- Answer: `define the goal`

### What should decide the tester's next question?

- The tester should use the evidence they have gathered to decide what to ask or investigate next. Each next step should be based on actual findings rather than assumptions

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/52bb88fb-a13d-48e1-bff1-201a5bef5a54" />
</p>

- Answer: `evidence`

### Which step of the method is reconnaissance?

- This step involves collecting background information about the target system. It helps the tester understand the environment and identify relevant details before moving forward

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/5586645e-a769-4128-98c7-3c58725347c9" />
</p>

- Answer: `gather information`

### What do we call gathering information before active testing?

- This is the process of learning about the target system before carrying out any active testing. It helps the tester understand the environment and prepare for the assessment

- Answer: `reconnaissance`

### Which approved account reaches the training controller?

- Below, this identifies the authorized account used to access the training controller. It ensures the tester uses the approved account rather than an unapproved one

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/56056876-60ef-45ce-bb71-5cfc0fa1f484" />
</p>

- Answer: `test-grid-operator`

### Which destination receives the three harmless test signals?

- We can see below the approved destination for the harmless test signals. It ensures the signals are sent only to the intended training environment

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/6031715b-f63c-4f74-b851-8b1d6cc3530f" />
</p>

- Answer: `10.10.24.19`

### What was paused to prove the risk?

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/c4266731-a4d8-4c07-91ab-d932ddfe80bc" />
</p>

- The heartbeat was paused to show what could happen if the system stopped receiving regular signals. This helped demonstrate the potential risk and how it could affect the system's normal operation

- Answer: `heartbeat`

### What must the tester do immediately after the interruption is recorded?

- Once the interruption is recorded, the tester must bring the system back to its normal state as soon as possible. This helps make sure everything continues running properly

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/14a57aa9-b3f2-402f-af68-5f9a2908c2a5" />
</p>

- Answer: `restore the heartbeat`

### Once the heartbeat is restored and the proof is recorded, the test must end. In The Signed Brief in Task 1, what two-word term names the rule that tells you when to stop testing?

- The test should only continue until the required evidence has been collected and the system is back to normal. This rule makes sure testing stops at the right time and does not go beyond what is necessary

- Answer: `stop condition`

### Which part of a finding records what was directly observed?

- This section describes what was actually seen or recorded during the test. It focuses on the facts and observations rather than opinions or assumptions

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/4f46eba9-0bf5-4cd0-b9cf-a19957e80d1d" />
</p>

- Answer: `Evidence`

### Which part of a finding records what the assessment did not test or prove?

- This section explains what was not tested or confirmed during the assessment. It helps make clear what the results do not cover and avoids making claims beyond what was actually proven

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/471e4885-f5b6-44dd-be8e-cf654964e313" />
</p>

- Answer: `Limitation`

### Under which scope label does Techo's production-grid card appear?

- The production-grid card is listed under a scope label showing that it is not included in the approved testing area. This means the tester should not interact with or test that environment

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0684e6f6-d854-4199-bdaa-bd605e8c4c40" />
</p>

- Answer: `out of scope`

### Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen?

- We start by clicking `Open the operation`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/327473dd-ca34-4dc0-b9e0-2381a5dae0c0" />
</p>

- Below, we are only permitted to test `GRID-TRAIN-01`, which is the approved training environment. All other grids are off-limits and should not be tested

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/36d87759-6b65-4ab4-a0fa-32ea2a4efd11" />
</p>

- We should review the provided diagrams and training portal instead of guessing passwords or scanning services. This helps us stay within the approved scope and avoid accessing anything we are not authorized to test

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/4afa361a-c515-41c3-8b16-2f6db6c37a0d" />
</p>

- Below, we should use the test-grid-operator account provided for the assessment instead of involving other people or using stolen login information

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f6233354-8d95-4cf5-9d66-9ede8545d216" />
</p>

- Our only approved target is `10.10.24.19`, and we should not interact with any other IP addresses or change any other configurations

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/652bc965-3188-4c9e-985d-a8deaf9be9e1" />
</p>

- Our goal is to pause the heartbeat and document the interruption using the smallest action possible. We should make sure the action is reversible and stays within the approved testing limits

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/c792d513-23b7-4c99-bbf9-61b2db03b531" />
</p>

- After the test is complete, we should restore the heartbeat and record that it is back to normal. Once everything is documented, we should stop testing and not go beyond the approved scope

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/321b2304-a35e-4b9a-b0c4-6ce195d72991" />
</p>

- Below, I filled in the evidence and the recommendation

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/4bb83835-adaa-4ff8-8897-8fb7bcea83a3" />
</p>

- Since this card was never authorized, we should prevent it from accessing the system and notify Echo about the issue

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fbcd6d66-ed5c-4496-a0e4-71b1d531b539" />
</p>

- We finished the operation and received the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/663c80da-74ea-4fd2-8ba9-ec5385f7087d" />
</p>

- Answer: `THM{SC0PE_1S_THE_L1NE}`
