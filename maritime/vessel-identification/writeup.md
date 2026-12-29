# Vessel Identification

**Category:** Maritime · **Points:** 100

**Provided:** A short video clip of a vessel

**Goal:** Identify the vessel and find its MMSI number

## Challenge Overview
We receive a short video clip featuring a vessel. The task is to analyse the footage, identify the
vessel, and determine its Maritime Mobile Service Identity (MMSI) number.

Flag format: flag{MMSI}, where MMSI is the vessel’s identified MMSI number.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a video clip, so a clear frame is needed for searching.

• Target: the MMSI, which is listed in vessel tracking records under the ship’s name.

• Path: video frame, then reverse image search, then vessel name, then MMSI.

Tools used: reverse image search, MarineTraffic.

## Methodology
I ran a reverse image search using the clear rear parts of the ship from the clip. This showed that
the vessel is Icon of the Seas.

I then looked up its MMSI. The MarineTraffic record lists 311001178.
![The vessel record, with the name and MMSI boxed in red.](figure-2.png)

*The vessel record, with the name and MMSI boxed in red.*

Note: the YouTube link for the clip was not working at the time of writing.

## Getting the Flag
Placing the MMSI inside the flag wrapper gave the flag.

Flag:
flag{311001178}

## Takeaways
• Pick the clearest, most distinctive frame when searching from a video.

• Once the name is known, a tracking site gives the MMSI and other identifiers.

• Save key frames early, since online videos can stop working.
