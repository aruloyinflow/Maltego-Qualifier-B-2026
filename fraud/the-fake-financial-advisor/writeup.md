# The Fake Financial Advisor

**Category:** Fraud · **Points:** 100

**Provided:** The profile photo used by the “advisor”

**Goal:** Find the TV channel the person in the photo hosts for

## Challenge Overview
A grandmother has been encouraged to invest in cryptocurrency by someone calling himself
Antony Smith, a “financial advisor” with a professional-looking profile picture. The task is to show
that the photo belongs to someone else, a TV host, and to find the channel that person works for.
Flag format: the challenge gives flag{first_last}, with the channel name joined by underscores.
![The challenge page, with the question and flag format boxed in red (face blurred).](figure-1.png)

*The challenge page, with the question and flag format boxed in red (face blurred).*

## Analysing the Challenge
Key observations from the description:

• Starting point: a single profile photo; the name Antony Smith is only what the “advisor” claims.

• Target: the TV channel of the person actually in the photo.

• Path: photo, then reverse image search, then real name, then channel.
![The provided photo (face blurred).](figure-2.png)

*The provided photo (face blurred).*

Tools used: Yandex reverse image search, page translation.

## Methodology
I ran a reverse image search on Yandex, which found several websites carrying this photo.

I opened the first result, the graduates page on ostankino-school.ru.
![Yandex results, with the first matching site boxed in red (faces blurred).](figure-3.png)

*Yandex results, with the first matching site boxed in red (faces blurred).*

Translating the page to English showed that the person is Gleb Kudryavtsev, a host of live
broadcasts on the “Music of the First” channel.
![The translated profile, with the name and channel boxed in red (face blurred).](figure-4.png)

*The translated profile, with the name and channel boxed in red (face blurred).*

## Getting the Flag
The English name, flag{Music_of_the_First}, was rejected. The channel name as written on the
original Russian page, Музыка Первого, was accepted.
![The original Russian text, boxed in red (face blurred).](figure-5.png)

*The original Russian text, boxed in red (face blurred).*

Flag:

flag{Музыка_Первого}

## Takeaways
• A genuine-looking profile picture proves nothing; scammers can use a real person’s photo.

• Yandex reverse image search can surface Russian-language sources for a photo.

• If a translated answer is rejected, try the name in its original language.
