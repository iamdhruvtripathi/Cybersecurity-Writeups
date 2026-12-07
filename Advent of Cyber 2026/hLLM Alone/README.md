<p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🤖 hLLM Alone

| **Room Name** | hLLM Alone |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 6 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Find out how Large Language Models generate text, and use one yourself.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/187d5760-44af-4de9-9757-3ac3cd5bfc8d" />
</p>

McSkidy is convinced a human did not write the phishing email that emptied Wareville. The personalisation was too precise, the volume too fast for any person. She wants to understand the machine behind it, and she needs your help to look under the hood.

### What does an LLM predict at each step to generate its output?

- An LLM looks at the text already given to it and figures out what is most likely to come next. It keeps repeating this process until it finishes generating its response

- Answer: `next token`

### What do we call it when an LLM produces something that sounds correct but is actually wrong?

- Sometimes an LLM can generate information that sounds believable and accurate but isn't actually true. This can happen when the model provides incorrect or made up information instead of a reliable answer

- Answer: `hallucination`

### Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?

- Here, ELF explains that an LLM builds its response by predicting each piece of text in sequence, adding to the response one step at a time

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/44fb920e-fd75-4a04-8435-f540f3f54886" />
</p>

- Answer: `one token at a time`

### Follow the steps in the LLM for Email Analysis section. What suspicious URL did AIDE highlight in the email?

- We can ask the LLM to dig through the email for any links and it finds one in the email

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/62196ff9-4eb7-49a8-ae6e-3bdcd6961d18" />
</p>

- Answer: `https://tbfc-holiday-2026.thm/confirm`

### The AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted?

- I asked the LLM this exact question and it outputted the answer below

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/e38c94ec-04e4-4707-b918-a3c7970e675d" />
</p>

- Answer: `Typosquatting`

### Follow the steps in the LLM for Security Research section and dig deeper. What flag did you get after learning how to secure the lighthouse sensor? Answer Format: THM{___________________}

- I asked a lot of questions such as what is Wareville Harbour, what services are most critical to protect there, how can attackers exploit each of these services, what model is installed, how does it work and how to secure it and eventually I got the flag

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/31b21574-0bfb-423c-858b-5436ad8e6f82" />
</p>

- Answer: `THM{lighthouse_secured!}`

### If you enjoyed this task, feel free to check out the AI Security learning path.

- Answer: `No answer needed`
