# Unmasking the Impersonated Brand - 2

**Category:** Brand Protection · **Points:** 100

**Provided:** The counterfeit domain identified in Part 1

**Goal:** Find the associated IPv4 address ending in 181

## Challenge Overview
Using the counterfeit domain identified previously, the task is to investigate its passive DNS
records, analyse the DNS history and find the associated IPv4 address that ends in 181.

Flag format: flag{IPv4_Address}, written as x_x_x_x with each dot replaced by an underscore.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: acrobatbrowser[.]com, the sender domain from Part 1.

• Target: one IPv4 address, identified by its ending, 181.

• Path: domain, then passive DNS records, then matching address.

Tools used: VirusTotal.

## Methodology
I searched acrobatbrowser[.]com on VirusTotal and opened the Relations tab.

Under Passive DNS Replication there were two addresses. The second, 172.67.182.181, ends in
181. The page also shows the domain flagged as malicious by 10 of 92 vendors.
![The VirusTotal report, with the domain and matching address boxed in red.](figure-2.png)

*The VirusTotal report, with the domain and matching address boxed in red.*

## Getting the Flag
Replacing each dot in the address with an underscore gave the flag.

Flag:

flag{172_67_182_181}

## Takeaways
• Passive DNS records show the addresses a domain has resolved to.

• An earlier finding, such as a sender domain, can be the starting point for infrastructure analysis.

• This address is in a Cloudflare range, so it may not be the site’s real server.
