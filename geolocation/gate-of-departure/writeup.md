# Gate Of Departure

**Category:** Geolocation · **Points:** 140

**Provided:** A photo of a restaurant receipt

**Goal:** Find the gate the suspect's flight departed from

## Challenge Overview
Just before the suspect boarded their flight, an image was captured near the departure gate. The
task is to examine the image, identify the airport and relevant flight details using OSINT
techniques, and determine the exact departure gate.
Flag format: the gate number inside the flag wrapper. For gate A12, the flag is flag{A12}.
![The challenge page, with the task and flag format boxed in red.](figure-1.png)

*The challenge page, with the task and flag format boxed in red.*

## Analysing the Challenge
Key observations from the receipt:

• Airport: the header reads “AAUH1 Terminal A”, and the prices are in UAE dirhams.

• Venue: the food items are Indian, which points to an Indian restaurant.

• Path: receipt, then airport, then restaurant, then its gate location.
![The receipt, with the terminal and food items boxed in red (staff name and card digits blurred).](figure-2.png)

*The receipt, with the terminal and food items boxed in red (staff name and card digits blurred).*

Tools used: web search, Zayed International Airport website.

## Methodology
Searching for “AAUH Terminal” led me to Zayed International Airport in Abu Dhabi, United Arab
Emirates.

As the food items looked Indian, I searched for Indian restaurants inside that airport, which gave
me Taste of India.

The restaurant’s page on the airport website lists its location as Pier D, Gate 43.
![The restaurant page, with its name and location boxed in red.](figure-3.png)

*The restaurant page, with its name and location boxed in red.*

## Getting the Flag
Writing Pier D, Gate 43 as a gate number gave the flag.

Flag:

flag{D43}

## Takeaways
• Receipts can reveal the airport, terminal, date and time of a visit.

• Menu items help narrow down the venue when its name is not printed.

• Official airport pages list where each outlet is, often down to the gate.
