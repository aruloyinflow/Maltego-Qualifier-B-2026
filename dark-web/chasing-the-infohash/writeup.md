# Chasing the InfoHash

**Category:** Dark Web · **Points:** 200

**Provided:** A defanged Telegram URL linked to a suspected threat group

**Goal:** Find the InfoHash of the 1.6 TB torrent named NIA

## Challenge Overview
A collection of threat intelligence reports contains a URL associated with a suspected threat group:
hxxps://t[.]me/RHouseNews. The task is to investigate the URL, identify the group, explore the
publicly documented BitTorrent metadata linked to its activities, and retrieve the InfoHash of a
torrent named “NIA” of about 1.6 TB.

Flag format: The flag is the torrent’s 40-character InfoHash inside the flag wrapper: flag{InfoHash}.

## Analysing the Challenge
Key observations from the description:

• Starting point: a Telegram channel name, “RHouseNews”, which hints at the group.

• Target: a torrent identified by its name (NIA) and size (1.6 TB).

• Path: URL, then group name, then torrent metadata, then InfoHash.

Tools used: Google Search, WatchGuard Ransomware Tracker, RansomLook.io.

## Methodology
Searching the URL on Google led me to WatchGuard’s ransomware tracker, which gave the
group’s name: RansomHouse. The Telegram channel itself was not needed.
I then searched for the group on RansomLook.io and found the torrent listed as nia, 1.6 TB, with
the group tag ransomhouse. Its InfoHash begins with 4d527d1f and ends with e1e5a7.
![The group search, the matching torrent and its shortened InfoHash, boxed in red.](figure-1.png)

*The group search, the matching torrent and its shortened InfoHash, boxed in red.*

## Getting the Flag
Placing the full InfoHash inside the flag wrapper gave the flag. It is masked here because it points
to leaked data.

Flag:
flag{4d527d1f…e1e5a7}

## Takeaways
• Trackers can answer questions about threat groups without visiting their channels or leak
sites.

• An InfoHash identifies a torrent precisely, so match both name and size before using it.

• Investigate metadata only; downloading leaked files is unnecessary and risky.
