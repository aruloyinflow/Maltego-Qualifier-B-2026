# Tracing Vessel Identity Across Flag Changes - 4

**Category:** Maritime · **Points:** 200

**Provided:** The tanker's sanctions and management background

**Goal:** Find the Commerce Manager appointed on 21 March 2026

## Challenge Overview
After the UK sanctioned the UAE-based operator Radiating World Shipping Services LLC in
December 2023, the tanker’s management was restructured through newly established shell
companies. The task is to identify the entity, marked as a “Person of Interest”, that took the role of
“Commerce Manager” on 21 March 2026.

Flag format: flag{Entity_Name}, with the name exactly as in the source and spaces replaced by
underscores.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the tanker from the earlier parts, IMO 9299898.

• Target: one role (Commerce Manager) with one start date (21 March 2026).

• Path: vessel profile, then linked entities, then role and start date.

Tools used: OpenSanctions (opensanctions.org).

## Methodology
On the same OpenSanctions page used in Part 3, I went to the Linked from section, where
Radiating World Shipping Services LLC is listed.

The same table shows Lundavrex Portalis Ltd, a Person of Interest, as commerce manager
from 2026-03-21. It is also listed as owner from that date.
![The linked entities, with the former operator and the commerce manager boxed in red (captain’s name](figure-2.png)

*The linked entities, with the former operator and the commerce manager boxed in red (captain’s name*
blurred).

## Getting the Flag
Writing the name exactly as shown, with underscores for spaces, gave the flag.

Flag:

flag{Lundavrex_Portalis_Ltd}

## Takeaways
• Linked-entity tables show how a vessel’s managers and owners change over time.

• Match both the role and the start date, since several entities can share a date.

• New companies appearing after sanctions are worth tracing, though this alone does not prove
  evasion.
