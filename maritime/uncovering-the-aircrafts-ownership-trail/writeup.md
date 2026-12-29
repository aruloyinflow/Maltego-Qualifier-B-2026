# Uncovering the Aircraft’s Ownership Trail

**Category:** Maritime · **Points:** 300

**Provided:** A text file of encoded data

**Goal:** Find the owner name shared with the records of N292AF

## Challenge Overview
We are investigating an aviation case and receive a file of seemingly unreadable, encoded data.
The task is to extract meaningful information from it, trace the aircraft’s ownership, and identify one
name under “Other Owner Names” that is also listed as a co-owner of the aircraft registered as
N292AF.

Flag format: flag{OWNER_FULL_NAME}. The owner’s name is submitted exactly as it appears in
the registry record, including any suffix such as a title, in uppercase, with spaces replaced by
underscores.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the File
Key observations:

• Encoding: the file holds only dots, dashes and slashes, which is Morse code.

• Content: once decoded, it gives an ICAO24 address and a repeated ADS-B message.
![The Morse code from the provided file.](figure-2.png)

*The Morse code from the provided file.*

Tools used: morsecode.world, ADS-B Exchange, FAA Registry (registry.faa.gov).

## Methodology
I decoded the Morse code on morsecode.world. The text gave the aircraft’s hex code, A7AC49,
along with the message 8DA7AC49203B5E74046820875D43. This is an aircraft identification
message (type code 4), and its callsign field reads N594AF.
![Decoded output with the ICAO24 hex code boxed.](figure-3.png)

*Decoded output with the ICAO24 hex code boxed.*

I searched for the aircraft on ADS-B Exchange and found its registration, N594AF, a Pilatus PC-24.
![Aircraft record linking hex A7AC49 to N594AF.](figure-4.png)

*Aircraft record linking hex A7AC49 to N594AF.*

I then looked up both N594AF and N292AF on the FAA Registry and compared the owner names.
DAVIDSON THOMAS N TRUSTEE appeared for both.
![Other Owner Names for N594AF, with the shared name boxed.](figure-5.png)

*Other Owner Names for N594AF, with the shared name boxed.*
![Other Owner Names for N292AF, with the same name boxed.](figure-6.png)

*Other Owner Names for N292AF, with the same name boxed.*

## Getting the Flag
Writing the name in uppercase with underscores gave the flag.

Flag:
flag{DAVIDSON_THOMAS_N_TRUSTEE}

## Takeaways
• Recognise the encoding first; dots and dashes point straight to Morse code.

• An ICAO24 hex code links a signal to a specific aircraft and its registration.

• Comparing registry records of two aircraft can reveal a shared owner.
