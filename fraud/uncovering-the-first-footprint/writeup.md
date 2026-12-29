# Uncovering the First Footprint

**Category:** Fraud · **Points:** 100

**Provided:** The suspicious website www.secure-xrp.com

**Goal:** Find the earliest date the domain had a presence online

## Challenge Overview
We are investigating a suspected fraudulent website, www.secure-xrp.com, which promotes a
cryptocurrency hardware wallet called “Secure XRP Stax”. Its operators use Cloudflare to conceal
the site’s infrastructure. The goal is to establish the earliest date the domain had a presence online.
Flag format: the date as day, month and four-digit year, separated by dots: flag{DD.MM.YYYY}.
![The challenge page, with the question and flag format boxed in red.](figure-1.png)

*The challenge page, with the question and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: only the website’s address.

• Limitation: domain registration records give limited information, and Cloudflare hides the
  infrastructure.

• Path: the mention of a “secure website” points to TLS certificate records, then the certificate’s
  start date.

Tools used: crt.sh (Certificate Transparency search).

## Methodology
I searched the website’s URL on crt.sh. It returned a certificate for www.secure-xrp.com, issued
by GlobalSign, with a Not Before date of 2023-10-02. This was the earliest date I found.
![The crt.sh result, with the Not Before date boxed in red.](figure-2.png)

*The crt.sh result, with the Not Before date boxed in red.*

## Getting the Flag
Writing that date as DD.MM.YYYY gave the flag.
Flag:

flag{02.10.2023}

## Takeaways
• Certificate Transparency logs can show when a domain first received a TLS certificate.

• These records stay searchable even when a site sits behind Cloudflare.

• Not Before is when a certificate becomes valid, so treat it as the earliest evidence found, not
  proof of the launch date.
