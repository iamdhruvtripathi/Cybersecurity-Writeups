<img width="1099" height="793" alt="image" src="https://github.com/user-attachments/assets/9e0a2277-8056-4669-9af4-879e2bfb5ded" /><p align="center">
  <img src="https://assets.tryhackme.com/img/logo/tryhackme_logo_full.svg" width="150" alt="TryHackMe Logo">
</p>

# 🪝 Gone Phishing

| **Room Name** | Gone Phishing |
| ----------------------------- | ----------------------------------------------------- |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Challenge Day** | Day 3 |
| **Difficulty** | 🟢 Easy |

## Room Information

```
Type: Advent of Cyber 2026
Difficulty: Easy

Description:
Everyone in Wareville got the same email. Except McSkidy. Learn to spot phishing before it gets you.
```

## Introduction

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/92faa9ab-e2bd-4740-b711-14c919b65c3d" />
</p>

McSkidy wakes up on December 1st, pours her coffee, and looks out of the window. Something is wrong. The street outside her house is empty. Not quiet-morning empty, but nobody-anywhere empty. No cars, no neighbors scraping frost off windshields, no lights in the houses across the road. The whole of Wareville looks like everyone packed up and left in the night.

Then her SOC hall starts screaming.

McSkidy runs the security operations center for TBFC, whose headquarters sit on wareville.thm. She is, on most days, the town's one-woman defense team. This morning she is something else entirely: the only person left. Every monitor on her wall is lit up with the same alert, malicious traffic hammering the town's systems, and there is nobody around to help her deal with it.

So where did everyone go? The answer sat in every inbox in town the day before. An email, personalized to each recipient, offering something no one wanted to refuse: a fully paid December off, courtesy of your employer. Take the whole holiday season. Enjoy it. You have earned it.

Every resident of Wareville read that email. Every resident believed it. And every resident, from the bank tellers to the hospital staff to the local police, packed a bag and left town. Everyone did exactly what the email asked.

Everyone except McSkidy.

Here is the part worth sitting with for a moment. This was not a break-in. Nobody smashed a firewall or cracked a password to empty Wareville. There was no clever piece of code that forced anyone out of their home. There was just a message, and a town full of ordinary people who trusted it.

That message was a phishing email, and phishing is the reason we are here. It is not a problem that only lands on giant corporations or important people. It arrives in the inboxes of regular people going about a normal day, and it works precisely because those people are busy, trusting, and human.

Over the next few tasks, we will learn what phishing actually is, why it fools almost everyone it reaches, and how to spot it with nothing more than your own eyes. By the end, you will sit in McSkidy's chair and work the very inbox that emptied the town.

But first, one question. How could a single email convince an entire town, every last resident, to pack up and leave? That is exactly where we begin in the next task.

Click the You've won a prize! button at the top of this task. Does this email appear legitimate?

## Solution

### Read the scenario, then continue when you are ready.

- Answer: `No answer needed`

### Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?

- Phishing is a type of Social Engineering attack. It manipulates people into taking actions, such as clicking malicious links, sharing sensitive information, or revealing passwords, rather than directly exploiting software vulnerabilities

- Answer: `Social Engineering`

### The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?

- In this scenario, urgency created a situation that forced people to act quickly before the offer disappeared

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/36731c4e-888f-478e-a3b2-4e04c9c50cee" />
</p>

### The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines?

- Phishing targets people rather than machines because it manipulates employees into making mistakes instead of directly attacking computer systems

- Answer: `people`

### On a desktop, what action lets you preview a link's true destination without clicking it?

- Hovering the mouse over a link lets us read the true destination in the bottom corner of the browser

- Answer: `Hover`

### An email's display name reads TBFC HR, but the real address ends in @wareviIle.thm with a capital I (I) where the lowercase l (l) should be used instead. What kind of deceptive domain is this?

- A lookalike domain uses visually similar characters, such as a capital I instead of a lowercase l, to make a fake email address appear legitimate and trick recipients

- Answer: `Lookalike domain`

### You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called?

- This is a way to verify that the request is real by contacting your employer through a separate, trusted method, such as a phone call or official company chat

- Answer: `second channel`

### What is the flag the Wareville inbox reveals once you clear the pass threshold?

- We will now go through some emails to see if they are real or a scam

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d1a63228-97fa-458f-8fbc-9e27fbe0dc33" />
</p>

- We can see this is a clear phishing attempt right away. The email comes from a generic `gmail.thm` address rather than an official `wareville.thm` domain, uses a vague greeting, and offers an unsolicited remote gig with zero details. It's a pretexting tactic designed to harvest resume and personal info

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/fb45e25a-f0f7-44c1-9fd0-fcd40f05f3c8" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a2253675-4ef7-485d-a456-701075151664" />
</p>

