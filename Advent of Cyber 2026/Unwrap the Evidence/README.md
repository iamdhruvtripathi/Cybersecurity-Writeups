<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🎁 Unwrap the Evidence

| **Room Name** | Unwrap the Evidence |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 17 |
| **Difficulty** | 🟡 Medium |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
The GET Bandits blacked out Wareville. Revive their corrupted evidence file and uncover the secrets hidden inside.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/bbb149e6-81d4-4ed9-9937-f64ffd5850b4" />
</p>

The lights are out across Wareville. The GET Bandits have cut the power, and McSkidy's SOC hall is running on a dying backup generator. In the dark, she manages to recover a single file the bandits left behind on a machine at the power grid, but it is damaged, and nothing will open it.

That file is the only lead. Hidden inside it is the intel McSkidy needs to strike back and switch the town's power back on. Your job, as her last line of defence, is to bring that file back to life and pull out every secret it is hiding.

This is digital forensics: the art of examining a file the way a detective examines a crime scene, looking for what was left behind, what was hidden, and what it can tell us about what happened.

## Solution

### When you first run the `file` command on the evidence (before repairing it), what does the system report the file type as?

- When we first run the `file` command on the evidence, the system reports the file type as `data`. This means the system cannot recognize the file as a known format

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/f8e54c11-8504-42e2-b0e5-a1dc7b109759" />
</p>

- Answer: `data`

### What type of file is the evidence? 

- Using the command `xxd grid_dump | head -10`, we can inspect the file's hexadecimal data. The `xxd` command displays the raw contents of a file in hexadecimal format, making it easier to identify file signatures. Seeing `JFIF` in the output indicates that the evidence is most likely a `JPEG` image file

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/578d656a-973b-4684-a48b-81dd103e5225" />
</p>

- Answer: `JPEG`

### What is the full magic byte signature (in hex) you restored to revive the evidence file?

- From what TryHackMe gave me, below is the magic byte signature we need to recover the evidence file

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/9ffb182b-e65f-4930-a8bb-153130e77833" />
</p>

- Answer: `FF D8 FF`

### What did the bandits name this operation?

- Using the command `hexedit grid_dump`, we can directly edit the raw hexadecimal bytes of the file. I replaced the first three bytes, `00 00 00`, with the JPEG magic bytes `FF D8 FF`. This restores the file signature so the system can recognize it as a JPEG image

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7f102ca1-c4ab-40af-8a28-24057b557a09" />
</p>

- We know the file is repaired now as I could open the file and see the actual JPEG image revealing the name of the operation

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3a3ecc24-26ac-4287-9060-6a4bc56098a7" />
</p>

- Answer: `OPERATION-BLACKOUT`

### What is the original date and time the grid_dump photo was taken? (Format: YYYY:MM:DD HH:MM:SS)

- Using the command `exiftool -DateTimeOriginal grid_dump`, we can view the photo's metadata and retrieve its original date and time. The `exiftool` command reads metadata stored in the file, while `-DateTimeOriginal` tells it to specifically look for when the photo was taken

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d03d8ac0-0092-4f08-83e3-8e809c642be2" />
</p>

- Answer: `2026:12:15 03:47:22`

### Paste the GPS coordinates into a mapping service. Which city do they point to?

- Using the command `exiftool -c "%.6f" -GPSPosition grid_dump`, we can extract the GPS coordinates stored in the photo's metadata. The `-GPSPosition` option retrieves the latitude and longitude, while `-c "%.6f"` displays the coordinates with six decimal places. We can then paste these coordinates into a mapping service to identify the city where the photo was taken

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d7149535-3d1e-4694-85e8-a7d80f7fc328" />
</p>

- When pasting the coordinates into a mapping service, I made sure to include the minus sign in `51.507400, -0.127800`. The minus sign indicates that the longitude is west of the Prime Meridian, which is important for pointing to the correct location. We can see below the location it points to

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7af96b13-7bde-4df5-a3d7-96280eabf5ed" />
</p>

- Answer: `London`
