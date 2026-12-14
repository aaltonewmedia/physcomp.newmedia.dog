---
title: Final Project Documentation
date: 2026-12-11T23:32:00Z
authors:
  - Arundathi Rajan
image: /images/2026/arundathi-rajan/c89d9907faebfe67858d9ba3.jpeg
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
## Final Project Documentation: Spectra-48

(Attached along are images from the presentation made for the final class presentation on Dec 4, 2026)

The idea for making Spectra-48 originated from the idea to make an anti-surveillance accessory that one could carry with themselves, to see if they were being monitored by surveillance cameras or not. It was inspired by a philosophy called as "sousveillance" that was coined by Steve Mann - the term is basically used to denote wearables and personal devices that were made for the public, to combat "surveillance" enforced by the government and public offices.

I was interested to make an accessory that could be a daily object that people would use as a facade for the actual affordances of the anti surveillance wearable. The project puts an AS7343 spectral sensor and a round display into the idea of a compact mirror. The idea was that the screen should depict the density of the number of surveillance cameras in the surrounding that one is in. The final visualizations ended up being a little different, but the journey was quite fun!

![Spectra-84_Page_1.jpg](/images/2026/arundathi-rajan/6f73e5b5b5a5bce4458e45dc.jpg)

![Spectra-84_Page_2.jpg](/images/2026/arundathi-rajan/261755d7e126c2dd0cec4cab.jpg)

![Spectra-84_Page_3.jpg](/images/2026/arundathi-rajan/fe9b6fd23ff947d44fa09279.jpg)

![Spectra-84_Page_7.jpg](/images/2026/arundathi-rajan/2145db8b25a3ca47d66def4d.jpg)

## Hardware used:

![Spectra-84_Page_5.jpg](/images/2026/arundathi-rajan/e4b4632a0c8d092e297645b5.jpg)

I am quite new to the world of physical computing, and so made a conscious choice to not bite more than what I could chew. I wanted to work with just one sensor, and understand it in depth.

## Seed Studio Round Display for XIAO:

I've never worked with a screen before. I began by looking up how to run hardware tests and install the libraries, so I could check how the display worked before building anything. Testing in small steps helped me to work out whether a problem came from the hardware, the library or my own code.

Touch was the most difficult part. There was a noticeable lag, and at times my touch seemed to be blocked, so the screen did not respond when I expected it to. I had to work out what was getting in the way. The library's full hardware test, `lv_hardware_test()`, seemed to loop forever, so I commented it out. I replaced it with the smallest test I could: one button labelled "Tap Me" that changes to "Hello!" when touched.

I also had to think about timing. LVGL needs to be told that time is passing so that it knows when to check for touch. In the loop, I tell it that 5 ms have passed, let it do its work, then wait 5 ms:

```cpp
lv_tick_inc(5);
lv_timer_handler();
delay(5);
```

My final sketch does not use LVGL: it uses TFT\_eSPI and reads touch directly from pin D7.

## Code for the hardware touch test:

```cpp
#include <lvgl.h>

// uncomment a library for display driver
#define USE_TFT_ESPI_LIBRARY
// #define USE_ARDUINO_GFX_LIBRARY

#include "lv_xiao_round_screen.h"
#include "lv_hardware_test.h"

void setup()
{
    Serial.begin( 115200 );  //prepare for possible serial debug 
    Serial.println( "XIAO round screen - LVGL_Arduino" );

    lv_init();
    #if LVGL_VERSION_MAJOR == 9
    lv_tick_set_cb(millis);
    #endif
    
    lv_xiao_disp_init();
    lv_xiao_touch_init();

    // lv_hardware_test(); (seems to be forever looping)
    lv_obj_t * btn = lv_btn_create(lv_scr_act());
    lv_obj_center(btn);
    lv_obj_t * label = lv_label_create(btn);
    lv_label_set_text(label, "Tap Me");
    lv_obj_add_event_cb(btn, [](lv_event_t * e) {
        lv_obj_t * lbl = lv_obj_get_child(lv_event_get_target(e), 0);
        lv_label_set_text(lbl, "Hello!");
    }, LV_EVENT_CLICKED, NULL);

}

void loop()
{
    lv_tick_inc(5);      // Tells LVGL that 5ms have passed so it polls touch, there was some issue with the lv hardware test (kept looping)
    lv_timer_handler();  
    delay(5);
}
```

