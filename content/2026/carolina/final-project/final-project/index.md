---
title: "Final Project: \"It came to me in a dream\""
date: 2026-12-10T15:09:00Z
authors:
  - Carolina Cardoso
image: /images/2026/carolina/finalProject/be146a7b6476bcb92550d53b.png
bgimage: ""
showBgImage: true
showComments: true
heroStyle: background
draft: false
---
![](/images/2026/carolina/finalProject/9871eb5c9763371a2e6d0526.jpg)

![](/images/2026/carolina/finalProject/f8460fa4ce0bb5b0e486fff2.jpg)

##   
The hills I had to hike through

It is common to hear a creative say they are unable to sleep, restlessly tossing and turning, haunted by the thing they do best: the act of creating. I am no exception to this rule, and being in a position where creativity is at the root of my education makes it so I can’t escape it. It is safe to say, however, that to me sleeplessness is irrelevant if it serves as proof of my ability to imagine. 

This project explores how the movement and temperature changes produced by restless sleeping can be translated to visual and musical outputs. This documentation is of the work as it was presented in class, but I will further explore and develop this work during the winter break and possibly even later on. The project presented is a prototype for the final exploration. I aim to re-record it in January with the development made in the meantime.

### Hill 1: What project would fulfill me? How do I start it?

Throughout the development of this project I lost many hours of sleep. Starting a free project in an academic context is unfamiliar to me, I am used to there being restrictions and, even when these aren’t strict, they are commonly the starting point of my work. Having to traverse this undiscovered route of freedom in the topics I am most proficient in, creative and physical computing, caused an unusual amount of fear of not creating something I’m proud of. Moreover, I now have a previously unthinkable amount of resources at my disposal. 

These factors culminated in the first (and most difficult) hill I had to hike through: 

> ***What project would fulfill me? How do I start it?***

### Hill 2: If not that, what now?

For quite some time my main fascination has been the way humans think, learn and communicate their thoughts and how the environment they inhabit changes these processes. So, during the summer, after being recommended a video essay about Divine Machinery, I found myself researching this topic in my free time. This aesthetic movement intersects perfectly with my interests, and would fit with a project related to physical and creative computing. I wrote my first Project Proposal with this topic in mind, but quickly changed my mind after deciding to save this topic for when I feel fully comfortable with my knowledge of the tools I now have at my disposal. 

After working so much for a discarded concept, the second hill approached: 

> ***If not that, what now?***

I decided to develop the new concept by reflecting on which parts of the concept I had just set aside I wanted to work on the most. Knowing the topics of the classes this project was part of, I settled on two vague objectives to keep:

1. Interaction translated to sound.
2. Discomfort.

### Hill 3: How do I make this work?

It was in the restlessness, sleeplessness and overall agitation I found myself in that I came up with the foundation for this exploration. During a particularly active night, I couldn't help but wonder: “If I could externalise the melodies my mind composes while tossing and turning, would this music lull me to sleep, or would it continue to keep me awake?”. Working with this topic would allow me to follow both of the objectives I had set. 

The final hill revealed itself through the dissipating fog of confusion: 

> ***How do I make this work?***

## Sensing and Translating

### Brainstorming

A lot of the brainstorming for this project was done on either pages of my sketchbook or the nearest piece of paper I could find near me when I didn’t have my sketchbook with me. 

The project’s setup consists of a mattress wired to detect movement and a projector pointed in its direction. Due to the project naturally involving a lot of fabric, I first thought of working with conductive fabric and/or possibly conductive thread. Using the values produced by moving the existing bedsheets would be the ideal method of detection for the project and I aim to understand how it can be done in the next stages of development.

At the start of this process the goals I had in mind for the visual and musical translations were:

- To play around with the idea of being half-awake and the surreal feeling of falling in and out of sleep.
- To explore ambient music as the genre of music that creates the perfect environment for me (and many others) to relax, and sometimes even fall asleep. 
- To take into account the setting this would take place in, the bedroom, when creating the translations.

![](/images/2026/carolina/finalProject/274821bf3b93dfb93bc8d423.jpg)

### Tools and Technology

There were two main softwares I wanted to explore for the computational art part of the project:

- PlugData — Used to create the music.
- Touchdesigner — Used to create the visuals.

Having worked with Processing for several years, I decided to challenge myself by exploring different software. Although I had not used PlugData in quite some time, I was still familiar with its environment. It also offered the advantage of being well suited to OSC communication, alongside a wide range of learning resources. My experience with TouchDesigner was much more limited, but recent enough for me to feel comfortable incorporating it into the project. Choosing to work with these relatively unfamiliar tools was also a deliberate effort to become more confident using them and expand the range of software I could apply in future projects.

For the physical detection of movement, which was handled through Arduino IDE before being transmitted to the other software, I planned a circuit using:

- 4 Force-Sensitive Resistors
- 1 Grid Eye Infrared Array Breakout AMG8833.

![](/images/2026/carolina/finalProject/ac726ed33eeaca4f1a8c61a9.jpg)

![](/images/2026/carolina/finalProject/99c0d5026c5e045f6cdf5ed4.jpg)

I had to make sure the force-sensitive resistors would work as intended, so I did some initial tests. I found out they worked perfectly when nested between a fitted sheet and the mattress. The image below is of my first successful test with the force-sensitive resistors.  

![](/images/2026/carolina/finalProject/6b62e7fecf0f41932f809842.jpg)

