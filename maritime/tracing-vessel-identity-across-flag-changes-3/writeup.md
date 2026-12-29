# Tracing Vessel Identity Across Flag Changes - 3

**Category:** Maritime · **Points:** 200

**Provided:** A 2005-built tanker sanctioned by the EU and Switzerland

**Goal:** Find the first country to sanction it and the IMO resolution cited

## Challenge Overview
A tanker built in 2005 was designated by both the European Union and Switzerland in December
2024 for deceptive and irregular shipping practices. The task is to identify the vessel, find the
country that first imposed sanctions on it, and find the IMO General Assembly resolution cited as
the basis for the EU and Swiss designations.

Flag format: flag{Country_Name_Resolution_Identifier}, for example
flag{Example_Country_A.1234(56)}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations:

• Starting point: the tanker traced in Parts 1 and 2, IMO 9299898.

• Targets: two facts, the first sanctioning country and a resolution code.

• Path: IMO number, then OpenSanctions profile, then its description.

Tools used: OpenSanctions (opensanctions.org).

## Methodology
The vessel’s OpenSanctions profile ties IMO 9299898 to the names Palara, Range Vale, Turbo
Voyager and Pelagos One.
![The OpenSanctions profile, with the previous names and IMO number boxed in red.](figure-2.png)

*The OpenSanctions profile, with the previous names and IMO number boxed in red.*

I searched the description for “2024” to find the relevant text. It states that the United Kingdom
sanctioned the tanker on 17 October 2024 for transporting Russian oil or oil products. The EU and
Switzerland followed on 17 and 23 December 2024, citing IMO General Assembly Resolution
A.1192(33).
![The description, with the sanctions dates and resolution boxed in red.](figure-3.png)

*The description, with the sanctions dates and resolution boxed in red.*

## Getting the Flag
Joining the country name and the resolution code with underscores gave the flag.

Flag:

flag{United_Kingdom_A.1192(33)}

## Takeaways
• OpenSanctions brings names, identifiers and sanctions history together on one profile.

• Compare designation dates to work out which authority acted first.

• Sanctions on a ship and on its operator are separate, so check which the question asks about.
