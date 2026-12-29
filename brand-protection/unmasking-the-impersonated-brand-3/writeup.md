# Unmasking the Impersonated Brand - 3

**Category:** Brand Protection · **Points:** 200

**Provided:** The domain acrobatbrowser[.]com

**Goal:** Find the date of the mass certificate issuance

## Challenge Overview
Continuing the investigation of acrobatbrowser[.]com, the task is to examine its certificate issuance
history and determine the exact date on which a mass certificate issuance occurred across multiple
Certificate Authorities (CAs).
Flag format: flag{DD.MM.YYYY}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the domain from Parts 1 and 2.

• Target: a single date shared by certificates from several CAs.

• Path: domain, then certificate transparency records, then the common start date.

Tools used: crt.sh (Certificate Transparency search).

## Methodology
I searched acrobatbrowser[.]com on crt.sh.

All seven results had the same Not Before date, 2024-04-24. They came from three CAs: Let’s
Encrypt (four), Google Trust Services (one) and Sectigo (two).
![The crt.sh results, with the search, Not Before dates and issuers boxed in red.](figure-2.png)

*The crt.sh results, with the search, Not Before dates and issuers boxed in red.*

## Getting the Flag
Writing that date as DD.MM.YYYY gave the flag.

Flag:

flag{24.04.2024}

## Takeaways
• Certificate Transparency logs give a dated history of a domain’s certificates.

• Many certificates from different CAs on one day can mark when a site’s infrastructure was set
  up.

• Separate crt.sh entries can include precertificates, so the entry count may exceed the number of
  certificates issued.