## Sensors:

Initially I worked with the [Adafruit AS7341 10-Channel Light](https://www.adafruit.com/product/4698) sensor to get an understanding of how the sensor collected the wavelengths of light. This sensor collects wavelengths only within the range of visible light, but it was still helpful initially to familiarize myself with a spectral sensor. I was using simple visualizations (size of the circle's as shown in the picture) to make sure that the sensor first works. In this image, I attempted to collect the wavelengths: **F6 (Orange):** \~590 nm and **F7 (Red):** \~630 nm. I was printing the wavelength of the spectral sensor to the serial monitor, just to see what the data looked like. The key shift was understanding that the sensor gives me intensity in a band, not a wavelength or a picture.

![23.jpeg](/images/2026/arundathi-rajan/a5909fd69e888c2a84529906.jpeg)

 Understanding how to use this sensor also felt like going back in time to physics class in high school. 

### [Adafruit AS7343 14-Channel Light :](https://www.adafruit.com/product/6477?srsltid=AY6E962kgS8kTFYZET0vtQzmKp4hy-VthYreRCpuU_sQOF_ysB1w2sAA)

This was the sensor that I ended up using for the final accessory. One of the hardest questions was how to tell a camera's infrared from sunlight. I experimented with a ratio: near-infrared compared with the larger of the red or green reading. Sunlight carries a lot of visible light, while an infrared LED carries very little. I added two thresholds, so the alert does not flicker on and off, a short hold time, smoothing and auto-gain. This does not make it a camera detector. Lamps and heaters can set it off, and a camera without infrared lights goes unnoticed. Accepting that changed how I describe the piece: the accessory would prompt one to look closer, and not proof necessarily.

![Spectra-84_Page_6.jpg](/images/2026/arundathi-rajan/f399d9f46cde1d25d35382c2.jpg)

## Code:

```cpp
#include <Wire.h>
#include <TFT_eSPI.h>          // screen (from Seeed_GFX)
#include <SparkFun_AS7343.h>   // light sensor

// fake readings for testing the screen. put // in front to use the real sensor
#define DEMO_MODE

TFT_eSPI tft = TFT_eSPI();
TFT_eSprite canvas = TFT_eSprite(&tft);   // draw here first so it doesn't flicker
SfeAS7343ArdI2C sensor;

#define TOUCH_PIN D7

// colours
#define COL_PAPER  0xF7BE
#define COL_INK    0x10A2
#define COL_GREEN  0x2FE8
#define COL_RED    0xF986

// sensor gain (how sensitive it is)
sfe_as7343_again_t gains[] = { AGAIN_16, AGAIN_64, AGAIN_256, AGAIN_512 };
float gainNumbers[] = { 16, 64, 256, 512 };
int g = 2;   // start at 256

float irLevel = 0;   // how much infrared
float ratio = 0;     // infrared compared to red/green
bool alert = false;
unsigned long highSince = 0;
unsigned long lastDraw = 0;
bool wiggle = false;


// circle that looks hand drawn
void wobblyCircle(int cx, int cy, int r, uint16_t colour) {
  float oldX = 0;
  float oldY = 0;

  for (int i = 0; i <= 23; i++) {       // goes a bit past a full circle
    float a = 2 * PI * i / 22;
    float wobble = random(-15, 16) / 10.0;
    float x = cx + cos(a) * (r + wobble);
    float y = cy + sin(a) * (r + wobble);

    if (i > 0) {
      // two lines side by side to make it thicker
      canvas.drawLine(oldX, oldY, x, y, colour);
      canvas.drawLine(oldX + 1, oldY, x + 1, y, colour);
    }
    oldX = x;
    oldY = y;
  }
}


void drawEye(uint16_t lineColour, uint16_t lashColour) {
  int w = 74;                 // half width
  int h = 36;                 // half height
  if (wiggle) h = 38;         // small movement so it feels alive
  if (alert) h = 48;          // wide open

  // outline, drawn twice so it looks sketchy
  for (int n = 0; n < 2; n++) {
    float oldX = 0;
    float oldY = 0;

    for (int i = 0; i <= 28; i++) {
      float a = 2 * PI * i / 28;
      float x = 120 + cos(a) * w + random(-12, 13) / 10.0;
      float y = 120 + sin(a) * h * (0.65 + 0.35 * fabs(sin(a))) + random(-12, 13) / 10.0;

      if (i > 0) canvas.drawLine(oldX, oldY, x, y, lineColour);
      oldX = x;
      oldY = y;
    }
  }

  // lashes
  int lashes = 5;
  if (alert) lashes = 7;

  for (int i = 1; i <= lashes; i++) {
    float a = PI + PI * i / (lashes + 1);   // only along the top
    int len = random(8, 13);
    if (alert) len = random(14, 21);

    int x1 = 120 + cos(a) * (w - 4);
    int y1 = 120 + sin(a) * (h - 2);
    int x2 = 120 + cos(a) * (w + len) + random(-2, 3);
    int y2 = 120 + sin(a) * (h + len) + random(-2, 3);

    canvas.drawLine(x1, y1, x2, y2, lashColour);
    canvas.drawLine(x1 + 1, y1, x2 + 1, y2, lashColour);
  }
}


// change sensitivity if the reading is too high or too low
void adjustGain(uint16_t biggest) {
  if (biggest > 50000 && g > 0) {
    g--;
    sensor.setAgain(gains[g]);
  }
  else if (biggest < 2500 && g < 3) {
    g++;
    sensor.setAgain(gains[g]);
  }
}


void setup() {
  Serial.begin(115200);
  Wire.begin();
  pinMode(TOUCH_PIN, INPUT_PULLUP);

  tft.init();
  tft.setRotation(0);
  canvas.setColorDepth(16);
  canvas.createSprite(240, 240);

#ifndef DEMO_MODE
  if (!sensor.begin()) {
    canvas.fillSprite(COL_INK);
    canvas.setTextColor(COL_RED, COL_INK);
    canvas.setTextDatum(MC_DATUM);
    canvas.drawString("AS7343 NOT FOUND", 120, 120, 2);
    canvas.pushSprite(0, 0);
    while (1) delay(10);    // stop here
  }
  sensor.powerOn();
  sensor.setAutoSmux(AUTOSMUX_18_CHANNELS);
  sensor.setAgain(gains[g]);
  sensor.enableSpectralMeasurement();
#endif
}


void loop() {
  float gainNow = gainNumbers[g];

#ifdef DEMO_MODE
  // switch between normal and alert every 4 seconds
  if ((millis() / 4000) % 2 == 1) {
    irLevel = 180;
    ratio = 4.2;
    alert = true;
  } else {
    irLevel = 1.5;
    ratio = 0.9;
    alert = false;
  }

#else
  sensor.ledOff();    // only want the light already in the room
  if (!sensor.readSpectraDataFromSensor()) return;

  uint16_t nir = sensor.getNIR();
  uint16_t red = sensor.getRed();
  uint16_t green = sensor.getGreen();

  // sunlight has lots of red and green too, so its ratio should stay lower
  float newRatio = (float)nir / (max(red, green) + 15);   // +15 so we never divide by 0
  float newLevel = nir / gainNow;

  adjustGain(max(nir, max(red, green)));

  // smoothing: mostly the old value plus a bit of the new one
  irLevel = irLevel * 0.7 + newLevel * 0.3;
  ratio = ratio * 0.7 + newRatio * 0.3;

  if (!alert) {
    if (ratio > 1.8 && irLevel > 1.2) {
      if (highSince == 0) highSince = millis();
      if (millis() - highSince >= 120) alert = true;    // has to last a moment
    } else {
      highSince = 0;
    }
  }
  else if (ratio < 1.3 || irLevel < 0.84) {   // lower limits to switch off, stops flickering
    alert = false;
    highSince = 0;
  }
#endif

  // redraw about 10 times a second
  if (millis() - lastDraw <= 100) return;
  lastDraw = millis();
  wiggle = !wiggle;

  uint16_t background = COL_PAPER;
  uint16_t lineColour = COL_INK;
  uint16_t accent = COL_GREEN;
  if (alert) {
    background = COL_INK;
    lineColour = COL_GREEN;
    accent = COL_RED;
  }

  canvas.fillSprite(background);

  if (digitalRead(TOUCH_PIN) == LOW) {
    // touching = blink
    canvas.drawLine(52, 120, 188, 120, lineColour);
    canvas.drawLine(52, 121, 188, 121, lineColour);
  }
  else {
    drawEye(lineColour, alert ? accent : lineColour);

    // iris gets bigger with more infrared
    int iris = constrain((int)(18 + log10(irLevel + 1) * 14), 18, 42);
    int pupil = constrain((int)(iris * 0.45), 6, 20);

    canvas.fillCircle(120, 120, pupil, lineColour);
    wobblyCircle(120, 120, iris, accent);
    canvas.fillCircle(120 - pupil / 2, 120 - pupil / 2, 2, background);   // shine
  }

  canvas.setTextDatum(MC_DATUM);
  canvas.setTextColor(lineColour, background);

  char text[28];
  snprintf(text, sizeof(text), "G:%.0fX | SPK:%.1f", gainNow, ratio);
  canvas.drawString(text, 120, 188, 2);

  if (alert) {
    canvas.setTextColor(accent, background);
    canvas.drawString("IR SOURCE LOCKED", 120, 52, 2);
  } else {
    canvas.drawString("SCAN // 855NM", 120, 52, 1);
  }

  canvas.pushSprite(0, 0);
}
```

## Final setup:

![1.jpeg](/images/2026/arundathi-rajan/259c9a2ea9ba09932fc75209.jpeg)

## Visuals:

I wanted the visual language to be sketchy and dood-ly, without losing a sense of genuinity. I settled on an eye, with wobbly doubled lines, a paper background, charcoal, acid green and riso red-orange, and a text readout. Touching the screen would close the eye into a single line, like the blink of an eye.

![Spectra-84_Page_4.jpg](/images/2026/arundathi-rajan/f27dacafcd612fa59d8af92f.jpg)

## 3D print:

This is one part of the project, that I got quite interested in surprisingly - trying to understand how to make the pocket mirror in a way, that when one opens the accessory, one could point the sensor at the "potential surveillance" cameras was interesting to figure out, since the wires and the sensor would have to be enclosed. 

Version 01:

![10.jpeg](/images/2026/arundathi-rajan/c89d9907faebfe67858d9ba3.jpeg)

The first version that I made, had a simple sliding mechanism with the screen and the sensor both encased on the bottom. (I took inspiration from George Orwell's 1984 for the visual aesthetics of the accessory) But I realized that in this iteration, it would be impossible to use the accessory in a way where the sensor could be pointed at cameras without raising eyes.

And so, I embarked on a journey of multiple failed 3D prints before it finally clicked. Below are some sketches I made, before I started making the 3D model. 

![15.jpeg](/images/2026/arundathi-rajan/3176ecf5bf105abc41614b06.jpeg)

![14.jpeg](/images/2026/arundathi-rajan/e295f5d125a3972c06dfedfc.jpeg)

Below are some snapshots are the failures encountered before printing the final one:

![Arundathi Rajan_CV Prototype.png](/images/2026/arundathi-rajan/12abf1bb5c2b0abdb3b88f7c.png)

While the frustration was immense, I also had a lot to learn when it came to prototyping models that are actually supposed to work. I made my final prototype on OpenSCAD, and learning that it had a simulation option was helpful, as I could gauge whether the hinges work before I 3D printed them.

![image.png](/images/2026/arundathi-rajan/3742c6b214a60d5785a2ea01.png)

&lt;screenshot from OpenSCAD&gt;

## Final 3D model:

![Arundathi Rajan_CV Prototype (2).png](/images/2026/arundathi-rajan/83836ecd0835a3a834680881.png)

![Arundathi Rajan_CV Prototype (3).png](/images/2026/arundathi-rajan/48934d68139224921f49bdd6.png)

## Final Visuals:

![Arundathi Rajan_CV Prototype (4).png](/images/2026/arundathi-rajan/f6f2c2a7f131e0013a4e37f1.png)

## Final reflections and way forward:

Starting with a smaller project has made me want to explore physical computing a lot more. I went from testing a screen to holding something I had put together - the joy of holding something in your hand that was once in your laptop is quite unmatchable. I think I now have a better idea of where to look when something breaks. I'm curious to see what I can make next.

> Statement of AI use:
>
> I used Claude as a learning assistant to learn more about how the spectral sensor worked, how I could write the code to make sure that the sensor does not detect the IR in sunlight, and to make the eye animation. I am working on hand animating the frames, and to use them for the animation.