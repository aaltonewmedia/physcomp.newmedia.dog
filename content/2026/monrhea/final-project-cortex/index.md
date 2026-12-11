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
To most people, a hat is an accessory that complements their outfit, or serves a purpose when out and about. For example, providing warmth to the head. For me, specifically wide-brim hats, they have always been a statement in my personal style. This translated into being a core part of my artistic identity. Not only is it part of my performance outfit, it creates a safe space on stage and is the main artifact that equips the \[MONRHEA\] character. My project gives ‘life’ to the hat, upgrading it from a static hat into a ‘live’ presence of its own.

The hat comes alive as a wearable electronic device that can control sound, visuals, and Light Emitting Diodes displayed on the hat. The crown of the hat is embedded with a custom made electronic circuit with a programmable micro-controller, a sensor that detects acceleration based on the movements of the head and a radio transmitter for wireless connection.

In a performance setting, the hat becomes a co-performer. It adds a layer of sound through sound synthesis and triggering audio samples, modifying visuals on screen and creating variations of light on the LED strip, responding to data from the sensor.

Through the process I have learned these foundational aspects;

1. How to transfer knowledge of coding from one language to another.
   - From the Computational Art and Design course, we learnt the fundamentals of coding structures through the beginner friendly, web-based platform for coding visuals, p5.js which made it easier to understand C++ language for which Arduino IDE uses. This was essential for the Physical Computing course.
   - The foundational coding course also enabled reading and understanding what was happening in other people’s code. For example, in learning how to program for Adafruit’s Neo Pixel LED strip, I could read their example codes on Arduino IDE and documentation website.
2. How to build an electronic circuit.
   ![](/images/2026/monrhea/40a0187748af9b5ad15dddc0.jpeg)
   - My circuit had a microcontroller, the Raspberry Pico 2W, which acts as ‘the brain’, The \[CORTEX\], holding the programmable, logical part of the hat, processing the input (the sensor data) and controlling the output (the LEDs, sound and visuals).
   - The sensor, MSA 311 Accelerometer, the actual ‘Mechanical Turker’ was connected to the Pico 2W through Qwicc cables, reading X, Y and Z values of the head movement.
   - Addressable LEDs, like the NeoPixel Strip I used are LEDs with a built-in control chip that lets each one be set to a different color and brightness independently. And have three wirings, the positive, ground and data.
   - It also had the Xbee Radios with the [transmitter](https://www.sparkfun.com/sparkfun-digi-xbeer-explorer-regulated.html#content-documentation) on the board to enable wireless communication through Web Serial Connection from the Pico 2W in the hat to p5.js on the Chrome Browser on my laptop.
     - Pros of the Xbee in relation to a performance setting which I free movement is important and considering spaces with a lot of people with various wireless devices in the room. It has a very long range of about 100m and doesn’t compete with Wi-Fi, Bluetooth and other frequencies, and is also reliable according to an experienced user of the device.
   - Powering the circuit without wired cabled connection from the laptop needed a Power Bank, similar to the one used to charge phones. The microcontroller does not need a lot of power but the LEDs do. I chose to go with the 10,000 mAh power bank which can last for at the least, 2 - 4 hours depending on the programming of the light brightness and how many LEDs are powered continuously.
   - For the energy flow, the board has a custom Aalto Infra Arts USB power sink, that lets you define the exact voltage you would like. In my case 5V is the needed Voltage for the LED strip from the power bank.
   - Using solid wire to solder to connect the pins and components together to make a complete circuit!
   - All grounds connect to the power sink ground and all positives connect to the power sink’s positives.
3. Core aspects of code
   - You need all libraries in the beginning lines of the code, in my case, I had...
     - #include &lt;Wire.h&gt; // I²C communication between the Pico and sensors, Xbee.  
     #include &lt;Adafruit\_MSA301.h&gt; // Movement detection  
     #include &lt;Adafruit\_Sensor.h&gt; // Sensor data handling  
     #include &lt;Adafruit\_NeoPixel.h&gt; // LED control
   - Defining global variables
   - Then initializing Serial connection, printing the values, which was also needed for Visual Studio p5.js project to receive data through the Xbee receiver and print the sensor data and use this for visuals.
   - Reading sensor data in Arduino ADE and using the serial plotter to see the readings. From this you can see the range of the sensor which was -2000 to 2000.
     - From this I could define my desired x, y and z ranges through, if statements.
     - to be able to trigger different functions set as modes using switch commands, based on the desired head movements
4. How the code worked to modify LEDs, Visuals and Sound.
   - The LEDs and Visuals code was similar.
     - I had a function &gt; choosehatMode: with if statements to define sensor data range within the XYZ axis and if the hat was in a specific range, it would switch through the modes set in another function &gt; choosehatMode.
5. How to make the Physical Media - The Hat
   - Paper prototyping was very useful, learned from Interaction Design Course to quickly visualize ideas in the physical form. I used cardboards. Like fitting the paper on my head to measure the height of the crown with a carboard box inserted which would hold the board.  
     ![](/images/2026/monrhea/35529329dcbecd035b9bbd30.jpeg)
   
   - A mini version prototype emulating my current hat with the PlexiGlas material to test whether it would be possible to use the material and placement of the LEDs.  
     ![](/images/2026/monrhea/21cc40c998c5b16d613be7c5.jpeg)
   - For the crown of the hat, I had to use 3D printing as I needed curves.
     - 3D modeling was the most challenging part, creating models on Rhino 8 that were ‘clean’ i.e.,
       - didn't have open polysurfaces and hard all curves closed.
       - Importing the model into Cura, the whole model needs to be yellow. That was the greenlight indication of achieving a good 3D print.
   - Laser Cutting was useful for the brim of the hat and designing edgy cuts into it in Adobe Illustrator and using Lightburn software to print.
   - The most challenging part was figuring out how I would open and close the hat to access the electronic board without the top falling off.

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

//Smoothing calculation.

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