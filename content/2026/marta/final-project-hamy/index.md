---
title: Final project - Hämy
date: 2026-12-09T18:34:00Z
authors:
  - Marta
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
![](/images/2026/marta/7632d82f2a0a245378be58f6.webp)

&lt;video controls playsinline preload="metadata" style="width: 100%; height: auto;"&gt;

  &lt;source src="[https://martazannoni.it/assets/images/hamy/hamy-lettura-03.mp4](https://martazannoni.it/assets/images/hamy/hamy-lettura-03.mp4)" type="video/mp4"&gt;

  The browsers do not support the video

&lt;/video&gt;

/

> “When you walk up to your computer, does the screen saver stop and the working windows reveal themselves? Does it even know if you are there? How hard would it be to change this? Is it not ironic that, in this regard, a motion-sensing light switch is “smarter” than any of the switches in the computer…?
>
> Buxton, W. Living in augmented reality: Ubiquitous media and reactive environments. Video Mediated Communication. K. Finn, A. Sellen, and S. Wilber (eds.). Erlbaum, Hillsdale, N.J, 1997.

Hämy is a kinetic desk lamp aware of the user’s presence and actions within the workspace of the desk. Rather than waiting to be manually adjusted, the lamp perceives where the user is working and dynamically directs its light to follow their hands. Hämy treats illumination as an active spatial response rather than a fixed state, shifting the burden of adjustment away from the user.

The initial idea for Hämy came from my Master’s thesis research on *responsive environments*—specifically, how spatial communication and physical interfaces can adapt automatically to the presence, identity, and behavior of the people inhabiting a space. During this project I reframed this problem from an exhibition scale down to a personal desk dimension, and explored how light can be a tool.  
At the same time, there is a thin line between user-aware objects in space and mass surveillance in the user's personal life. When an object in your closest private environment continuously reads your posture, hands, and routines, the boundary between helpful context awareness and intrusive monitoring becomes an essential design question. This is why I tried to keep everything as local as possible, but despite this intention, I still had to make the lamp send the video stream to the user's computer to be analysed.

### REFLECTION

The structure of the lamp is made of wooden rods tied with orange leather cord, with a 3D-printed base and joints. The lamp uses two boards: a Raspberry Pi W2 that sits inside the base and a XIAO ESP32S3 with a camera module mounted at the end of the horizontal arm. The Pico controls the two motors that move the lampshade, one to rotate it and one to tilt it. While, the XIAO gets the live stream and sends it to the computer through Wi-Fi. The XIAO and the motors share the power and the ground cable, while the LED uses its own cables. The cables run along the arms down into the base.

The main challenges I faced during this project came mainly from the physical prototyping rather than the coding. In particular, balancing the lamp structure was difficult given its long, thin arms and moving lampshade, which make the structure feel unstable. Also, at times, the lampshade trembles. This may be because the current motors do not provide enough torque to hold and move the head steadily. A larger capacitor might help reduce the tremor, but I didn't have time to test it.  

![](/images/2026/marta/d9e4ac2597d51267597def28.webp)

The lampshade required the most development because it has to hold the two motors and the LED ring while remaining light enough for the structure to support. Fitting these components together involved several adjustments to the 3d model. Cable routing was another challenge: the wires need to run along the arms and down into the base without restricting the lamp’s movement or adding too much weight to the structure. The day of the presentation, I couldn't understand why the lampshade was not moving much; later I discovered that the cables were too tight and they were limiting the movements.

![](/images/2026/marta/8ba7e96f67db5651697149cf.png)

I also changed the camera position from my initial sketches. I first planned to place it on the vertical arm, but its view of the desk was too narrow. Moving it to the horizontal arm gave it a clearer overview of the working area and made hand tracking easier.

The point I reached for this course is a prototype of the lamp that is a bit wobbly, but manages to follow the user's hand in real time, tracking it with the ml5.js library. The XIAO sends the video to my computer through a Wi-Fi connection; the video is processed, and the computer sends back the angle of the motors to the Pico through Bluetooth. I was not able to make the software decide which angle to assign to each motor, so I had to create a calibration. The video stream is divided into 12 cells, and for each one of them I've manually assigned the rotation angle of the motor. The software searches for where the hand is based on the grid, and sends back the pre-decided angles. This solution works but does not take into consideration possible de-calibrations of the shade position.

/

Outside of this course, I've been implementing a more intelligent brain for the lamp using Claude Code Opus 5.5, which combines real-time hand movement analysis with MediaPipe and cyclical frame analysis using gemma3:4b, which runs locally on my computer via Ollama. At the moment I reached a prototype that can also analyse what the user is doing on the desk and change the light emission based on whether the user is reading a book, using a computer, or scrolling on the phone. I've documented this part (that I consider done outside the course, since I heavily used AI coding agents) on my personal website: [https://martazannoni.it/projects/hamy.php?lang=en](https://martazannoni.it/projects/hamy.php?lang=en)

In the future I would like to do a 2.0 version of the lamp, with a steadier shape, cleaner cable management, and possibly considering using only one board to control both the camera and the motors.

![](/images/2026/marta/0a999fd8ea6b5c295d602046.webp)