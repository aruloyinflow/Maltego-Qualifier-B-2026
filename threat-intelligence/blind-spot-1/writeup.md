# Blind Spot - 1

**Category:** Threat Intelligence · **Points:** 200

**Provided:** A file hash (SHA-256)

**Goal:** Find the directory excluded from Windows Defender

## Challenge Overview
A team is investigating a suspected cyberattack, and the only initial pivot point is a file hash. An
analyst finds that suspicious executables placed in one directory were ignored by Windows
Defender. The task is to study the available malware analysis data and process tree, and find the
exact directory excluded from protection.

Flag format: flag{Excluded_Directory_Path}, using the string exactly as it appears in the analysis
report, with its original casing, spelling and path format.
![The challenge page, with the hash, task and flag format boxed in red.](figure-1.png)

*The challenge page, with the hash, task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a SHA-256 hash, which can be searched in public malware reports.

• Clue: Windows Defender ignored a directory, so look for a command that adds an exclusion.

• Path: hash, then analysis report, then process tree, then command line.

Tools used: Google Search, jaffacakes118.dev analysis report.

## Methodology
I searched the hash on Google, which returned many results. Among them, this analysis report on
jaffacakes118.dev had what I was looking for.

Its process tree showed powershell.exe (PID 4000) running this command:
 powershell -NoProfile -Command "Add-MpPreference -ExclusionPath \"C:\ProgramData\""

Add-MpPreference -ExclusionPath tells Windows Defender to skip scanning the given location,
here C:\ProgramData.
![The PowerShell process and its command line, boxed in red.](figure-2.png)

*The PowerShell process and its command line, boxed in red.*

## Getting the Flag
Placing the excluded path from the report inside the flag wrapper gave the flag.

Flag:
flag{C:\ProgramData\}

## Takeaways
• A file hash is a strong pivot: public sandbox reports often describe what the file does.

• Check the process tree for PowerShell commands that change security settings.

• Unexpected Defender exclusions are worth investigating during incident response.
