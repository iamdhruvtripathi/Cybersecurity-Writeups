<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 💡 Who Turned Out the Lights?

| **Room Name** | Who Turned Out the Lights? |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 15 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Learn network traffic analysis with Wireshark by investigating a blackout in Wareville.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/8a895e79-415f-45ca-a3fc-d29d083688d6" />
</p>

The lights are out across Wareville. From her window, McSkidy can see the whole town gone dark, every house, the Gazette, the harbour, all of it. Only one building still glows: her own SOC hall, humming along on a generator with a fuel gauge she does not want to look at too closely.

The GET Bandits cut the power. They think the dark hides them. It does not.

Just before the town went black, McSkidy's SOC did one last useful thing. It recorded. Every message that crossed the network in those final minutes got saved to a file, a packet capture, sitting on the desktop in front of her right now.

"If I can read what they sent," she says, pulling the file up on the one monitor still lit, "I can find out where they're hiding."

Taped to the side of that monitor is a coffee-stained sticky note, something she scribbled to herself during training and never got round to throwing away. http, "follow the stream", two lines that mean nothing to her yet. She almost peels it off and bins it in the recycling. Almost.

Little does she know, that grubby sticky note is exactly what she is about to need.

Our job in this room is to sit next to McSkidy and do what she is about to do: open that capture, work out how the GET Bandits switched off the town, and follow the trail back to wherever they are operating from. Everything here happens in a graphical tool called Wireshark. There is no command line, no scripting, just clicking, filtering, and reading.

## Solution

### What do we call a single "envelope" of data sent across a network?

- This can be thought of as a small bundle of data sent from one device to another across a network. Each bundle is handled separately as it travels to its destination

- Answer: `Packet`

### What piece of information acts like the "from" and "to" address on that envelope?

- This information can be used to identify where the data is coming from and where it needs to go, similar to a return and destination address on an envelope

- Answer: `IP address`

### What is the name for a saved recording of network traffic? (Four-letter term)

- We can use this file to save and review network traffic that has been captured. It allows us to look back at the data sent across a network

- Answer: `PCAP`
