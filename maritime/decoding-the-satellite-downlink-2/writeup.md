# Decoding the Satellite Downlink - 2

**Category:** Maritime · **Points:** 300

**Provided:** Details of the telemetry panel and a date and time

**Goal:** Find the uplink signal strength received at 15:04:29 on 2026-10-22

## Challenge Overview
Mission control has received telemetry from an amateur satellite’s transceiver subsystem (Beacon
6 – TRS). During a high-elevation pass, the primary Earth station sent an emergency uplink to the
satellite. The task is to find the Onboard Receiver Signal Strength panel on its telemetry dashboard
and read the uplink power received at 15:04:29 on 2026-10-22.

Flag format: flag{VALUE} with the unit; a value of 25.1 dBm gives flag{25.1_dBm}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations:

• Starting point: the satellite from Part 1, catalogue number 98194 (CPSAT).

• Target: one reading from the signal strength panel at an exact time.

• Path: catalogue number, then SatNOGS page, then telemetry dashboard, then the reading.

Tools used: SatNOGS DB, SatNOGS Telemetry Dashboard.

## Methodology
The number 98194 led me to the CPSAT page on SatNOGS, which links to its telemetry
dashboard.
![The SatNOGS page, with the satellite and dashboard link boxed in red.](figure-2.png)

*The SatNOGS page, with the satellite and dashboard link boxed in red.*

On the dashboard I opened the Onboard receiver signal strength panel and narrowed the time
range to 15:04:20 – 15:04:30 UTC on 2026-10-22. It showed a single point at 15:04:29, reading
-104.5 dBm.
![The panel, time range and reading boxed in red.](figure-3.png)

*The panel, time range and reading boxed in red.*

## Getting the Flag
Writing the value with its unit, joined by an underscore, gave the flag.

Flag:

flag{-104.5_dBm}

## Takeaways
• SatNOGS links a satellite’s database entry to its public telemetry dashboard.

• A narrow time range makes a single reading easy to isolate.

• Check the dashboard’s time zone; this one was set to UTC.
