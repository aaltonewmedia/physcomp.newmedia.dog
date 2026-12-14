---
title: "FINAL PROJECT: [CORTEX]"
date: 2026-12-10T15:47:00Z
authors:
  - "[MONRHEA]"
image: /images/2026/monrhea/5b646e284cff7a4ad9e89129.jpeg
showBgImage: true
showComments: true
heroStyle: background
draft: false
---
## Description

**A wearable electronic hat controller**

To most people, a hat is an accessory that complements their outfit, or serves a purpose when out and about. For example, providing warmth to the head. For me, specifically wide-brim hats, they have always been a statement in my personal style. This translated into being a core part of my artistic identity. Not only is it part of my performance outfit, it creates a safe space on stage and is the main artifact that equips the performance character. My project gives ‘life’ to the hat, upgrading it from a static hat into a ‘live’ presence of its own.

The hat comes alive as a wearable electronic device that can control sound, visuals, and Light Emitting Diodes displayed on the hat. The crown of the hat is embedded with a custom made electronic circuit with a programmable micro-controller, a sensor that detects acceleration based on the movements of the head and a radio transmitter for wireless connection.

In a performance setting, the hat becomes a co-performer. 

Within this project, the hat was explored through both Computational Art and Design and Physical Computing. For the Computational Art and Design part, the hat was mainly focused on p5.js visuals and sound, using the accelerometer data from the movement of the head to trigger external audio samples and sound from the p5.js sound library, such as noise and oscillators. This allowed the hat to act as a sound synthesizer and visual controller in the web browser. For the Physical Computing part, the focus shifted more toward how the wearable electronic controller could affect the behavior of the LED lights. The accelerometer detected different head positions similar to the set up from Computational Art and Design to control how the LEDs responded, making the hat a controller for sound and visuals, and also a physical media that produces its own live light behavior during performance.

