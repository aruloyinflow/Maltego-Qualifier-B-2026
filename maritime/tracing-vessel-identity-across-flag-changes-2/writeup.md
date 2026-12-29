# Tracing Vessel Identity Across Flag Changes - 2

**Category:** Maritime · **Points:** 100

**Provided:** Tanker IMO 9299898 and its sanctions background

**Goal:** Find the UK sanctions identifier assigned to the vessel

## Challenge Overview
Restrictions have been imposed on the tanker with IMO 9299898, starting with the United Kingdom
in October 2024 and followed by the European Union, Switzerland and Canada. The task is to find
the identifier that the UK Foreign, Commonwealth & Development Office (FCDO) assigned to the
vessel under the GB-RUS sanctions programme.

Flag format: flag{Identifier}, in uppercase as shown in the source.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the IMO number 9299898, the same vessel traced in Part 1.

• Target: the UK identifier, not those of other jurisdictions.

• Path: IMO number, then web search, then UK Sanctions List entry, then Unique ID.

Tools used: web search, UK Sanctions List (GOV.UK).

## Methodology
I searched the words “sanctions”, “imo” and “9299898”, which led me to the vessel’s entry on the
UK Sanctions List.

The entry is titled Turbo Voyager and falls under the Russia (Sanctions) (EU Exit) Regulations
2019, designated on 17 October 2024. Its Unique ID is RUS2239.
![The UK Sanctions List entry, with the vessel name, regime and Unique ID boxed in red.](figure-2.png)

*The UK Sanctions List entry, with the vessel name, regime and Unique ID boxed in red.*

## Getting the Flag
Placing the Unique ID inside the flag wrapper gave the flag.

Flag:

flag{RUS2239}

## Takeaways
• Searching by IMO number finds records even when a vessel is listed under a different name.

• Official government sanctions lists are the primary source for identifiers.

• Each authority can use its own reference, so match the one the question asks for.
