---
title: ARISS SSTV Events
description: Receive images from ISS SSTV events.
tags:
  - events
date: 2026-12-03
aliases: []
draft: false
---

<!--
HOW TO USE THIS TEMPLATE
1. In Obsidian: create a new note, give it a good file name (it becomes the URL),
   then run "Templates: Insert template" from the command palette (Ctrl/Cmd+P) and pick "Guide Page".
   Or just copy this file's contents into a new note in the right folder.
2. Fill in the frontmatter above:
   - title: what readers see. Defaults to the file name if removed.
   - description: one short sentence.
   - tags: lowercase, use "/" for hierarchy (e.g. band/2m, mode/ft8, license/technician).
   - aliases: other names for this page, e.g. [Two Meter Band, 2 meters]. Old URLs listed here redirect.
   - draft: true hides the page from the site. Change to false (or delete the line) to publish it.
3. Replace the example sections below and delete this comment.
   (HTML comments like this one are not shown on the site.)
-->

## Overview

[ARISS-USA](https://ariss-usa.org/) holds events where the International Space Station broadcasts images encoded as audio using SSTV. This audio can be received and converted back into images. 
## Key facts

| Item          | Value                                        |
| ------------- | -------------------------------------------- |
| Frequency     | Varies, see ARISS social media announcements |
| License class | None required (receive only)                 |
| Common modes  | FM, Robot 36 encoding                        |

## How to

1. Check ARISS-USA's social media pages to see if there is an event coming up soon. If there is, the frequency information will be provided on the post. 
2. Utilize a satellite tracking website such as [https://www.amsat.org/track/](https://www.amsat.org/track/ "https://www.amsat.org/track/") to determine when the ISS will pass over your local area. 
	1. High angles of elevation are best for passes (90 degrees would be directly vertical).
3. Install an SSTV decoder on your phone, or plan to record the audio during the pass to decode later.
4. At the time of the pass, bring a radio with an appropriate antenna and go to an open area, such as the top of an open parking garage. 
	1. Clear passes can be received with just an HT antenna, but a yagi antenna appropriate for the band is better. 
5. Set your frequency to just above the transmission frequency to account for Doppler effect. 
	1. For example, if the event is on 437.550MHz, you may want to start at 437.560MHz at the beginning of the pass. (This is from trial and error rather than math calculations; feel free to do the math.)
6. Point the antenna in the direction of where the ISS is at the time of the pass, and listen. Keep tracking the ISS location across the sky. 
7. Listen for the sound of an SSTV transmission. If you hear it but with a lot of noise, try rotating the antenna or adjusting the frequency to account for Doppler effect. 
	1. There are usually gaps between transmissions rather than having constant sound; refer to the social media post for more details on how often the SSTV sounds are broadcast. 
8. Use your decoder to decode the audio into an image in real time, or record the audio to decode it later. 
9. Throughout the duration of the pass, continue lowering the frequency due to Doppler effect. 
	1. If the event is on 437.550MHz, you may want to end around 437.542 MHz by the end of the pass. (Again, this is from trial and error rather than math calculations; feel free to do the math.)

> [!warning]
> If you're using a Yagi antenna or anything else with an exposed driven element, be aware to not touch it if you are transmitting as you can get RF burns. 

## Images

Here's an example of an SSTV transmission received by Synton members during an event.

![[Pasted image 20261203190524.png]]
## See also

- Wikipedia: [SSTV]([https://www.arrl.org](https://en.wikipedia.org/wiki/Slow-scan_television))
