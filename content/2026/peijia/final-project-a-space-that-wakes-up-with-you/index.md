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
## 1. Project Overview

*A Space That Wakes Up With You* is an interactive website that responds to human presence. The main idea is that the website behaves differently depending on the distance between a person and the computer. When nobody is nearby, the website enters a sleeping state. As someone approaches, the space gradually wakes up and becomes more active. I wanted this interaction to feel like the digital environment is becoming aware of someone's presence.

## 2. Interaction and Experience

The project uses a distance sensor to detect how close a person is to the computer. When the distance is greater than 800 mm, the website stays in sleep mode. When someone comes closer than 200 mm, it reaches its fully active state. Between these distances, the visual elements change gradually rather than switching suddenly between two states.

![](/images/2026/peijia/588fe38a42d83599cb11f64f.jpg)

The background changes from dark blue to orange as the person approaches. The clouds become larger and move more actively, while the rain animation becomes denser and faster. I use interpolation with `lerp()` in p5.js to create smooth transitions. This allows the website to respond to different distances continuously.

![](/images/2026/peijia/ec1f9db964de81fad82f992d.jpg)

There is also an LED strip behind the screen. Its colour changes from dark blue to orange according to the same presence data. 

![](/images/2026/peijia/a69ec2a65fb94a0e968a972f.jpg)

![](/images/2026/peijia/748d99356b3243538fbcc2e1.jpg)

A moving light animation becomes more visible as the person approaches. I also added a gesture sensor, which detects left and right hand movements. These gestures change the direction of the moving light, allowing the interaction to extend beyond the website and into the physical environment.

![](/images/2026/peijia/e0b2d438b762ba8aa26688da.jpg)

In addition to the presence-based interaction, the website includes a sound creation feature. There are five clouds on the screen, each with four beat markers underneath. Users can select a cloud and a beat, record their own voice through a microphone, and assign the recording to that beat. When the background music reaches the selected beat, the recording plays automatically along with the music. This gives users a way to create their own sound combinations.

![](/images/2026/peijia/84a79a7228174ea2f234ce82.jpg)

## 3. Technical Implementation

The physical components include a Raspberry Pi Pico 2 W, a VL53L1X distance sensor, an APDS-9960 gesture sensor, and a WS2812B LED strip.

The distance sensor measures the distance between the person and the computer. The Pico reads the sensor data and sends it to the website through USB serial communication. On the website, I use the Web Serial API with JavaScript and p5.js to receive and process the distance information.

The same presence data controls both the visual changes on the website and the LED strip. The gesture sensor is used separately to detect hand movements and control the direction of the LED animation.

For the sound interaction, I use p5.js and audio recording functionality to let users record and play their own sounds in sync with the background music.

## 4. Challenges and What I Learned

One of the biggest challenges was getting all the hardware and software to work together. I had some problems with the sensor connections, serial communication, and LED strip, so I had to check and adjust my code several times.

I also realised that switching directly between sleep mode and active mode felt too sudden. I wanted the website to respond more naturally, so I used `lerp()` to make the visual changes gradual. Through this process, I learned more about working with sensors, Arduino, JavaScript, and connecting physical input with digital interactions.

## 5. Reflection

During this project, I became interested in the idea that a website does not always have to wait for someone to click or interact with it directly. It can also respond to someone's physical presence.

I wanted to create a space that feels like it slowly wakes up when someone approaches. By combining the website with the LED strip, I could also extend this experience beyond the screen and into the surrounding environment.

I would still like to improve some of the interactions, but I am happy that I could turn this idea into a working project.