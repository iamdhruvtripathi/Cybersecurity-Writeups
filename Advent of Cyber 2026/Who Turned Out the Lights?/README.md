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

### Which display filter shows only web (website) traffic?

- We can use this filter to show only web traffic in the network capture, making it easier to focus on website-related communication

- Answer: `http`

### In the packet list, which column tells us which computer a packet was sent to?

- This column can be used to see which computer or device the packet is being sent to

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/6ee40a0e-50eb-40a8-9044-737d712c83e8" />
</p>

- Answer: `Destination`

### Using Follow HTTP Stream on the training file, what single word appears in the page title?

- We can type `http` into the display filter to show only web traffic, then use `Follow HTTP Stream` to view the website's communication and find the word between the `<title>` tags

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/42b77a9d-861b-45e3-84db-d2d6f757b0d9" />
</p>

- Answer: `welcome`

### The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in?

- We can see that the second successful login is shown in packets `28` and `32`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/820fb051-837d-4b07-99fe-6dc62fbe272e" />
</p>

- Clicking on packet `28`, we can see the actual username and password next to `Credentials:`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/838f4e65-3317-4248-87ed-c2917f7c661e" />
</p>

- Answer: `townhall:gingerbread`

### What User-Agent is the attacker using on their requests?

- Going through the packets, I saw that packet `41` contained an unusual `User-Agent` value, which we can reasonably confirm that this was the attacker's `User-Agent`

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0bc4423e-0ec9-4c16-b300-bbf2031db0bc" />
</p>

- Answer: `GET-Bandits/1.0`

### What page did the attacker request to cut the power?

- Following the HTTP stream for the attacker's traffic in packet `79`, we can see there is a `POST` request sent with the shutdown payload and a server response confirming the grid was taken offline, which reveals the targeted page

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b8eabd1c-b4b9-46ab-bffb-514c784aee84" />
</p>

- Answer: `/admin/blackout`

### What credentials did the attacker use to log into the Wareville Power Grid admin page?

- Inspecting packet `67`, I expanded the HTTP Authorization header to view the decoded credentials used by the attacker to authenticate to the admin page

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/64e7a465-8ae0-49b8-8ba7-2e559c6df42b" />
</p>

- Answer: `gridops:black0ut`

### Following the streams, what flag did you find?

- Following the HTTP stream for packet `152`, I saw a `/checkin` request from the attacker's `User-Agent` and found the flag inside the server's response

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fad83860-6160-452c-bddf-3dd3b74990c2" />
</p>

- Answer: `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`
