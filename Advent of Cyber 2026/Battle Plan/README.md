<p align="center">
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
