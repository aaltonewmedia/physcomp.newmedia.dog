---
title: Final Project
date: 2026-12-10T16:27:00Z
authors:
  - Jin
image: /images/2026/jin/8ef30a1d15dc3e5b7c2dd0cc.jpg
showBgImage: true
showComments: true
heroStyle: background
draft: false
---
# LITTLE CLIMBER

![7439d38547403a34771a106c12c0d24.jpg](/images/2026/jin/9b4104408396ea33bd00ca36.jpg)

## / Project Overview

Little Climber is an experimental climbing game that explores body coordination, balance, and the relationship between physical and virtual experiences.

the player interacts with the game through **four rotary encoders** and **a physical balance board.** Each rotary encoder controls one limb of the virtual character, while the balance board allows the player to influence the character's balance through their own body movements.

## / Inspiration &amp; Concept

I was inspired by the climbing game [Klifur](https://www.klifur.games/), which made me think about the differences between physical and virtual experiences. When a physical activity is translated into a computer game, the virtual experience doesnt necessarily need to follow the limitations of reality. It can introduce new rules, movements, and possibilities that make a familiar activity feel unfamiliar again.

## / Interaction

The interaction consists of two main components: a handheld controller and a balance board.

The four rotary encoders are arranged according to the four limbs of the character. Turning an encoder moves the corresponding limb, and stopping at a reachable climbing hold allows the character to grip it.

The player can also shift their weight on the balance board to influence the character's balance.

Although moving our own limbs is usually something we do without consciously thinking about it, controlling each limb individually through a physical interface makes coordination a conscious and sometimes surprisingly difficult task.

![f2e091c9eff7d9957dfef88553443e4.jpg](/images/2026/jin/3fcb22892a4522ec2263a4d5.jpg)

## / Design &amp; Development

In my initial prototype, I used **4 bananas** as capacitive touch inputs, each representing one limb of the virtual character. **A separate potentiometer** was used to control the rotation angle of the selected limb. The idea was to select a limb by touching a banana with one hand while adjusting its angle with the other.

However, during the initial testing, one of testers mentioned that performing two different actions with two hands at the same time was confusing. This made me reconsider whether limb selection and rotation could be combined into a single physical input. I replaced the bananas and the potentiometer with **4 rotary encoders**, each corresponding to one limb of the character.

Initially, the player needed to **press** an encoder to select a limb and then rotate it to control its movement. I later simplified the interaction further by removing the need to press the encoder. Turning an encoder directly moves the corresponding limb, while stopping allows the character to attempt to grip a climbing hold.

I wanted the difficulty to come from coordinating the virtual body, rather than from understanding how to use the controller.

## / Technical Implementation

The game was developed in JavaScript using Matter.js for physics simulation and inverse kinematics (IK) for character movement.

The hardware system consists of 2 Raspberry Pi Pico 2 W. One is connected to four illuminated rotary encoders, while the other is connected to an MSA311 accelerometer mounted on the balance board.

The communication system was designed so that the balance board transmits its tilt data wirelessly over Wi-Fi using UDP. The main controller communicates with the computer through USB.

One of the main technical challenges was connecting the physical inputs to the virtual character's movements in a way that felt responsive and understandable. This required experimentation with both sensor data and the game's movement, balance, and gripping mechanics.

**Software:** JavaScript, Arduino IDE

**Hardware:**

- Raspberry Pi Pico 2 W × 2
- Illuminated rotary encoders × 4
- MSA311 accelerometer
- A balance board
- Prototype circuit boards and laser-cut plywood

**Communication:** USB serial and UDP over Wi-Fi

![c21ef3c7172c37e85de9734e3f73830.jpg](/images/2026/jin/f3802a57910a004ea19a7b5e.jpg)

![5acb262593a2cb37ebac7aaa6c375d4.jpg](/images/2026/jin/6f9e8b46f3d4f67e537c315a.jpg)

## Reflection

This was my first time using the Arduino and developing a project between hardware and software. One of the things I enjoyed most during the course was experimenting with different sensors. I found it particularly interesting to see how physical actions could be translated into data.

I relied heavily on AI-assisted coding throughout the project, especially when developing the game mechanics and working with unfamiliar programming concepts. However, I also realised that generating code was only one part of the process. Understanding the logic, identifying problems, testing physical components, and making design decisions still required continuous experimentation.

If I were to continue developing this project, I would start by asking why people would want to play this game. The current version is largely based on my own interests. I would like to further investigate the game mechanics. At the same time, I would like to refine the physical interaction to make it more intuitive, responsive, and fluid.