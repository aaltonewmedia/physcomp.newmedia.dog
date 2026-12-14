---
title: Final Project Documentation
date: 2026-12-11T23:32:00Z
authors:
  - Arundathi Rajan
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
## Final Project Documentation: Spectra-48  
  
(Attached along are images from the presentation made for the final class presentation on Dec 4, 2026)

The idea for making Spectra-48 originated from the idea to make an anti-surveillance accessory that one could carry with themselves, to see if they were being monitored by surveillance cameras or not. It was inspired by a philosophy called as "sousveillance" that was coined by Steve Mann - the term is basically used to denote wearables and personal devices that were made for the public, to combat "surveillance" enforced by the government and public offices.

I was interested to make an accessory that could be a daily object that people would use as a facade for the actual affordances of the anti surveillance wearable.

![Spectra-84_Page_1.jpg](/images/2026/arundathi-rajan/6f73e5b5b5a5bce4458e45dc.jpg)

![Spectra-84_Page_2.jpg](/images/2026/arundathi-rajan/261755d7e126c2dd0cec4cab.jpg)

![Spectra-84_Page_3.jpg](/images/2026/arundathi-rajan/fe9b6fd23ff947d44fa09279.jpg)

![Spectra-84_Page_7.jpg](/images/2026/arundathi-rajan/2145db8b25a3ca47d66def4d.jpg)

## Hardware used:

![Spectra-84_Page_5.jpg](/images/2026/arundathi-rajan/e4b4632a0c8d092e297645b5.jpg)

I am quite new to the world of physical computing, and so made a conscious choice to not bite more than what I could chew. I wanted to work with just one sensor, and understand it in depth.

## Seed Studio Round Display for XIAO

## Sensors:

