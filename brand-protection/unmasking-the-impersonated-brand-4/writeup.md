# Unmasking the Impersonated Brand - 4

**Category:** Brand Protection · **Points:** 200

**Provided:** The domain from the earlier parts

**Goal:** Find the CA and intermediate CN behind the lone precertificate

## Challenge Overview
Continuing the investigation, the task is to examine the domain’s Certificate Transparency records
around its Cloudflare Universal SSL setup. Sectigo and Let’s Encrypt completed both precertificate
and leaf certificate steps, while another Certificate Authority appears to have left only a
precertificate. The goal is to identify that organisation and the Common Name (CN) of the
intermediate CA that signed it.

Flag format: flag{Organization_IntermediateCN}, with spaces replaced by underscores and the
original capitalisation kept.
![The challenge page, with the key details and flag format boxed in red.](figure-1.png)

*The challenge page, with the key details and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the crt.sh results for acrobatbrowser[.]com from Part 3.

• Elimination: Sectigo and Let’s Encrypt are ruled out by the description.

• Path: list the CAs, remove those two, then read the remaining issuer’s details.

Tools used: crt.sh (Certificate Transparency search).

## Methodology
The crt.sh results show three CAs. After removing Sectigo and Let’s Encrypt, only Google Trust
Services was left, with a single entry where the others have two or more.

Its issuer field reads organisation Google Trust Services LLC and CN GTS CA 1P5.
![The crt.sh results, with the Google Trust Services entry boxed in red.](figure-2.png)

*The crt.sh results, with the Google Trust Services entry boxed in red.*

## Getting the Flag
Joining the organisation name and the CN, with underscores for spaces, gave the flag.

Flag:

flag{Google_Trust_Services_LLC_GTS_CA_1P5}

## Takeaways
• The issuer name in a certificate record gives both the CA organisation (O) and the intermediate’s
  CN.

• A lone entry from one CA, where others have pairs, can point to a precertificate with no logged
  leaf.

• A missing leaf in these logs does not prove the certificate was never issued.
