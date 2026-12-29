# One Infrastructure, Multiple Scams - 1

**Category:** Fraud · **Points:** 200

**Provided:** The IP address 89.163.212.34

**Goal:** Find the fake furniture shop hosted on the same server

## Challenge Overview
We are investigating a suspected fraudulent server used for brand impersonation, traced to the IP
address 89.163.212.34. The task is to find another suspicious online shop on it that impersonates a
popular furniture retailer.
Flag format: flag{example.com}, without www., http:// or https://.
![The challenge page, with the question and flag format boxed in red.](figure-1.png)

*The challenge page, with the question and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a single server IP address.

• Target: the domain of a shop posing as a furniture retailer.

• Path: IP address, then reverse IP lookup, then hosted domains, then the impersonating shop.

Tools used: ViewDNS.info (Reverse IP Lookup).

## Methodology
I ran a reverse IP lookup for 89.163.212.34 on viewdns.info. It listed two domains on the server,
hoffnergermany.de and vinshopgermany.de, both of which I treated as suspicious.

Of the two, hoffnergermany.de imitates the name of the furniture retailer Höffner.
![The reverse IP results, with the IP address and matching domain boxed in red.](figure-2.png)

*The reverse IP results, with the IP address and matching domain boxed in red.*

## Getting the Flag
Placing the domain inside the flag wrapper gave the flag.

Flag:

flag{hoffnergermany.de}

## Takeaways
• A reverse IP lookup can uncover related websites on the same server.

• Domains that add words to a brand name are a common sign of impersonation.

• Sharing a server alone does not prove two sites have the same operator.