*The technical process for physical computing is below (after the reflection notes) or read through my [notion documentation page](https://app.notion.com/p/MONRHEA-s-Wearable-Electronic-Hat-V5-40850833cf5e80f2bf55fb96d74c0c94) which includes the Computational Art and Design set up and all the 'raw' notes that I captured through the journey in the miscellaneous notes page.*  

[*Computational Art and Design Live Demonstration Video*](https://youtu.be/VBETC1ErV-Q)

![MAUREEN NGURE - THE \[CORTEXT\]_V1.png](/images/2026/monrhea/5eafc00fd678ed22d5a81e56.png)

[*Physical Computing Live Demonstration Video*](https://youtu.be/DSvwVzXuxr0)

![Screenshot 2026-12-14 111658.png](/images/2026/monrhea/621071c45d1c6d3492fc97d0.png)

## Reflection Notes

Through the process I have learned foundational aspects in coding, electronic circuits, physical media, and debugging. From the Computational Art and Design course, we learnt the fundamentals of coding structures through the beginner friendly, web-based platform for coding visuals, p5.js. This made it easier to understand C++ language, which Arduino IDE uses, and this was essential for the Physical Computing course. I learned how to transfer knowledge of coding from one language to another, especially through variables, functions, if statements, switch commands, and reading sensor data. The foundational coding course also enabled reading and understanding what was happening in other people’s code. For example, in learning how to program for Adafruit’s NeoPixel LED strip, I could read their example codes on Arduino IDE and documentation website.

I also learned how to build an electronic circuit. My circuit had a microcontroller, the Raspberry Pico 2W, which acts as “the brain”, The \[CORTEX\], holding the programmable, logical part of the hat, processing the input, which was the sensor data, and controlling the output, which was the LEDs, sound and visuals. The sensor, MSA 311 Accelerometer, the actual “Mechanical Turker”, was connected to the Pico 2W through Qwicc cables, reading X, Y and Z values of the head movement. This helped me understand how the accelerometer detected different head positions, and how this data could be used to control different modes.

Through using the NeoPixel LED strip, I learned that addressable LEDs are LEDs with a built-in control chip that lets each one be set to a different color and brightness independently. They have three wirings, the positive, ground and data. For the Physical Computing part, the focus was more on how the wearable electronic controller could affect the behavior of the LED lights. The LEDs and visuals code was similar, because both used the sensor data ranges to decide what should happen. I had a function with if statements to define sensor data range within the XYZ axis, and if the hat was in a specific range, it would switch through the modes set in another function.

I also learned about wireless communication through the XBee Radios, with the transmitter on the board to enable wireless communication through Web Serial Connection from the Pico 2W in the hat to p5.js on the Chrome Browser on my laptop. The pros of the XBee in relation to a performance setting is that free movement is important, especially considering spaces with a lot of people with various wireless devices in the room. It has a very long range of about 100m and doesn’t compete with Wi-Fi, Bluetooth and other frequencies, and is also reliable according to an experienced user of the device.

Powering the circuit without wired cable connection from the laptop needed a Power Bank, similar to the one used to charge phones. The microcontroller does not need a lot of power but the LEDs do. I chose to go with the 10,000 mAh power bank, which can last for at the least, 2–4 hours depending on the programming of the light brightness and how many LEDs are powered continuously. For the energy flow, the board has a custom Aalto Infra Arts USB power sink, that lets you define the exact voltage you would like. In my case, 5V is the needed voltage for the LED strip from the power bank. I also learned that all grounds connect to the power sink ground and all positives connect to the power sink’s positives.

For the physical media, paper prototyping was very useful, learned from Interaction Design Course, to quickly visualize ideas in the physical form. I used cardboards, like fitting the paper on my head to measure the height of the crown with a cardboard box inserted which would hold the board. I also made a mini version prototype emulating my current hat with the PlexiGlas material to test whether it would be possible to use the material and placement of the LEDs. For the crown of the hat, I had to use 3D printing as I needed curves. 3D modeling was the most challenging part, creating models on Rhino 8 that were “clean”, didn’t have open polysurfaces and had all curves closed. Laser cutting was useful for the brim of the hat and designing edgy cuts into it in Adobe Illustrator and using Lightburn software to print. The most challenging part was figuring out how I would open and close the hat to access the electronic board without the top falling off.

Debugging was also a big part of the learning process. My electronic board worked, the lights lit up, but there was an issue with the sensor connection. It did connect one time or another, but there were issues with it. For example, connecting the blue and yellow qwicc cables to the XBee was wrong. A way to debug is loading sensor reading code only to see if it works; if it does, check on the next thing that could be the issue. Also, my soldering was not as strong and needed to reinforce them. 

The whole process was a huge learning curve, including the tensions that occurred that helped me understand circuit building, coding, sensors, LEDs, and physical structure, working together for the hat to function as a wearable electronic controller.

> Statement of AI use. 
>
> I used AI as a learning assistant to help me understand mapping values, explore code for LED behavior, clarify the connections between the devices, and organise my own reflection notes while keeping the project decisions and implementation my own

---

*Physical Computing was in three parts; making the electronic board, the physical hat and the code.*

# **1. The Electronics Board.**

The board that lives in the crown of the hat making it an electronic device.

## **Components**

1. Raspberry Pi Pico 2 W (Microcontroller)
2. SparkFun XBee Radio Module (Transmitter)
3. MSA 311 Accelerometer sensor
4. Adafruit Side-Light NeoPixel LED Strip (120 LEDs, 1 metre)
5. 470 Ω Resistor
6. 470 µF Capacitor

![Components.png](/images/2026/monrhea/9a0e9743ce86af44245caaab.png)

**Connectors and Wiring**

1. 3-pin JST-XH Connector (for LED connection)
2. 4-pin JST-XH Connector (for Sensor connection)
3. Qwicc Cable to connect the MSA accelerometer sensor (Blue (SDA), Yellow (SCL), Red, Black)
4. LED strip connection (Ground/Middle, Data cable, Positive/Red)
5. SparkFun XBee Explorer Regulated
6. Solid wires

![Screenshot 2026-12-13 231237.png](/images/2026/monrhea/daeef8a4aafb70d00d1993f7.png)

**Power Management**

1. Aalto Infra Arts USB-C Power Sink (Power Management Board)
2. 10,000 mAh USB Power Bank
3. USB-C to USB-C Cable

## **The Assembly**

1. **Sensor connection through Qwicc cable to control the LEDs through the Pico**

- Red - to pico 2W 3.3V Physical Pin 36
- Black - to Ground Bus
- Blue - to SDA Physical Pin 6
- Yellow - to SCL Physical Pin 7

![Qwicc Connection.png](/images/2026/monrhea/f1f52a26f60ad9ef78fbc858.png)

2. **Xbee Module (the transmitter) connection from Pico 2W to Sparkfun Explorer Regulated board.**

- UART0 TX Physical Pin 1 (Pico 2W) to RXI/D14 (Xbee)
- UART0 RX Physical Pin 2 (Pico 2W) to TX0/D13 (Xbee)
- GND to Ground bus
- VIN to Positive bus (5V)

![Xbee Connection. v2.png](/images/2026/monrhea/db547567dbdd007874f56183.png)

3. **470 µF  capacitor:** helps smooth the power supply by absorbing and supplying short bursts of current.

![Capacitor Connection.png](/images/2026/monrhea/1345f3c31cdabb284dd0e6b6.png)

4. **470 Ω resistor:** limits current, often to protect the LEDs from too much current.

![Resistor and LED.png](/images/2026/monrhea/72f5c10737788439a90f7da2.png)

5. **Completing the circuit.**

- The USB power management board has the positive and ground where all wires from the other components are connected to. It is set to deliver dedicated 5V. And is powered by the power bank connected via a USB C to a USB C cable.
- The LED **through a 470 Ω resistor**, the Pico 2W **VSYS pin 39**, and the XBee Explorer **VIN** are all connected to the positive soldered bus.
- The LED, Pico 2W **GND physical pin 23**, and XBee Explorer **GND** are all connected to the ground soldered bus.

![Power Connection.png](/images/2026/monrhea/73216f4cb5ff8e5bb6e616a4.png)

# **2. The Hat**

![PARTS OF THE HAT.jpeg](/images/2026/monrhea/36c66b40c971246afc3700e2.jpeg)

### **The Crown:**

1. 3D Modeling on Rhino 8.

- Steps
  - New File.
  - Choose small scale, inches present as your hat measurements are in inches.
  - Input the ‘Ellipse’ command.
  - Select ‘Diameter’
  - Set the vertical and horizontal length.
  - Make sure ‘Solid’ is set as yes, if not, click on ‘Solid:No’, to trigger it.
  - Input command ‘Shell’ to make the hollow, top covered space
  - Set your Thickness as 3mm (It will convert to Inches)
  - Extrusion, then save as STL file
  - You will be prompted for surface distance. Add a 0 into 0.01, making it 0.001 as the surface distance.

![3D MODELLING.jpeg](/images/2026/monrhea/12ba05b232d22812559767cd.jpeg)

2. 3D Printing on Ultimate Cura.

- Load STL file into Ultimaker Cura software.
- Settings set up. 
  - Use Custom settings.  
    - Set layer height as 0.2 as a start.
    - Infills. 12% 
    - Patterns of infill
    - Speed. Manually change to 60mm ps
    - Support - Not needed. 
    - Click blue button on the bottom right for slicing.
      - Check time and amount of grams.
      - Preview the simulator from the side bar. Check colors for hints.
      - All yellow means good to go.

![With space in the middle of the wires.png](/images/2026/monrhea/dc1531efbf3b70d116ac1343.png)

### **The Brim.**

1. Designing a vector file for laser cutting acrylic using Adobe Illustrator.

- Creating vector paths from an image.
  - Drag and drop or ‘Place” image in the artboard.
  - Click on Window, then “Image Trace” in the toolbar.
    - Choose Preset Silhouette
    - Adjust threshold as needed
    - Ensure “Ignore White” is checked so that Adobe Illustrator does not create an invisible white background into a solid vector box.
  - Back to the tool bar, click on edit, then “Image Scale” (Yes, another one as a different menu item).
    - Click on Expand. This created the vector path.
    - Edit as needed.
  - Useful tips
    - To delete a vector point, choose the pen and click on the point.
    - To make straight vector lines, click again once your drop a point.
    - You can have different shapes within the same artboard.

![Design on Adobe.jpeg](/images/2026/monrhea/e68ade1787f589c07eedea64.jpeg)

2. Laser cutting the brim on two frosted Acrylic slabs.

Load to Light Burn software. Set to 3 passes for default acrylic settings. 

![LASER CUT BRIM.jpeg](/images/2026/monrhea/2d09a0ed8259bc422be4c4a6.jpeg)

## **Hat Assembly**

- Glue one of the acrylic slab to the 3D printed brim.  
- Pass the LED strip through the bottom of the space in the crown. 
- Hold the LED strip to the slab with velcro.

![passing wires.jpeg](/images/2026/monrhea/f4a11edb0651cf940be004ea.jpeg)

Use Styrofoam, cut using hot wire to add space between the two slabs to create a diffusion layer for the LED lights to create a more visible effect. Hold the styrofoam in place with velcro.

![2 aclyric slabs and led with velcro.jpeg](/images/2026/monrhea/7e7cafcc836ec67f0f2fbbef.jpeg)

The effect.

![Diffused slab.jpeg](/images/2026/monrhea/5df6eb8fcf6cd467f05974d5.jpeg)

The electronic board inside the hat. 

![BOARD IN THE CROWN.jpeg](/images/2026/monrhea/2ab09565ea767798e04cabef.jpeg)

# 3. The Code.

Main two fuctions in the code is;

1. One to check the hat mode. From the sensor readings, using if statements for different hat modes.

- Table visualization.

| Mode | Movement | Sensor condition |
| ----- | ------------ | ------------------------------ |
| **0** | REST | X, Y and Z within rest ranges |
| **1** | TILT FORWARD | Y below -1500 |
| **2** | TILT RIGHT | X above -35 and up to 500 |
| **3** | TILT LEFT | X below -350 and at least -900 |
| **4** | EXTREME | X above 500 or below -900 |

2. The other to choose the hat mode. Noted in code.

NEO PIXEL SIDE STRIP ARDUINO CODE:

```cpp
#include <Wire.h> 
#include <Adafruit_MSA301.h> 
#include <Adafruit_Sensor.h> 
#include <Adafruit_NeoPixel.h> 
#ifdef __AVR__
#include <avr/power.h> 
#endif

//--------

#define LED_PIN 2
#define LED_COUNT 120
#define BRIGHTNESS 50

Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

Adafruit_MSA311 msa;

float x = 0, y = 0 ,z = 0;
float sX = 0, sY = 0, sZ = 0;
int hatMode = 0;

void setup() {

  Serial.begin(115200);

  delay(1000);
  Serial.println("setup started");


  Serial.begin(115200);
  Serial1.begin(115200);

  strip.begin();
  strip.setBrightness(30);
  strip.fill(strip.Color(255, 0, 0));
  strip.show();
  delay(1000);

Wire.setSDA(4);
Wire.setSCL(5);
Wire.begin();

Serial.println("VERSION: MSA 0x62 TEST");

if (!msa.begin(0x62, &Wire)) {
  Serial.println("Failed to find MSA301/311 chip at 0x62");
  while (1) { delay(100); }
}
Serial.println("MSA311 Found!");

  //---------------------------------------
#if defined(__AVR_ATtiny85__) && (F_CPU == 16000000)
  clock_prescale_set(clock_div_1);
#endif

  strip.begin();
  strip.show();
  strip.setBrightness(BRIGHTNESS);

///PICO LED ----

  pinMode(LED_BUILTIN, OUTPUT);
 digitalWrite(LED_BUILTIN, HIGH); 
 
}

void loop() {
  
  msa.read();

  x = msa.x;
  y = msa.y;
  z = msa.z;

  sX = filter(x, 0.2, sX);
  sY = filter(y, 0.2, sY);
  sZ = filter(z, 0.2, sZ);

  Serial.print(sX);
  Serial.print(",");

  Serial1.print(sX);
  Serial1.print(",");

  Serial.print(sY);
  Serial.print(",");

  Serial1.print(sY);
  Serial1.print(",");

  Serial.print(sZ);
  Serial.print(",");

  Serial1.println(sZ);

  checkhatMode();
  choosehatMode();

  Serial.print(" mode:");
  Serial.println(hatMode);

  delay(20);
}

//---Smoothing calculation.

float filter(float rawValue, float w, float prevValue) {
  float result = w * rawValue + (1.0 - w) * prevValue;
  return result;
}

void checkhatMode() {

  if (sX >= -235 && sX <= -135 &&
      sY >= -1400 && sY <= -1000 &&
      sZ >= -1950 && sZ <= -1500) {

    // MODE 0: REST - NORMAL HAT POSITION
    hatMode = 0;

  } else if (sY < -1500) {

    // MODE 1: TILT FORWARD
    hatMode = 1;

  } else if (sX > -35 && sX <= 500) {

    // MODE 2: TILT RIGHT
    hatMode = 2;

  } else if (sX < -350 && sX >= -900) {

    // MODE 3: TILT LEFT
    hatMode = 3;

  } else if (sX > 500 || sX < -900) {

    // MODE 4: EXTREME LEFT/RIGHT
    hatMode = 4;
  }
}

void choosehatMode() {

  switch (hatMode) {

    case 0: { // REST MODE

    strip.clear();

    for (int i = 0; i < strip.numPixels(); i++) {

    for (int j = 0; j < 11; j++) {
      int pos = (i + j * (strip.numPixels() / 11)) % strip.numPixels();
      strip.setPixelColor(pos, strip.Color(255, 215, 0));
    }

    strip.show();
    delay(30);
    strip.clear();
  }

  break;
}


    case 1: { // TILT FORWARD

      int i = random(strip.numPixels());

      strip.setPixelColor(i, strip.Color(253, 181, 21));
      strip.show();

      strip.setPixelColor(i, strip.Color(0, 0, 0));
      strip.show();

      break;
    }

    case 2: { // TILT RIGHT

      for (int j = 0; j < 3; j++) {

        int i = random(strip.numPixels());

        if (random(100) < 30) {
          if (random(100) < 75) {
            strip.setPixelColor(i, strip.Color(255, 0, 0)); // Bright red
          } else {
            strip.setPixelColor(i, strip.Color(0, 90, 0)); // Dim green
          }
        } else {
          strip.setPixelColor(i, strip.Color(0, 0, 0)); // Dark
        }
      }

        strip.show();
        break;
    }

    case 3: { // TILT LEFT

      int i = random(strip.numPixels());

      if (random(100) < 70) {
        strip.setPixelColor(i, strip.Color(181, 21, 21)); // Red
      } else {
        strip.setPixelColor(i, strip.Color(253, 181, 21)); // California gold
      }

      strip.show();

      strip.setPixelColor(i, strip.Color(0, 0, 0));

      break;
    }

    case 4: { // EXTREME LEFT / RIGHT

      strip.clear();

      if (random(100) < 70) {
        for (int i = 0; i < 20; i++) {
          int pixel = random(strip.numPixels());
          strip.setPixelColor(pixel, strip.Color(253, 181, 21));
        }
      }

      strip.show();
      break;
    }
  }

}


```