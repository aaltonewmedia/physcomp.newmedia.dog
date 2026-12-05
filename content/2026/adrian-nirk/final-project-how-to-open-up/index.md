---
title: "Final project: HOW TO OPEN UP"
date: 2026-12-07T14:13:00Z
authors:
  - Adrian Nirk
image: /images/2026/adrian-nirk/45935c5413adf91b494d501a.jpeg
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
{{< youtube 3GfNFVNkW9M >}}

*How to Open Up* is an interactive artwork centred on an odd DVD player with an anxious soul of its own. Having modified its body in solitude, it is aching for human presence — but will you show it the gentleness it asks for?

![](/images/2026/adrian-nirk/ebf061934377ea07be972f6e.jpeg)

We are used to technology bending to our will: lights turn on by flicking a switch, the oven only heats up when we want it to, and the TV screen stays black until we are in the mood for a film. Over time, this notion of human control has been progressively eroded by smart devices; with alien algorithmic systems bombarding us with unwarranted notifications, spam emails and soulless slop. And yet this begs the question: What if the devices in our immediate environment were able to react to us on their own terms? How would they perceive us?

*How to Open Up* utilises a distance sensor contained within the housing of an old Sony DVD player to sense how people approach it. A slow, careful approach may result in the device overcoming its fear of human contact; opening up and revealing the eponymous CD contained within. On the other hand, sudden, unexpected movements cause the DVD player to slam shut and panic. As it shakes its drive back and forth with wariness, LEDs provide visual cues on the device’s internal state and how it perceives the presumed user; providing feedback on the user’s approach. The difficult process of opening up is further emphasised by the moving laser assembly on top the DVD player, revealing a piece of machinery that the average user will never see.

# Reflection

As described in my [project proposal](https://physcomp.newmedia.dog/2026/adrian-nirk/final-project-proposal-shy-robot/), the idea for this project came to me out of my love for old technology and physical media. I therefore began my process by scouring various electronics donation boxes and second-hand shops for used electronic devices that I could use as both a container for my custom electronics and as the centrepiece of the visitor’s attention. I eventually got lucky, finding this Sony DVD player at Kierrätyskeskus. In accordance with my own principles, I chose a device which is widely available and of low interest to collectors (the DVD player in question only had RGB output) so as to not further any shortages with my own project.

![](/images/2026/adrian-nirk/49c517136b48a602735c61b6.jpeg)

I began by disassembling the device into its individual components, which turned out to be a rather straightforward process. The more interesting part, however, was figuring out how the actual drive itself worked mechanically and electronically: I recorded footage to help me understand the motions the drive assembly goes through while it was still attached to the main control circuit. After disconnecting it, it was up to me to discover how to drive the different motors contained in the DVD player, and what timings would be needed for various actions. This certainly made me a gain a new appreciation for the kind of engineering and design that goes into making these consumer devices.

![](/images/2026/adrian-nirk/40df7e47c581f0aca8201858.jpeg)

At this time, I also noticed the rather strange-looking assembly that moves the laser head, which reads the CD/DVDs inserted into the drive. I decided to bring it out into the open (and top of the player) to provide a rough contrast to the sleek case containing the rest of the electronics.

Aside from some minor chip-related hiccups, building the custom motor control circuit was fairly straightforward, although it required a lot of trial and error. Cable management also became an issue: I would certainly choose to work on a protoboard rather than a breadboard for a permanent project to minimise the risk of flimsy cables becoming loose and disconnected. At this point, I also began working on the code for the project, which was still quite short at this point.

![](/images/2026/adrian-nirk/9cf06f11b37490084e8915b8.jpeg)

While was waiting for the final parts to arrive, I next worked on integrating the distance sensor (the key to interactivity) into the project. Initially, I simply taped it to the outside of the case, which provided me with the ability to create some basic states and link those to various actions of the drive and laser head motors. I also used this time to come up with ideas for how I could use LEDs to provide visual cues to visitors of the artwork. Rather than drilling holes into the case as I had originally planned, I decided to add a small LED ring to the head assembly to mostly preserve the appearance of the DVD player.

![](/images/2026/adrian-nirk/ccd4991eca05f4c274e8d697.jpeg)

The main challenges arose in conjunction with the arrival of the parts.

The first challenge was integrating the new, smaller distance sensor board. I had previously removed the PCB containing the front buttons and infrared receiver, which left a hole which I planned to use for the distance sensor.

However, space constraints within the case itself resulted in the sensor being placed further away from the opening than I had expected. As this resulted in erroneous readings, I had to narrow the field of view down quite a bit. Testing with friends revealed that it was a bit unclear where exactly the distance was being measured from, so I added goggly eyes in an attempt to make this a bit more clear. If I had had more time to prototype, I would have likely tried to further modify the case, or otherwise integrated the distance sensor into the laser head assembly, since this (and the drive itself) were generally revealed to be the perceived focal points during testing.

The second challenge was related to the integration of the LEDs (Adafruit NeoPixel Jewels) into the project. I had originally planned to integrate an LED matrix into the drive tray itself. However, I was unable to find a reliable way to mount the board while still ensuring operation of the drive mechanism itself. Therefore, this LED board was relegated to the head assembly as well, and I decided to use it as a sort of “traffic light”, proving feedback to visitors on how their approach is being perceived in terms of speed (i.e. whether it is too high, or whether the device has noticed that the visitor has come to a standstill). I would have loved to add more interactivity to the device itself, i.e. by adding capacitive touch sensors in various locations, but this was not possible due to time constraints.

![](/images/2026/adrian-nirk/4812c1e36154c831bb4a811a.jpeg)

One final challenge was writing the code for the device, which is available [here](https://gist.github.com/007Cat24/aeb2276ce80027b9faa0061bc194bd3c).

 I had seriously underestimated the effort involved in writing code that controls a real-time system, both because of the various timings that need to be taken into account, but also fine-tuning various values to match the real world. To give one example, adding a decorative disc resulted in additional load on the disc drive motor, which meant that I had to conduct further testing and modification to get the drive to fully close again. The coding was therefore the most frustrating part of the project, although I am happy with the final outcome, even if it smaller in scope than I had originally planned.