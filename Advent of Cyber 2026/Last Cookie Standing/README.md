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
