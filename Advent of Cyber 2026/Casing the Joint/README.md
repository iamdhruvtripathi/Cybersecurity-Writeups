<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 👁️ Casing the Joint

| **Room Name** | Casing the Joint |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 20 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Use nmap to scan the server, follow the clues, and knock your way to the flag.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0236e19b-7ffc-46a4-b9f3-ab8491db2b74" />
</p>

It's Week 3 of Advent of Cyber 2026, and Wareville is dark. Techo has seized the town's power grid control server and locked down access, cutting electricity to thousands of homes right before the holidays. McSkidy and Echo are done playing defence. It's time to hit back.

Before she can do anything, she needs to know what she's up against. The seized server is live on the network, and somewhere on it is a control channel — a hidden port the Bandits are using to maintain access to the grid. Find that channel and you've found the way back in. This room is step one of McSkidy's offensive: casing the joint.

You're running McSkidy's recon. Let's map the grid.

## Solution

### How many TCP ports were open on the initial nmap scan?

- Using `nmap 10.65.189.211`, the scan below shows the open TCP ports on the target machine

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/4ca03829-3e75-45ef-be4b-2eb25e90cd86" />
</p>

- Answer: `4`

### What version string does the service on port 8080 report?

- We can use `nmap -sV -p 8080 10.65.189.211` to scan port `8080` and identify which service is running on it, including its version

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0da3e942-fd7a-451d-b623-70a5aba65d97" />
</p>

- Answer: `1.6.1`

### What flag does the Techo-relay service on port 3000 reveal in its banner?

- We can use `nc 10.65.189.211 3000` to connect directly to the service running on port `3000` and see what information it displays. This is called banner grabbing, which means checking the information a service reveals when a connection is made

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a9fdb9c3-1ae8-4fcc-a898-266acb8ce7c4" />
</p>

- Answer: `THM{b4nd1t_c0mms_l3ak3d}`

### What is the port-knock sequence broadcast by the Techo-relay on UDP 40311?

- We can use `sudo nmap -sUVC -p 40311 10.68.189.211` to scan UDP port `40311` and gather information about the service running on it. The `-sU` checks UDP ports, `-sV` tries to identify the service and its version, and `-sC` runs default scripts to gather additional information. Furthermore, port knocking is a technique where a system expects connections to a specific sequence of ports before allowing access to a service

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b678f722-6b63-430f-8e8b-f120a5349a06" />
</p>

- Answer: `24,12,2026`

### Which TCP port opens after a successful knock?

- We can use `nmap -Pn -n -p 24 10.65.189.211 && nmap -Pn -n -p 12 10.65.189.211 && nmap -Pn -n -p 2026 10.65.189.211` to send connection attempts to the three ports in sequence. Here, `-Pn` skips host discovery and `-n` disables DNS lookups. This helps trigger the port-knocking sequence and check which TCP port becomes accessible afterward

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d4c73189-4e2c-40cb-a562-98d69c1f936f" />
</p>

- We can then run a scan to confirm that TCP port `1225` is open and accepting connections. This verifies that the port-knocking sequence worked and that the service is now accessible

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1341a0c1-1c11-4495-9d52-174165129cd2" />
</p>

- We can use `nc 10.65.189.211 1225` to connect directly to the newly opened port. Once connected, the service displays its response, allowing us to retrieve the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/148a590c-944c-4faf-8bdb-58940c798df7" />
</p>

- Answer: `THM{f0und_th3_w4y_1n}`
