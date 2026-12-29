# Instagram Real Identity Hunt

**Category:** Trust & Safety · **Points:** 142

**Provided:** Instagram profile ID 53217660376

**Goal:** Find the date the profile picture was updated

## Challenge Overview
We are tasked with investigating a suspicious Instagram account suspected of impersonating
another person. Starting from the profile ID 53217660376, the goal is to find the exact date on
which the account’s profile picture was updated.
Flag format: The flag is the date written as day, month and four-digit year, separated by dots:
flag{DD.MM.YYYY}.
![The challenge page, with the profile ID and question boxed in red.](figure-1.png)

*The challenge page, with the profile ID and question boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a numeric profile ID, so the username has to be found first.

• Target: the date of the profile picture, which the profile page does not display.

• Path: profile ID, then username, then image file, then its server headers.

Tools used: miniwebtool.com, browser DevTools (Network tab).

## Methodology
I searched the profile ID on miniwebtool.com, which gave me the username @iqrashrarti.
![Username lookup for the profile ID (profile photo blurred).](figure-2.png)

*Username lookup for the profile ID (profile photo blurred).*

I opened the profile picture in a new tab, opened DevTools, went to the Network section and
refreshed the page. In the image request’s Headers, the Last-Modified field read Sun, 22 Feb
2026 15:43:14 GMT.
![The Last-Modified header of the profile image (photo blurred).](figure-3.png)

*The Last-Modified header of the profile image (photo blurred).*

## Getting the Flag
Writing that date as DD.MM.YYYY gave the flag.

Flag:
flag{22.02.2026}

## Takeaways
• HTTP headers hold useful metadata that the web page itself does not show.

• Last-Modified records when the file on the server changed, which is a good indicator of an
upload date.

• A numeric profile ID is a stable starting point, even if the username changes.
