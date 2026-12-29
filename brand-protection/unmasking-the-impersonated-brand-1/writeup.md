# Unmasking the Impersonated Brand - 1

**Category:** Brand Protection · **Points:** 100

**Provided:** A screenshot of an intercepted spam email

**Goal:** Identify the legitimate brand being impersonated

## Challenge Overview
We are given a screenshot of an intercepted spam email. The task is to examine its content,
branding, sender details and other indicators, and identify the legitimate brand it is attempting to
impersonate.
Flag format: flag{Brand_Name}, with each word capitalised and spaces replaced by underscores.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Email
Key observations:

• Sender: john.d@acrobatbrowser[.]com, a domain that uses the word “acrobat”.

• Pressure: a “48 hours only” offer of up to 60% off an annual plan.

• Link: a shortened tinyurl address that hides the real destination.

• Path: sender domain, then keyword search, then brand name.
![The email, with the sender address and shortened link boxed in red.](figure-2.png)

*The email, with the sender address and shortened link boxed in red.*

Tools used: Google Search.

## Methodology
I checked the sender’s address, john.d@acrobatbrowser[.]com, and took “acrobat” as the clue.

Searching for “acrobat” on Google returned the full product name, Adobe Acrobat.

## Getting the Flag
Writing the brand name with an underscore in place of the space gave the flag.

Flag:

flag{Adobe_Acrobat}

## Takeaways
• The sender’s domain is often the clearest clue to the brand being imitated.

• Urgency and large discounts are common pressure tactics in spam emails.

• Shortened links hide their destination, so they should not be opened directly.