- We can see this is a Business Email Compromise (BEC) scam posing as the CFO, Diane Okafor. The sender is using an external `outlook-mail.thm` domain instead of the internal `wareville.thm` address, and the message asks for an urgent gift card purchase while keeping it secret

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/205fa23e-13c4-43a9-97e5-b51d758d7396" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/33100285-4b39-4cca-b3b1-7aab15cf4a95" />
</p>

- We see this is from TBFC IT Support. The sender address (`it-support@wareville.thm`) and the password reset link (`https://wareville.thm`) both use the official `wareville.thm` domain, and the message directly addresses McSkidy with a standard password rotation notice. Because both the sender and the destination URL match the internal domain rules, this is a legitimate email

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/c638eb94-dbe1-47ed-a376-d60d371558dc" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a3165e4e-6bb9-4214-b3fd-72dfad2b9196" />
</p>

- We can see this is a phishing scam pretending to be TBFC Cloud Drive. Both the sender address (`sales@cloud-storage-upgrade.web.id`) and the checkout link (`https://cloud-storage-upgrade.web.id`) use an external domain instead of `wareville.thm`, and the message opens with a generic `Dear Customer` greeting

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/3eca0e19-1a08-405a-850c-0bb609d79df9" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/bb951a9d-546f-4792-a163-52a4b10cf46f" />
</p>

- We can see this is a legitimate email from the TBFC IT Helpdesk. Both the sender address (`helpdesk@wareville.thm`) and the status page link (`https://wareville.thm`) use the official `wareville.thm` domain, and the message directly addresses McSkidy without asking for any login credentials or urgent action

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/53d12d99-1339-4c82-b353-2ce423b4d3e0" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/091ca1cd-0bdf-4bf9-a4c5-3398a63a49d0" />
</p>

- We can see this is a legitimate calendar invite from Alicia Moreno. Both the sender address (`alicia.moreno@wareville.thm`) and the calendar link (`https://wareville.thm`) use the official `wareville.thm` domain, and the message directly addresses McSkidy regarding a regular 1:1 catch up

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/34b6c232-d025-47af-9211-c6ecb101626c" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/b872e35b-7955-42bd-80bc-9d940164c0b2" />
</p>

- We can see this is a phishing scam pretending to be TBFC Rewards & Perks. Both the sender address (`promo@fanbundle-rewards.info`) and the redemption link (`https://fanbundle-rewards.info`) use an external `.info` domain instead of `wareville.thm`. The email also uses a generic `Dear Valued Employee` greeting and creates fake urgency by claiming the free World Cup bundle offer closes tonight

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/d399b7d3-16c3-4179-8100-cc3877d3193e" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7e065a1f-888a-4cc2-9a10-8534f95242aa" />
</p>

- We can see this is a phishing scam pretending to be TBFC Cloud Drive Billing. Both the sender address (`billing@cloud-tbfc-renew.info`) and the payment link (`https://cloud-tbfc-renew.info`) use an external `.info` domain instead of `wareville.thm`. The email also opens with a generic `Hello` greeting and uses threats of account suspension alongside an expiring discount to rush a payment

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/da5459ff-488d-4d04-89de-ea0f159fc024" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/2b3014bc-6685-4675-950d-b59f52cd1436" />
</p>

- We can see this is a phishing scam pretending to be the Google AI Talent Team. Both the sender address (`noreply-events@zoom-webinars.us`) and the interview scheduling link (`https://zoom-webinars.us`) use an unrelated `zoom-webinars.us` domain rather than an official Google domain. The email also opens with a generic `Hi there` greeting and creates fake urgency around limited interview spots for an unsolicited job offer

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a85bd6b6-3ada-4f67-b295-11343566ad30" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/996c977a-e188-4e96-a1d4-953c0ff4d92d" />
</p>

- We can see this is a phishing scam pretending to be TBFC Rewards. Both the sender address (`rewards@giftclaim-portal.biz`) and the claim link (`https://giftclaim-portal.biz`) use an external `.biz` domain instead of `wareville.thm`. The email also opens with a generic `Congratulations!` greeting and uses a 48-hour claim window to create false urgency around a fake $250 prize

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/7e50a4f7-5e07-4e06-ada0-f36e703b1340" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/cd1f3bd9-34db-4ced-ace4-198c0229a84c" />
</p>

- We can see this is a phishing scam using typosquatting and an unrealistic offer. The sender address (`townhall@warevile.thm`) is missing an "l" in `wareville.thm`, and the link points to an external `tbfc-holiday-2026.thm` domain. The email also promises the entire month of December off paid which is too good to be true and uses a Friday deadline to rush a click

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/96dac61d-99ba-4f36-8b06-4c1653eaea38" />
</p>

<p align="center">
<img width="90%" height="90%" alt="image" src="https://github.com/user-attachments/assets/a193e782-192a-458b-b1ef-995c4227b633" />
</p>

- After going through all emails we receive the flag

- Answer: `THM{wareville_mcskidy_last_line_of_defense}`
