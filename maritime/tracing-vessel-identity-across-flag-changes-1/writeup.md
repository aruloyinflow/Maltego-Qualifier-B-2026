# Tracing Vessel Identity Across Flag Changes - 1

**Category:** Maritime · **Points:** 100

**Provided:** A photograph of a tanker

**Goal:** Find the current MMSI and the two flags used as “Range ****”

## Challenge Overview
Using a photograph of a vessel, the task is to investigate its identity and ownership history,
determine its current MMSI number, and identify the two flag states it operated under while named
“Range ****”. Only flags that are consistent across records count, and annotations on a flag are
ignored.

Flag format: flag{MMSI_Flag1_Flag2}, with the flags in alphabetical order and capitalised.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations:
• Starting point: a photo of a tanker whose hull reads “PELAGOS ONE”.

• Identifiers: names, flags and MMSI numbers can change, but the IMO number stays with the
  ship.

• Path: photo, then vessel name, then IMO number, then former name and its flags.
![The provided photograph, with the name on the hull boxed in red.](figure-2.png)

*The provided photograph, with the name on the hull boxed in red.*

Tools used: reverse image search, MarineTraffic, AIS identity records, Splash247.

## Methodology
A reverse image search identified the ship as Palara. MarineTraffic listed Palara with IMO 9299898
and current MMSI 667002277.
![The MarineTraffic record, with the name, IMO and MMSI boxed in red.](figure-3.png)

*The MarineTraffic record, with the name, IMO and MMSI boxed in red.*

Following the IMO number showed that the ship was previously named Range Vale. AIS identity
records under that name and IMO list the flags Comoros and Zimbabwe.
![Range Vale records for IMO 9299898, with the flags boxed in red.](figure-4.png)

*Range Vale records for IMO 9299898, with the flags boxed in red.*

Searching for Range Vale led to a Splash247 article that names the same two flags. It describes
them as false registrations, and says the same of the current Sierra Leone flag.
![The Splash247 article, with the headline and flag history boxed in red.](figure-5.png)

*The Splash247 article, with the headline and flag history boxed in red.*

## Getting the Flag
Placing the current MMSI first, followed by the two flags in alphabetical order, gave the flag.

Flag:

flag{667002277_Comoros_Zimbabwe}

## Takeaways
• The IMO number is the reliable way to follow a ship through name and flag changes.

• Cross-checking AIS records with news reporting confirms a flag history.

• A flag shown in AIS data is not proof of a genuine registration.