Initially I worked with the [Adafruit AS7341 10-Channel Light](https://www.adafruit.com/product/4698) sensor to get an understanding of how the sensor collected the wavelengths of light. This sensor collects wavelengths only within the range of visible light, but it was still helpful initially to familiarize myself with a spectral sensor. I was using simple visualizations (size of the circle's as shown in the picture) to make sure that the sensor first works. In this image, I attempted to collect the wavelengths: **F6 (Orange):** \~590 nm and **F7 (Red):** \~630 nm.

![23.jpeg](/images/2026/arundathi-rajan/a5909fd69e888c2a84529906.jpeg)

 Understanding how to use this sensor also felt like going back in time to physics class in high school. 

### [Adafruit AS7343 14-Channel Light :](https://www.adafruit.com/product/6477?srsltid=AY6E962kgS8kTFYZET0vtQzmKp4hy-VthYreRCpuU_sQOF_ysB1w2sAA)

This is the sensor that I ended up using for the final accessory (to elaborate)

![Spectra-84_Page_6.jpg](/images/2026/arundathi-rajan/f399d9f46cde1d25d35382c2.jpg)

## Code: 

```cpp
#include <Wire.h>
#include <TFT_eSPI.h>          // Provided by Seeed_GFX
#include <SparkFun_AS7343.h>   // SparkFun AS7343 Arduino Library

// =========================================================
// MODE
// =========================================================
 #define DEMO_MODE              // Comment out to switch back to live AS7343 sensor

TFT_eSPI tft = TFT_eSPI();
TFT_eSprite canvas = TFT_eSprite(&tft);
SfeAS7343ArdI2C mySensor;

// Palette (RGB565) 
const uint16_t COL_PAPER = 0xF7BE; // Warm off-white paper
const uint16_t COL_INK   = 0x10A2; // Charcoal ink
const uint16_t COL_ACID  = 0x2FE8; // Acid green accent
const uint16_t COL_ALERT = 0xF986; // Riso red-orange

// Animation & Sensor State
#ifdef USE_CUSTOM_ARTWORK
const uint8_t* IDLE_FRAMES[] = { eye_idle_1, eye_idle_2, eye_idle_3 };
const int NUM_IDLE_FRAMES = 3;
#else
const int NUM_IDLE_FRAMES = 3;
#endif

float smoothNormNir = 0.0f;
float smoothRatio   = 0.0f;
int frameIdx = 0;
unsigned long lastFrameMs = 0;
unsigned long highRatioSince = 0;
bool alertActive = false;

// SparkFun Auto-Gain Levels 
const sfe_as7343_again_t GAIN_STEPS[] = {
  AGAIN_16,
  AGAIN_64,
  AGAIN_256,
  AGAIN_512
};
const float GAIN_MULTIPLIERS[] = { 16.0f, 64.0f, 256.0f, 512.0f };
int currentGainIdx = 2;

const float RATIO_TRIGGER = 1.8f;
const float RATIO_RELEASE = 1.3f;
const float MIN_NORM_NIR  = 1.2f;
const unsigned long HOLD_MS = 120;

// Simple Touch Pin (CHSC6X Interrupt on Round Display) 
#define TOUCH_INT_PIN D7

void drawSketchyCircle(int cx, int cy, int r, uint16_t color, int segments = 24) {
  float prevX = 0, prevY = 0;
  for (int i = 0; i <= segments + 1; i++) {
    float angle = (2.0f * PI * i) / segments;
    float jitter = random(-15, 16) * 0.1f;
    float x = cx + cos(angle) * (r + jitter);
    float y = cy + sin(angle) * (r + jitter);
    if (i > 0) {
      canvas.drawLine((int)prevX, (int)prevY, (int)x, (int)y, color);
      canvas.drawLine((int)prevX + 1, (int)prevY, (int)x + 1, (int)y, color);
    }
    prevX = x;
    prevY = y;
  }
}

void drawPlaceholderEyeFrame(int frame, bool isAlert, uint16_t ink, uint16_t acc) {
  int rx = 74;
  int ry = isAlert ? 48 : (36 + (frame % 2) * 2);

  for (int pass = 0; pass < 2; pass++) {
    float prevX = 0, prevY = 0;
    int steps = 28;
    for (int i = 0; i <= steps; i++) {
      float t = (2.0f * PI * i) / steps;
      float jx = random(-12, 13) * 0.1f;
      float jy = random(-12, 13) * 0.1f;
      float x = 120 + cos(t) * rx + jx;
      float y = 120 + sin(t) * ry * (0.65f + 0.35f * fabs(sin(t))) + jy;
      if (i > 0) canvas.drawLine((int)prevX, (int)prevY, (int)x, (int)y, ink);
      prevX = x;
      prevY = y;
    }
  }

  int lashCount = isAlert ? 7 : 5;
  for (int i = 0; i < lashCount; i++) {
    float frac = (float)(i + 1) / (lashCount + 1);
    float angle = PI + frac * PI;
    int x0 = 120 + cos(angle) * (rx - 4);
    int y0 = 120 + sin(angle) * (ry - 2);
    int len = isAlert ? random(14, 21) : random(8, 13);
    int x1 = 120 + cos(angle) * (rx + len) + random(-2, 3);
    int y1 = 120 + sin(angle) * (ry + len) + random(-2, 3);
    canvas.drawLine(x0, y0, x1, y1, isAlert ? acc : ink);
    canvas.drawLine(x0 + 1, y0, x1 + 1, y1, isAlert ? acc : ink);
  }
}

void updateAutoGain(uint16_t peakRaw) {
  if (peakRaw > 50000 && currentGainIdx > 0) {
    currentGainIdx--;
    mySensor.setAgain(GAIN_STEPS[currentGainIdx]);
  } else if (peakRaw < 2500 && currentGainIdx < 3) {
    currentGainIdx++;
    mySensor.setAgain(GAIN_STEPS[currentGainIdx]);
  }
}

void setup() {
  Serial.begin(115200);
  Wire.begin();
  pinMode(TOUCH_INT_PIN, INPUT_PULLUP);

  tft.init();
  tft.setRotation(0);
  canvas.setColorDepth(16);
  canvas.createSprite(240, 240);

  #ifndef DEMO_MODE
    if (!mySensor.begin()) {
      canvas.fillSprite(COL_INK);
      canvas.setTextColor(COL_ALERT, COL_INK);
      canvas.setTextDatum(MC_DATUM);
      canvas.drawString("AS7343 NOT FOUND", 120, 120, 2);
      canvas.pushSprite(0, 0);
      while (1) delay(10);
    }
    mySensor.powerOn();
    mySensor.setAutoSmux(AUTOSMUX_18_CHANNELS);
    mySensor.setAgain(GAIN_STEPS[currentGainIdx]);
    mySensor.enableSpectralMeasurement();
  #endif
}

void loop() {
  float gainMult = GAIN_MULTIPLIERS[currentGainIdx];

  #ifdef DEMO_MODE
  
    bool demoTrigger = ((millis() / 4000) % 2) == 1;
    smoothNormNir = demoTrigger ? 180.0f : 1.5f;
    smoothRatio   = demoTrigger ? 4.2f   : 0.9f;
    alertActive   = demoTrigger;
  #else
    mySensor.ledOff();
    if (!mySensor.readSpectraDataFromSensor()) return;

    uint16_t nir = mySensor.getNIR();
    uint16_t red = mySensor.getRed();
    uint16_t vis = mySensor.getGreen();

    float normNir  = (float)nir / gainMult;
    float spikeRatio = (float)nir / (float)(max(red, vis) + 15);

    uint16_t peak = max(nir, max(red, vis));
    updateAutoGain(peak);

    smoothNormNir = (smoothNormNir * 0.70f) + (normNir * 0.30f);
    smoothRatio   = (smoothRatio * 0.70f) + (spikeRatio * 0.30f);

    if (!alertActive) {
      if (smoothRatio > RATIO_TRIGGER && smoothNormNir > MIN_NORM_NIR) {
        if (highRatioSince == 0) highRatioSince = millis();
        if (millis() - highRatioSince >= HOLD_MS) alertActive = true;
      } else {
        highRatioSince = 0;
      }
    } else if (smoothRatio < RATIO_RELEASE || smoothNormNir < (MIN_NORM_NIR * 0.7f)) {
      alertActive = false;
      highRatioSince = 0;
    }
  #endif

  // Render at ~10 fps
  if (millis() - lastFrameMs > 100) {
    lastFrameMs = millis();
    frameIdx = (frameIdx + 1) % NUM_IDLE_FRAMES;

    uint16_t bg  = alertActive ? COL_INK   : COL_PAPER;
    uint16_t ink = alertActive ? COL_ACID  : COL_INK;
    uint16_t acc = alertActive ? COL_ALERT : COL_ACID;

    canvas.fillSprite(bg);

    // Only touch interaction: touching the screen turns the eye into a single line, for it seem as if it's blinking
    if (digitalRead(TOUCH_INT_PIN) == LOW) {
      canvas.drawLine(52, 120, 188, 120, ink);
      canvas.drawLine(52, 121, 188, 121, ink);
    } else {
      #ifdef USE_CUSTOM_ARTWORK
        const uint8_t* frame = alertActive ? eye_alert : IDLE_FRAMES[frameIdx];
        canvas.drawBitmap(0, 0, frame, 240, 240, ink);
      #else
        drawPlaceholderEyeFrame(frameIdx, alertActive, ink, acc);
      #endif

      int irisR  = constrain((int)(18 + log10(smoothNormNir + 1.0f) * 14.0f), 18, 42);
      int pupilR = constrain((int)(irisR * 0.45f), 6, 20);

      canvas.fillCircle(120, 120, pupilR, ink);
      drawSketchyCircle(120, 120, irisR, acc, 22);
      canvas.fillCircle(120 - pupilR / 2, 120 - pupilR / 2, 2, bg);
    }

    canvas.setTextDatum(MC_DATUM);
    canvas.setTextColor(ink, bg);
    char buf[28];
    snprintf(buf, sizeof(buf), "G:%.0fX | SPK:%.1f", gainMult, smoothRatio);
    canvas.drawString(buf, 120, 188, 2);

    if (alertActive) {
      canvas.setTextColor(acc, bg);
      canvas.drawString("IR SOURCE LOCKED", 120, 52, 2);
    } else {
      canvas.drawString("SCAN // 855NM", 120, 52, 1);
    }

    canvas.pushSprite(0, 0);
  }
}
```

## Final setup: 

![1.jpeg](/images/2026/arundathi-rajan/259c9a2ea9ba09932fc75209.jpeg)

## Visuals:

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

While the frustration was immense, I also had a lot to learn when it came to prototyping models that are actually supposed to work. 

## Final 3D model:

![Arundathi Rajan_CV Prototype (2).png](/images/2026/arundathi-rajan/83836ecd0835a3a834680881.png)

![Arundathi Rajan_CV Prototype (3).png](/images/2026/arundathi-rajan/48934d68139224921f49bdd6.png)

## Visuals:

![Spectra-84_Page_4.jpg](/images/2026/arundathi-rajan/f27dacafcd612fa59d8af92f.jpg)

![Arundathi Rajan_CV Prototype (4).png](/images/2026/arundathi-rajan/f6f2c2a7f131e0013a4e37f1.png)