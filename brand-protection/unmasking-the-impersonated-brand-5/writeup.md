# Unmasking the Impersonated Brand - 5

**Category:** Brand Protection · **Points:** 300

**Provided:** The domain from the earlier parts

**Goal:** Find the curve name and intermediate CN of the ECDSA leaf certificate

## Challenge Overview
Analysts found evidence that the operator used an automated ACME client to set up a dual-stack
TLS configuration. The task is to examine the elliptic-curve (ECDSA) leaf certificate issued by Let’s
Encrypt, and find the curve named in its Public Key Info and the Common Name (CN) of the
intermediate CA that issued it.

Flag format: flag{CurveName_IntermediateCN}, with hyphens and spaces replaced by
underscores and capitalisation kept.
![The challenge page, with the two questions and flag format boxed in red.](figure-1.png)

*The challenge page, with the two questions and flag format boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the Let’s Encrypt entries in the crt.sh results from Part 3.

• Narrowing: two entries have CN E1 and two have CN R3; the question asks for the ECDSA
  one.

• Path: crt.sh entry, then leaf certificate details, then issuer CN and curve.

Tools used: crt.sh (Certificate Transparency search).

## Methodology
From the crt.sh results I opened entry 12839959454, one of the E1 entries. Its summary reads
Leaf certificate.

The issuer CN is E1. The Subject Public Key Info shows a 256-bit EC key, with ASN1 OID
prime256v1 and NIST curve P-256. I tried the NIST name as the flag and it was accepted.
![The leaf certificate, with its type, issuer CN and curve name boxed in red.](figure-2.png)

*The leaf certificate, with its type, issuer CN and curve name boxed in red.*

## Getting the Flag
Replacing the hyphen in P-256 with an underscore and adding the CN gave the flag.

Flag:

flag{P_256_E1}

## Takeaways
• A certificate’s details show its key type, curve and issuing intermediate.

• prime256v1 and P-256 name the same curve, so try the other if one is rejected.

• Check the summary line to tell a leaf certificate from a precertificate.
