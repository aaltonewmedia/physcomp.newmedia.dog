---
title: Final project:A Space That Wakes Up With You
date: 2026-12-08T19:26:00Z
authors:
  - peijia
image: /images/2026/peijia/748d99356b3243538fbcc2e1.jpg
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
This project explores how a website can respond to human presence and create a more

physical and interactive digital experience.

The website changes its visual atmosphere according to how close a person is to the

computer. When nobody is nearby, it enters a sleep mode. As someone approaches, the

website gradually becomes more active, as if it is waking up and becoming aware of the

person's presence.

To achieve this, I use a distance sensor connected to a Raspberry Pi Pico 2W. The sensor

measures the distance between the person and the computer in millimetres. The Pico sends

this information to the website through USB serial communication, using the Web Serial API

in JavaScript and p5.js.

The website has three levels of activity based on distance. When the distance is greater than

800 mm, it enters sleep mode. When someone comes closer than 200 mm, it reaches its fully

active state. Between these distances, the visual elements change gradually. I use lerp() to

create smooth transitions instead of simply switching between two states.

Several visual elements respond to the person's presence. The background gradually

changes from dark blue to orange. The clouds become larger and move more actively. I also

created a rain animation, where both the number and speed of raindrops increase as

someone approaches. There are around 100 raindrops in sleep mode and up to 1000 in the

fully active state. If the sensor stops sending data for two seconds, the website gradually

returns to sleep mode.

Behind the screen, an LED strip connected to the Pico responds to the same distance data.

Its colour changes from dark blue to orange, while a moving light animation becomes more

visible as the person approaches. This extends the interaction beyond the computer screen

and connects the digital website with the physical environment.

I also use an APDS-9960 gesture sensor to detect left and right hand movements. These

gestures control the direction of the moving light on the LED strip. Moving a hand to the right

makes the light move to the right, while moving it to the left reverses its direction.

Besides responding to physical presence, the website also allows users to create their own

sound combinations. There are five clouds on the screen, and each cloud has four beat

markers underneath it. The markers follow the rhythm of the background music, which plays

at 98 BPM. Users can select a cloud and one of its beats, record their own voice through a

microphone, and save the recording to that specific beat. When the music reaches the

selected beat, the recorded voice plays automatically in sync with the background track.

Through this project, I wanted to explore how digital interfaces can feel more alive and

responsive to the people around them. Rather than treating a website as something that only

reacts to direct clicks or keyboard input, I wanted to experiment with a website that can

sense someone's presence and gradually change its behaviour. The combination of distance

sensing, gesture interaction, visual animation, LED lighting and sound recording creates a

connection between the physical and digital spaces.