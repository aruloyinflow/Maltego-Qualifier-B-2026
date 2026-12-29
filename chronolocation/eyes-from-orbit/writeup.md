# Eyes From Orbit

**Category:** Chronolocation · **Points:** 100

**Provided:** A satellite image of an area linked to an incident in October

**Goal:** Identify the company or industry targeted in the attack

## Challenge Overview
An incident occurred in October, and satellite imagery captured the area associated with it. The
task is to analyse the imagery, investigate the incident using publicly available information, and
identify the company or industry targeted.
Flag format: flag{Test}, where Test is the targeted company. The first letter is capitalised and
spaces are replaced with underscores.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a satellite image showing a thick black smoke plume in a desert industrial area.

• Target: the company or industry attacked in an October incident.

• Path: satellite image, then reverse image search, then news report, then target name.
![The satellite image, with the smoke plume boxed in red.](figure-2.png)

*The satellite image, with the smoke plume boxed in red.*

Tools used: reverse image search, The Guardian.

## Methodology
I ran a reverse image search on the satellite image, which returned many websites using it.

From the results I opened an article on theguardian.com. Its image shows the same scene, and the
caption identifies the site as the Saudi Aramco refinery south of Riyadh, pictured on 3 October
after a suspected Houthi attack.
![The matching image in The Guardian, with the company name boxed in red.](figure-3.png)

*The matching image in The Guardian, with the company name boxed in red.*

## Getting the Flag
Writing the company name with an underscore in place of the space gave the flag.

Flag:

flag{Saudi_Aramco}

## Takeaways
• Reverse image search is a quick way to tie an unlabelled satellite image to a real event.

• News captions often give the location, date and target of an image.

• Compare landmarks such as roads and the smoke plume to confirm two images show the same
  scene.
