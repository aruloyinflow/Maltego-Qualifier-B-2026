# The Brewery Trail - 2

**Category:** Geolocation · **Points:** 200

**Provided:** A video of the target travelling on 25 September 2026

**Goal:** Find the one-hour window in which the video was recorded

## Challenge Overview
Following The Brewery Trail - 1, a new video shows the target travelling on 25 September 2026.
The task is to analyse the footage, determine when it was recorded and give the matching
one-hour window in local time (CEST).
Flag format: the start and end hour with AM or PM. A video recorded at 8:25 AM gives
flag{8_9_AM}.
![The challenge page, with the task and time window rules boxed in red.](figure-1.png)

*The challenge page, with the task and time window rules boxed in red.*

## Analysing the Footage
Key observations:

• Location: the first part’s flag, flag{lamot_congress_and_heritage_center}, places the target in
  Mechelen, Belgium.

• Scene: the video is filmed from a moving train and passes a platform shelter in bright sunshine
  under a clear blue sky.

• Path: location, then sunlight clues, then a likely time window.
![A frame from the video, with the sunlit platform shelter boxed in red.](figure-2.png)

*A frame from the video, with the sunlit platform shelter boxed in red.*

Tools used: the provided video and visual analysis of the sunlight.

## Methodology
I took the location from the flag for The Brewery Trail - 1, which my teammate had captured.

Instead of calculating the sun’s position with SunCalc, I used the sunlight in the footage as a hint
and tried time windows, starting with 12 PM to 1 PM.

## Getting the Flag
The first window I tried, 12 PM to 1 PM, was accepted.

Flag:

flag{12_1_PM}

## Takeaways
• Earlier parts of a challenge series can supply the location for later ones.

• Lighting can narrow down a likely time of day before any calculation.

• A tool such as SunCalc, with the exact spot and date, would be a way to verify the time from
  shadows.