The temperature sensor placement logic was later on changed, the temperature sensor working best when placed on the side wall and facing the center of the bed instead of the ceiling. The following images are of the setup for the final recording.

![](/images/2026/carolina/finalProject/1852d384dfdee7d0c37bdbdd.jpg)

![](/images/2026/carolina/finalProject/1dc3046728043dd3fd4a8f42.jpg)

### The controller

To facilitate my work with sound I modelled, 3D printed and built a controller to simulate the mattress I would use for the final demonstration video.

This structure was made to fit the four force-sensitive resistors and included a potentiometer I used as a placeholder for the final temperature detection.   

![](/images/2026/carolina/finalProject/c63bf6dfd0a8b2761943b099.jpg)

I ended up coding a Processing sketch that would aid with visualizing the various values changing and serve as a mid-point in the OSC communication. Ideally TouchDesigner would also be receiving the OSC information and using it for the visuals. Unfortunately, due to me only being able to record the demonstration video outside of campus, where my computer would not be able to run so many things at once, the projected visuals are a recorded video of the TouchDesigner project. This is how the final structure for communication between softwares looks like, versus what it will look like when I re-record it:  

![](/images/2026/carolina/finalProject/8ecdc0d1b7e1a27a7f6b6b2d.png)

Here are some frames taken from a video ([LINK](https://drive.google.com/file/d/1usBf940x3O3YGVmWZ9S-hDBDsjckGY4W/view?usp=drive_link)) of me using the controller to show what changes in value sound like in PlugData:

![](/images/2026/carolina/finalProject/1d2ff9e7da387273b6cbceee.png)

![](/images/2026/carolina/finalProject/ab0df41ee725fd63706e922d.png)

### PlugData

My biggest difficulty with this section of the project was using the time I had left efficiently while still maintaining my code structure organised. The first prototypes of the PlugData sketch were built entirely using the built-in functionalities of the software which, despite them being accessible, gave me a hard time when it came to organising them visually. Because I hadn’t used PlugData in a while, keeping the code from getting visually overwhelming was detrimental to me focusing on what really mattered: the music. The images below show my first PlugData sketches:

![](/images/2026/carolina/finalProject/725a61cbcd88fcfc0423a238.jpg)

While searching for libraries that could help me with this issue I found Automatonism ([LINK](https://www.automatonism.com/)). This library allowed me to explore what I wanted for the project (oscillators, step-sequencers, etc…) while maintaining my code as far away from visually confusing as I could.  

![](/images/2026/carolina/finalProject/d5b66d30016d8ef4d5ea0cf2.jpg)

### TouchDesigner

As previously mentioned, the TouchDesigner visuals ultimately did not rely on OSC communication. As a result, I had to develop visuals that could remain coherent with the sound while operating independently of the values being read by the sensors and resistors. To reinforce the surreal, half-awake concept, I created a web-scraping system that randomly retrieved images from Wikimedia (using Python and BeautifulSoup4) and processed them through pixel-relocating objects and other visual effects. This approach was intended to reflect how, in the space between dreaming and waking, the brain can perceive concepts, images and sounds in a more abstract, fragmented and distorted way.  

![](/images/2026/carolina/finalProject/547aae4ecd3aa72b93d84805.png)

Here are some frames of the visuals used for the recoding ([LINK](https://drive.google.com/file/d/19Alqw5GMs9B9roac724lZ8AKH55B2Chq/view?usp=sharing)):  

![](/images/2026/carolina/finalProject/901a8ce9bd527505fce62a77.png)

![](/images/2026/carolina/finalProject/ba58e3f572b7f09f52dd98d3.png)

![](/images/2026/carolina/finalProject/a301b54d803df5a15bd81235.png)

![](/images/2026/carolina/finalProject/be146a7b6476bcb92550d53b.png)

![](/images/2026/carolina/finalProject/e6f44ea03b9dd9c6e09e693e.png)

![](/images/2026/carolina/finalProject/83e27915b45e79f5c90d1a98.png)

##   
  
The final video

([LINK](https://drive.google.com/file/d/1v4JCkjz6c4XJpiTgUebSXQOd6r4UgD2N/view?usp=drive_link))

![](/images/2026/carolina/finalProject/c20c43fbd0c834b736daf0a3.png)

![](/images/2026/carolina/finalProject/49916a019b0476ce3d50d4d4.png)

![](/images/2026/carolina/finalProject/d67af069bce80abe916f67bf.png)

![](/images/2026/carolina/finalProject/40655f4a30df58c3b1c7dc13.png)

![](/images/2026/carolina/finalProject/364555cc67520b1361784ad7.png)

![](/images/2026/carolina/finalProject/888b698e2e70f66a4e87cfb9.png)

##   
Final thoughts

Throughout this documentation, I have mentioned my intention to continue developing this project on several occasions. This does not mean I am unhappy with the results I have achieved, I feel quite the opposite. It comes from how motivated I am to take the project further, to give it a greater sense of structure and completeness. I value the time and effort it took to reach a conceptual direction I am genuinely proud of, and I believe the project has the potential to grow into something even greater. Furthermore, the challenges I faced along the way have helped me realise that I am capable of much more than I initially thought when I started these classes.  

> I am still surrounded by unfamiliarity in every possible direction, but the fog is slowly losing density. I found immense relief in understanding I am capable of creating despite not being given restrictions on what I’m meant to create.