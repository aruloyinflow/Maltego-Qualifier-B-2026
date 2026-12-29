# Behind the Ransom Note - 1

**Category:** Dark Web · **Points:** 100

**Provided:** A ransom note linked to a suspected ransomware incident

**Goal:** Identify the responsible threat group

## Challenge Overview
The investigation team has obtained a ransom note linked to a suspected ransomware incident, but
the group responsible is unknown. The task is to analyse the note and identify the group’s name.

Flag format: flag{Group_name}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Ransom Note
Key observations:

• Content: the note says the network is encrypted and demands payment, but does not name the
  group.

• Lead: it gives a Tor contact address, hxxp://supp24yy…qnzxid[.]onion, which is a unique
  indicator.

• Path: onion address, then threat intelligence lookup, then group name.
![The ransom note, with the onion address boxed in red.](figure-2.png)

*The ransom note, with the onion address boxed in red.*

Tools used: VirusTotal.

## Methodology
I searched the onion address on VirusTotal. The Tor site itself was not needed.

In the Community tab of the URL report, a comment identified it as BlackMatter ransomware.
![The VirusTotal report, with the searched address and the comment boxed in red.](figure-3.png)

*The VirusTotal report, with the searched address and the comment boxed in red.*

## Getting the Flag
Placing the group name inside the flag wrapper gave the flag.

Flag:

flag{BlackMatter}

## Takeaways
• Contact addresses in ransom notes are strong indicators for identifying a group.

• VirusTotal community comments can add context that detection results do not show.

• Public lookups avoid the risk of visiting a threat group’s site.
