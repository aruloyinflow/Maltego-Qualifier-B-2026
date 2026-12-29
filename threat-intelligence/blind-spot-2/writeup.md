# Blind Spot - 2

**Category:** Threat Intelligence · **Points:** 200

**Provided:** The malware analysis report from Part 1

**Goal:** Find the IP address and port of the RAT communication channel

## Challenge Overview
Following the earlier investigation, analysts captured an outbound TLS handshake started by an
impostor process communicating with a Command-and-Control (C2) server. The task is to examine
the network activity in the analysis report and identify the destination IPv4 address and port used
for the Remote Access Trojan (RAT) channel.

Flag format: flag{IP_Port}, with every dot in the address replaced by an underscore and an
underscore before the port. For example, x.x.x.x on port 0000 is written as flag{x_x_x_x_0000}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the analysis report for the file hash from Part 1.

• Target: a destination address together with its port, not the address alone.

• Path: report, then network activity, then contacted addresses with ports.

Tools used: jaffacakes118.dev analysis report, CTF submission page.

## Methodology
In the network activity section of the jaffacakes118.dev report, I found ten contacted IP address
entries. Five of them included a port number, so I submitted these one by one. The fourth,
31.6.11[.]228 on port 7777, matched the flag.
![The contacted addresses, with the matching IP and port boxed in red.](figure-2.png)

*The contacted addresses, with the matching IP and port boxed in red.*

## Getting the Flag
Replacing the dots with underscores and adding the port gave the flag.

Flag:
flag{31_6_11_228_7777}

## Takeaways
• A better approach next time: look first at unusual ports. Here 7777 stood apart from the
common ports 53, 80 and 443.

• Match each connection to the process that made it, where the report shows this.

• Trying candidates one by one works only when the checker allows several attempts.
