<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🏠 Home (Page) Alone

| **Room Name** | Home (Page) Alone |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 7 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Learn how the web works and meet new AoC characters along the way.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/1d0441f5-43ac-4092-b5b6-de686b63d56c" />
</p>

Home alone in an empty Wareville, McSkidy isn't ready to panic. Last week on Day 6, she used an LLM to investigate the email that sent Wareville away on holiday. Today, it's time to focus on the suspicious URL buried inside it. By taking it apart and learning how the website really works, we will uncover who was behind the phishing email and learn many things along the way.

## Solution

### What language defines the structure of web pages and uses tags like `<p>`?

- This is a fundamental web development language used to organize webpage content and structure elements through tags

- Answer: `HTML`

### In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page’s background (e.g., #AB2CD5)?

- When we open the site, we can see the hex value of the page's background at the top
  
<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/0bb27264-1bad-4a1e-bf71-37d1aeeaacd5" />
</p>

- Answer: `#fdf6e3`

### What language can be used for web page animation and interactivity?

- This is a popular scripting language that adds movement, dynamic features, and interactive elements to websites

- Answer: `JavaScript`

### What is the IP address of the malicious `tbfc-holiday-2026.thm` domain?

- We can see the IP address the domain resolves to

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e8e50c4d-cf5e-42bb-a1f0-634570b884bb" />
</p>

- Answer: `10.10.87.42`

### What User-Agent header did the browser provide?

- We can look at the HTTP request the browser sent and identify the browser provided

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a99fe6a4-4f08-408f-b70c-da4371b536f7" />
</p>

- Answer: `Mozilla/5.0`

### And what status code did the web server return?

- This status code indicates that the server successfully received, processed, and returned a response to the client's request

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/cc47657c-297a-4064-8193-9f2eb3ccfbea" />
</p>

- Answer: `200`
