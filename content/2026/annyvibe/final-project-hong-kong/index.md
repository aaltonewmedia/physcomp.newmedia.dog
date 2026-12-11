---
title: Final Project-Hong Kong
date: 2026-12-11T12:46:00Z
authors:
  - annyvibe
image: /images/2026/annyvibe/Final/33c7da0e5baa45b37e507cf3.png
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
## Monsoon / 季候風

*A miniature Hong Kong, played live*

### Description

Monsoon is a small audio-visual performance inspired by The Weeknd's song "Hong Kong". It recreates a little Hong Kong street inside a clear acrylic hood, where projected visuals, neon street lights and a moving tram turn the scene into a night-time memory of the city.

The performance is played live with a handmade wireless controller. Its knobs and spinning discs light up the street, drive the tram, switch between scenes and bring wind and afterimages into the visuals. The visuals are built in TouchDesigner, while an ESP32 in the controller and a Raspberry Pi Pico in the installation connect the physical scene to the screen.

The work has three parts.

**The installation.** A laser-cut acrylic base holds a street printed on paper, a building and a small tram. Above it, a three-sided acrylic hood (two sides and a top) frames the scene, and the open back is covered with mesh fabric. Inside the base, a Raspberry Pi Pico 2 W on a custom board drives a 120-LED WS2812 strip and a NEMA 17 stepper motor through a TMC2209 driver. The motor pulls a GT2 belt under the base top, and the tram is connected to the belt through a slot cut along its track, so it travels along the street.

![](/images/2026/annyvibe/Final/d25fc3bc28b145d7e74cb196.jpg)

**The controller.** A laser-cut acrylic box with four rotary encoders (turn and press), four latching buttons and two spinning CD discs. A Seeed XIAO ESP32-S3 reads all the inputs through two 74HC4051 multiplexers and sends them over Wi-Fi as OSC messages. The Pico runs its own Wi-Fi access point, so the controller talks to both the installation and TouchDesigner without any cable between them.

![](/images/2026/annyvibe/Final/eb6b6111e72e9135203c0d01.jpg)

![](/images/2026/annyvibe/Final/de09091770446f3e7cd29e9e.jpg)

**The visuals.** TouchDesigner plays a timeline synced to the song. It opens with an intro of "HONG KONG / 香港" jump-cutting in red, white and grey on black, with an old DV look. Then come video scenes (a taxi ride, rain on glass over a street, a Wong Kar-wai-style smear). The Faye Wong sample section is the emotional peak: three thermal-imaging-style scenes cut on the beat, ending with a flashback.

![](/images/2026/annyvibe/Final/33c7da0e5baa45b37e507cf3.png)

![](/images/2026/annyvibe/Final/7bd5beffc7deae032c840930.png)

![](/images/2026/annyvibe/Final/86fd95c68b9c8547cd7cbd46.png)

![](/images/2026/annyvibe/Final/3e8b3501032554923611f1e3.png)

![](/images/2026/annyvibe/Final/dc2aac1d1a703f1844533dd8.png)

![](/images/2026/annyvibe/Final/9c47ae88e7adef3c05789234.png)

During the performance:

- One button starts the music and the show.
- The first knob turns the street lights on. Turning right goes from warm light to brighter warm light, then switches to colourful neon and keeps getting brighter. Pressing it switches the lights on or off.
- The second knob switches between visuals.
- The third knob drives the tram, one step per click, left or right.
- The fourth knob degrades the image like an old tape and sets the intensity of the effects.
- The two discs control the wind and the afterimages on screen. The faster you spin them, the stronger the effect.

The controller was designed to use every input, but this version uses only some of them.