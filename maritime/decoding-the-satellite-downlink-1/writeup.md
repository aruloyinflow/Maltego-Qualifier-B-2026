# Decoding the Satellite Downlink - 1

**Category:** Maritime · **Points:** 200

**Provided:** A text file with two lines of numbers

**Goal:** Find the modulation scheme and symbol rate of the downlink

## Challenge Overview
We are investigating satellite communication systems and have recovered a file about a satellite’s
digital downlink. The task is to identify the modulation scheme and symbol rate it uses to transmit
its primary AX.25 packets.
Flag format: flag{Modulation type_symbol rate}, for example flag{ABC_1234}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the File
Key observations:

• Content: two numbered lines in the two-line element (TLE) format, which describes a satellite’s
  orbit.

• Identifier: both lines carry the catalogue number 98194. The file itself gives no modulation
  details.

• Path: TLE data, then web search, then satellite listing, then its mode.
![The contents of the file, with the catalogue number boxed in red.](figure-2.png)

*The contents of the file, with the catalogue number boxed in red.*

Tools used: Google Search, Libre Space Community forum.

## Methodology
I did not know what the text meant, so I searched all of it on Google. This led to a thread on the
Libre Space Community forum where the numbers could be found.

The thread’s table lists temporary NORAD ID 98194 as CPSAT, on 437.265 MHz, with the mode
BPSK 9600 (plus CW).
![The forum table, with the launch title and the matching row boxed in red.](figure-3.png)

*The forum table, with the launch title and the matching row boxed in red.*

## Getting the Flag
Joining the modulation type and symbol rate with an underscore gave the flag.

Flag:

flag{BPSK_9600}

## Takeaways
• Searching unfamiliar data as it is can reveal what it refers to.

• The catalogue number in a TLE links orbit data to a particular satellite.

• Amateur satellite community pages list downlink frequencies and modes.
