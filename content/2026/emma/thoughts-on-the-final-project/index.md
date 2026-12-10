---
title: Thoughts on the final project
date: 2026-12-10T17:27:00Z
authors:
  - Emma
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
**Prior to this course, I had no experience in working with electronics, and some time had passed since my creative coding course. I knew I was in for a challenge, but I wanted to immerse myself in something completely new. My final project was an idea I was excited about. It consisted of two parts: a thermal receipt printer continuously printing out text and a paper shredder destroying all that was being written.**  

!\[\](/images/2026/emma/ea31f737acadc81863981650.jpg)

**With Matti's assistance, I got the thermal receipt printer working as intended. The wiring was simple enough. The receipt printer communicated with the Pico using the RX/TX pins. For power, I used a USB charger that was modified to provide exactly 9 V using a special circuit board. The trickiest part turned out to be the code. I needed to print every line of text upside down, so that a gallery visitor could easily read the text as it was being printed out. Online forums spoke of an existing command in the thermal printing library called "upsideDownOn()", which did not work for my older Adafruit printer. What did work was sending the printer ASCII protocol commands specified deep within the manual. The lines of text also needed to be reordered and read from the last to the first, since every line was flipped individually. I used a string variable to do this.**

**Unfortunately, disaster struck as I was supposed to start work on the paper shredder: my laptop broke and I lost all my code files. I had to redo some of my work on a borrowed laptop, and by the time I was where I left off before this unfortunate series of events, I had very little time to work on the second portion of my project, the much more complex part.**

**The paper shredder would have two axles with blades for cutting paper. I needed a stepper motor to spin the axles. This required a configuration on a pre-designed circuit board that I unfortunately had too little time to study and understand the components of. I directly followed instructions I was given but had very little idea of what the Pico and different components were actually controlling. In the end, I was unable to work the motor on my own. The stepper motor just wouldn't turn on, even though an LED indicated that electricity was running through the circuit board. I am unsure whether this was due to incorrect code or something wrong with the physical connections.**

**It always feels vulnerable to document so-called "failures". My final project turned out to be too ambitious for the time I had to work on it, especially because I was learning as I went. The very basics of circuits and the most commonly used components were covered in the first half of the period, but in the back-half of the course, I experienced a persistent feeling of being lost.  Specifically, I struggled with trying to apply things I did not yet understand. This, and an abundance of unfamiliar technical terms and procedures made following internet-sourced instructions difficult.**

**I feel sad that I could not bring my idea to life fully. At the same time, I am glad I tried to do something challenging, even though it did not turn out how I wanted it to. The project still serves as a good jumping off point, if I want to continue working on an installation involving computing.**