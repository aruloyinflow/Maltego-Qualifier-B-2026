# Tracing Vessel Identity Across Flag Changes - 5

**Category:** Maritime · **Points:** 200

**Provided:** A vessel documented by Ukraine’s Defence Intelligence

**Goal:** Find the program ID for maritime shadow fleet designations

## Challenge Overview
Ukrainian intelligence monitors merchant vessels suspected of sanctions circumvention, weapons
transportation and illicit cargo operations in support of Russia. The vessel under investigation is
documented by Ukraine’s Defence Intelligence agency (ГУР МО України). The task is to find the
program identifier it uses for maritime shadow fleet sanctions designations.

Flag format: flag{PROGRAM_ID}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the tanker from the earlier parts, IMO 9299898.

• Target: the identifier tied to the listing by ГУР МО України, not those of other countries.

• Path: vessel profile, then the Ukraine sanctions entry, then its Program ID.

Tools used: OpenSanctions (opensanctions.org).

## Methodology
On the same OpenSanctions page, I opened the Ukraine entry in the Sanctions table, where the
authority is ГУР МО України.

Its details show the Program ID UA-WS-MARE, with war-sanctions.gur.gov.ua as the program
URL.
![The Ukraine sanctions entry, with the authority row, Program ID and program URL boxed in red.](figure-2.png)

*The Ukraine sanctions entry, with the authority row, Program ID and program URL boxed in red.*

## Getting the Flag
Placing the Program ID inside the flag wrapper gave the flag.

Flag:

flag{UA-WS-MARE}

## Takeaways
• Sanctions entries can carry internal program codes that are visible only in the expanded details.

• Choose the entry from the authority named in the question, as a vessel can have many.

• The listed program URL points to the original source for checking an aggregated record.
