---
title: "Assignment 01: LED Counter"
date: 2026-11-11T20:22:00Z
authors:
  - Oona Piippo
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
**Assignment 01: LED Counter**

Create a circuit and Arduino code that does the following

**Circuit**

- Connect two LEDs to your Arduino using a breadboard
- Connect one switch to your Arduino using a breadboard

**Code**

1. Read a momentary switch being pressed
2. When the program starts, both LEDs are off
3. When the switch is pressed once, the first LED turns on
4. When the switch is pressed the second time, the second LED turns on (the first one should also still be on)
5. When the switch is pressed the third time, both LEDs turn off
6. Repeat this same cycle of LEDs turning on and off in sequence (off, one LED, two LEDs, off…)

![](/images/2026/oona-piippo/d54bb5c80ab56defd32475ac.png)

```
int btnPin = 16;
int ledPin1 = 14;
int ledPin2 = 15;
int btnState = 0;
int prevBtnState = 0;
int counter = 0;

void setup() {
  Serial.begin(9600);

  pinMode(btnPin, INPUT_PULLUP);
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);

  // Start with both LEDs off
  digitalWrite(ledPin1, LOW);
  digitalWrite(ledPin2, LOW);
}

void loop() {
  btnState = digitalRead(btnPin);

  // Detect a button press
  if (btnState != prevBtnState) {
    if (btnState == HIGH) {

      // Increase counter
      counter++;

      // Reset after the third press
      if (counter > 2) {
        counter = 0;
      }

      Serial.print("Current Case: ");
      Serial.println(counter);

      // Control LEDs
      switch (counter) {

        case 0: // Both LEDs OFF
          digitalWrite(ledPin1, LOW);
          digitalWrite(ledPin2, LOW);
          break;

        case 1: // LED 1 ON
          digitalWrite(ledPin1, HIGH);
          digitalWrite(ledPin2, LOW);
          break;

        case 2: // Both LEDs ON
          digitalWrite(ledPin1, HIGH);
          digitalWrite(ledPin2, HIGH);
          break;
      }
    }

    delay(10);
  }

  // Save previous button state
  prevBtnState = btnState;
}
```