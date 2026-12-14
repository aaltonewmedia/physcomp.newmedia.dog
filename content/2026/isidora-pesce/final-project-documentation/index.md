---
title: Final Project Documentation
date: 2026-12-10T19:19:00Z
authors:
  - Isidora Pesce
image: /images/2026/isidora-pesce/Final Project/e73bb8691564dd3a8f6078f2.jpg
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
Continuing my idea for the final project, I started by testing the sensors that I had access to at the moment. By testing them individually first, I could make sure that debugging and troubleshooting would be a bit easier.

# Sensors:

##   
Tilt:

The tilt sensor was very stubborn and took some time and effort to make it work. But it seems that the issue was that the sensor itself was not working properly, because after changing it for another one, it worked fine.

## FSR:

The force sensor (FSR) at the beginning was reading the values backwards, and depending on the position it was placed in, the readings also varied, most probably due to the force that the surface can also inflict on the sensor while it’s also being pressed by the person.

## PIR:

The PIR sensor was pretty straight forward to set and very interesting to work with as I was very excited but intimidated by it. Now that I know that it was much simpler to get readings from it, I will definitely use it more in the future.

![](/images/2026/isidora-pesce/final-project/cfc1bd4aa57e1f0b7c5d1d3d.jpeg)

# Communication:

##   
ESP-NOW

After setting the sensors, I moved on to the communication between the boards. I looked into different options for this, but after finishing establishing the idea, I decided that short distance would be the best option for this. I chose to go for ESP-NOW as it seemed to be very straightforward and had everything that I needed for this project.

To achieve the communication between both boards, I set up one of them as a receiver and the other as the sender in a one way communication. The sender would be the one connected to the sensors and the receiver would be on the mobile device, this way, the values of the sensors could be processed by the device supposed to display them.

The first thing I had to do to make them communicate was knowing the mac address of each one of the boards and labeling them properly so I wouldn’t confuse them later (this was truly useful). Once I labeled them, I just chose which one was gonna be the receiver and which one the sender, and in the sender code added the mac address of the receiver.

I did have some issues in the beginning with finding the best option to use on the example codes, but after reading a bit, I managed to get them working. And with those codes uploaded, I checked that the message in the receiver’s serial monitor was the same as it was in the sender code, and they were ready to start adding the sensors.

## Adding the Sensors to ESP-NOW Code:

To add the sensors I went through some trial and error with editing some things in the sender’s code, which did take a while, but allowed me to better understand what each part of the code was doing. That way I started adding the sensors one by one so their values could be read by the receiver, starting with the tilt sensor, then the FSR and then the PIR. For the first and last one I just read either a 1 or a 0 from the digital pins, and for the FSR I got a scale of numbers from the analog pins.

```
//SENDER

//Sensors
int tilt = D1; //Tilt
int fsrPin = D0; // FSR

int tiltRead; //tilt reading
int fsrReading; //FSR reading

int pirPin = D6;                   // PIR Out pin
int pirStat=0;                  // PIR status

//ESPNOW stuff
#include <WiFi.h>
#include <esp_now.h>

// REPLACE WITH YOUR RECEIVER MAC Address
uint8_t broadcastAddress[] = {0xD8, 0x3B, 0xDA, 0x74, 0x86, 0x48};

// Structure example to send data
// Must match the receiver structure
typedef struct struct_message {
  int a;
  int b;
  int c;
  int d;
} struct_message;

// Create a struct_message called myData
struct_message myData;

esp_now_peer_info_t peerInfo;

// callback when data is sent
void OnDataSent(const uint8_t *mac_addr, esp_now_send_status_t status) {
  Serial.print("\r\nLast Packet Send Status:\t");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Delivery Success" : "Delivery Fail");
}
 
void setup() {
  // Init Serial Monitor
  Serial.begin(115200);

  //Sensor
  pinMode(tilt, INPUT);
  pinMode(fsrPin, INPUT);
  pinMode(pirPin, INPUT);
 
  // Set device as a Wi-Fi Station
  WiFi.mode(WIFI_STA);

  // Init ESP-NOW
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }

  // Once ESPNow is successfully Init, we will register for Send CB to
  // get the status of Transmitted packet
  //esp_now_register_send_cb(OnDataSent);
  esp_now_register_send_cb((esp_now_send_cb_t)OnDataSent);
  
  // Register peer
  memcpy(peerInfo.peer_addr, broadcastAddress, 6);
  peerInfo.channel = 0;
  peerInfo.encrypt = false;
  
  // Add peer        
  if (esp_now_add_peer(&peerInfo) != ESP_OK){
    Serial.println("Failed to add peer");
    return;
  }
}
 
void loop() {
  //Sensors
  tiltRead=digitalRead(tilt); //Tilt
  fsrReading = analogRead(fsrPin); //Force
  pirStat = digitalRead(pirPin);

  // Set values to send

  //Tilt values
  myData.a=tiltRead;
  Serial.print("Tilt = ");
  Serial.println(tiltRead);

  //FSR (force)
  myData.b = fsrReading;
  Serial.print("Force = ");
  Serial.println(fsrReading);

  //PIR
  myData.c = pirStat;
  Serial.print("PIR = ");
  Serial.println(pirStat);

  myData.d = false;

  
  // Send message via ESP-NOW
  esp_err_t result = esp_now_send(broadcastAddress, (uint8_t *) &myData, sizeof(myData));
   
  if (result == ESP_OK) {
    Serial.println("Sent with success");
  }
  else {
    Serial.println("Error sending the data");
  }
  delay(500);
}

```

```
//RECEIVER

#include <esp_now.h>
#include <WiFi.h>

//Screen
#include <TFT_eSPI.h>
#include <PNGdec.h>
#define SCREEN_WIDTH 240

//PNGs
#include "idle.h"
#include "idle1.h"
#include "stats.h"

//Flags
bool flagFsr=false;
bool flagPir=false;
bool flagHeart=false;

//Buzzer
int buzzer = D4;

//States PIR
int lastStatePir = 0;
int pirWidth = 0;

//States FSR
int lastStateFsr = 0;
int fsrWidth = 0;

//States tilt
int lastStateTilt = 0;
int tiltWidth = 0;

//Button
int button = D0;
int buttonState = 0;
int lastButtonState = 0;

//Heart sensor
int lastStateHeart = 0;
int heartWidth = 0;

//Timer
long interval = 500;
long intervalFsr=10000;
long changeState = 0;
long changeStateFsr=0;
bool timerRunning = false;
int startTimer = 0;

// Structure example to receive data
// Must match the sender structure
typedef struct struct_message {
  int a;
  int b;
  int c;
  int d;
} struct_message;

// Create a struct_message called myData
struct_message myData;

//Display stuff

TFT_eSPI tft = TFT_eSPI();
PNG png;

uint16_t lineBuffer[SCREEN_WIDTH];

int pngDraw(PNGDRAW *pDraw) {
  png.getLineAsRGB565(
    pDraw,
    lineBuffer,
    PNG_RGB565_BIG_ENDIAN,
    0xFFFFFFFF);

  tft.pushImage(0, pDraw->y, pDraw->iWidth, 1, lineBuffer);

  return 1;
}

// Function to display a PNG
void displayPNG(const uint8_t *image, size_t imageSize) {
  int16_t rc = png.openFLASH(
    (uint8_t *)image,
    imageSize,
    pngDraw);

  if (rc == PNG_SUCCESS) {
    png.decode(NULL, 0);
    png.close();
  } else {
    Serial.println("PNG failed to open!");
  }
}

//Data read by reciever
// callback function that will be executed when data is received
void OnDataRecv(const uint8_t *mac, const uint8_t *incomingData, int len) {
  memcpy(&myData, incomingData, sizeof(myData));
  //Serial.print("Bytes received: ");
  //Serial.println(len);
  //Serial.print("Tilt: ");
  //Serial.println(myData.a);
  //Serial.print("fsr: ");
  //Serial.println(myData.b);
  //Serial.print("pir: ");
  //Serial.println(myData.c);
  //Serial.print("pulse: ");
  //Serial.println(myData.d);
}

void setup() {
  // Initialize Serial Monitor
  Serial.begin(115200);

  //Button
  pinMode(button, INPUT);

  //Buzzer
  pinMode(buzzer, OUTPUT);

  //Display initialized
  tft.init();
  tft.setRotation(0);

  // Set device as a Wi-Fi Station
  WiFi.mode(WIFI_STA);

  // Init ESP-NOW
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }

  // Once ESPNow is successfully Init, we will register for recv CB to
  // get recv packer info
  //esp_now_register_recv_cb(OnDataRecv);
  esp_now_register_recv_cb((esp_now_recv_cb_t)OnDataRecv);
}

void loop() {

  button = digitalRead(D0);

  // PIR
  if (myData.c != 0) {
    if (lastStatePir == 0)
     {
      changeState=millis();
    }

    if (millis() - changeState >= interval && flagPir==false) {
      pirWidth += 14.5;
      flagPir=true;
    }
  }
  else if(myData.c==0)
  {
    flagPir=false;
  }
  lastStatePir = myData.c;



  // FSR
  if (myData.b <= 50 && millis()-changeStateFsr>=intervalFsr) {
    if(lastStateFsr==0)
    {
      fsrWidth += 14.5;
      changeStateFsr=millis();
    }
  }
  else if(myData.b>51 && flagFsr==false)
  {
    fsrWidth -=14.5;
    flagFsr=true;
  }
  lastStateFsr = myData.b;
  flagFsr=false;



  // Pulse
  if (myData.d > 70 && lastStateHeart <70) {
    heartWidth += 14.5;
  }
  lastStateHeart = myData.d;


  // Limit widths to 145
  pirWidth = constrain(pirWidth, 0, 145);
  fsrWidth = constrain(fsrWidth, 0, 145);
  //tiltWidth = constrain(tiltWidth, 0, 145);
  heartWidth = constrain(heartWidth, 0, 145);

  if (fsrWidth == 145) {
    tone(buzzer, 1000);
    digitalWrite(buzzer, HIGH);

    if (myData.a == 0) {
      tone(buzzer, 0);
      digitalWrite(buzzer, LOW);
      fsrWidth = 0;
    }
  }

  if (pirWidth == 145) {
    tone(buzzer, 1000);
    digitalWrite(buzzer, HIGH);

    if (myData.a == 0) {
      tone(buzzer, 0);
      digitalWrite(buzzer, LOW);
      pirWidth = 0;
    }
  }

  if (heartWidth == 145) {
    tone(buzzer, 1000);
    digitalWrite(buzzer, HIGH);

    if (myData.a == 0) {
      tone(buzzer, 0);
      digitalWrite(buzzer, LOW);
      heartWidth = 0;
    }
  }

  delay(50);

  // check if the button state has changed
  if (button != lastButtonState && button > lastButtonState) {
    // print the changed state
    button == HIGH;
    buttonState++;

    if (buttonState > 1) {
      buttonState = 0;
    }
  }

  if (buttonState == 0) {
    displayPNG(idle, sizeof(idle));
    delay(500);

    displayPNG(idle1, sizeof(idle1));
    delay(500);
  }

  if (buttonState == 1) {
    displayPNG(stats, sizeof(stats));
    tft.fillRect(60, 105, heartWidth, 15, TFT_RED);
    tft.fillRect(60, 140, fsrWidth, 15, TFT_RED);
    tft.fillRect(60, 175, pirWidth, 15, TFT_RED);
  }
  lastButtonState = button;
  delay(50);
}

```

# Setting things up:

## Xiao Round Screen:

To set up the screen I had to install some libraries, read some documentation and suffer a little. The screen was really not interested in displaying anything with the connection to my computer. At first I thought it was the libraries, because I missed a part of the documentation where it said that I had to remove and manually add a specific library. Note: read everything in more detail. Then I thought that my software was misbehaving, but it turned out that the folder in which I saved the sketch was named “Arduino projects” and it cannot have a space in the name (thank you Matti). So learning outcome number two from this device: never use space.

## Displaying an Image:

Now that the example code was working I tried to upload a random PNG to the screen. This was also not a pleasant experience, as none of the example codes for that were working for me. For this function to work, I had to transform an image into a .h file (header) and add it to the sketch. Once added it will show as another tab of the Arduino IDE window.

As I continued to try different versions and reading through forums with people with the same issues, I realized some important information that would be crucial to making the code work:

-The image has to be a PNG, not any other format, because the hex numbers on the .h file depended not only on the visual content of the image, but on the actual format of it.

-The .h file had to be inside the folder of the sketch, so the sketch had to be saved somewhere in the computer.

-The PNG had to be exactly 240px, which is the resolution of the screen.  

![](/images/2026/isidora-pesce/final-project/d1b65c4d02b48c7f5cbae7f6.jpeg)

Once the image was displayed on the screen, I drew some pictures for the design of the mobile device. I started with the character, which has a simple idle animation. To achieve this, I just uploaded both pictures, added both of them to the folder, declared them in the code and inside the loop stated that they were going to appear for half a second each with a delay, which gave it the feel of it being an animation, without having to complicate things with a GIF file.

![](/images/2026/isidora-pesce/final-project/e73bb8691564dd3a8f6078f2.jpg)

![](/images/2026/isidora-pesce/final-project/240fb27b32ce495b7291c00f.jpg)

(Each png can be transformed into a header file through this website: [https://notisrac.github.io/FileToCArray/. Once you upload a picture you need to check treat as binary and then convert](https://notisrac.github.io/FileToCArray/))  

## Adding Shapes:

That went by pretty smoothly, but then I was faced with another issue. Because the stat screen of the device had “energy bars” that showed how much anxiety, hunger or loneliness the virtual pet had, I initially thought of making different PNG files which would show different amounts of the bars filled up. But it wasn’t until I made the 30 images, that I realized that I couldn’t put two PNGs at the same time on the screen, because the pixels couldn’t be taken by different values, which meant that I had to figure out another way of plotting the life bar.

![](/images/2026/isidora-pesce/final-project/07d25e25e722e944d67f4dd8.jpeg)

(trying to make the shape fit properly)  

To solve this problem I thought I could make a rectangle to overlay on top of the PNG that would fill up depending on the values recorded by the sensors in the necklace, so I drew three rectangles over the three bars.

After doing this, I had to make these rectangles grow in width depending on the sensors. For this I decided:

-FSR: if there is no force in 30 seconds, then the bar will grow

-Pulse: if the pulse goes over 200bpm, then the bar will grow every 30 seconds

-PIR: if no one is detected in 30 seconds, then the bar will grow

These values are mostly to test and show the device, as it is easier with a shorter span.

After fighting with some logic issues, I managed to get one sensor to move the bars. Now, theoretically, I only needed to repeat this and make the other sensors control the remaining bars. Sadly it wasn’t that simple, for some reason, once another sensor tried to control a bar, no bars would move at all. After trying to change different things in the chunk of code that was controlling the movement for each sensor without any success, I decided to separate the width of the rectangles into variables and just make if statements to control them.

After solving that issue, I had to figure out how to make each width change depending on what I wanted each sensor to do. The PIR sensor was the one that caused most of the problems, as I could not figure out the logic I needed. But after getting some help (thank you again Matti), the width of all of the sensors were working as intended.

##   
3D Modelling:

While working on the code I also started working on the 3D model of the mobile device, basing it on devices like the ones in Sailor Moon, Digimon, Magical DoReMi and other shows I watched throughout my childhood. I tried to keep the design relatively simple because of time constraints, but I would love to make a more complex version in the future.

I made a simple heart shape, repeated it and shrank it to place it on top of the main heart, and added some wings to the smaller heart as a detail. I tried making these wings by myself initially, but as it got a bit complicated, I looked for a free model online on [https://cults3d.com/en](https://cults3d.com/en). After putting all the pieces together, I hallowed the heart and sliced it in half. Once it was cut, I added some hinges and circles for magnets on the front, that way it would close more easily.

![](/images/2026/isidora-pesce/final-project/86bea4b0c7dfe2bcb1965d65.jpg)

## Printing process:

I ended up printing it three times in total; once in a smaller scale to see if the model seemed okay in terms of structural integrity, a second time as (what I thought to be) the final version, which ended up being to small and short for the circuit to fit in, and lastly a third time, which allowed me to fit the circuit, fix the hinges and add some structure to the inside of the print to fit the button better.

![](/images/2026/isidora-pesce/final-project/3b9aaaf0c487b440616993f5.jpeg)

## Pulse sensor:

I still had to add one last sensor to the mix; the pulse sensor. I started with the classic round one, like the one from PulseSensor ([https://pulsesensor.com/](https://pulsesensor.com/)), but as I had experienced before, this sensor chose to not cooperate, and we couldn’t get a clear and real reading from it at all. One thing that is important to note with this sensor is that usually the bootleg ones do not tend to work, so it is better to be safe than sorry (even if it is a bit expensive).

After this, I tried the pulse and oximeter sensor by SparkFun ([https://www.sparkfun.com/sparkfun-pulse-oximeter-and-heart-rate-sensor-max30101-max32664-qwiic.html](https://www.sparkfun.com/sparkfun-pulse-oximeter-and-heart-rate-sensor-max30101-max32664-qwiic.html))

## Soldering:

The first thing I had to solder was the screen to the button and buzzer. Because I had no more pins left, nor I could use a breadboard to try things out, I just soldered the components to the same pins that were being used by the screen. I wouldn’t have thought that was possible, so it was some very useful findings. I have the feeling it may not be the best thing to do, but at least it seems to be possible for simple things like those two components.

After soldering that, I knew that at some point I had to solder the sender circuit together, so I could install all the components on the necklace itself, but because my project idea was a bit ambitious, I didn’t have enough time to do a proper job with actual planning of how it would be best to tackle this, which of course led to some problems.

![](/images/2026/isidora-pesce/final-project/27a8f277bc2a46176e318c97.jpeg)

## Last moments before the presentation:

The day before the presentation I had both circuits ready, working as intended. The sender code was making every sensor do what I wanted it to do, and the receiver code was also allowing me to display everything I wanted it to display the way I wanted it to. I printed my case for the screen and it was assembling time.

I first came to the realization that the case was too small, so I had to redesign some things for the circuit to fit in and print it again. While this was printing I began sewing the sensors to the necklace itself, followed by soldering the entire circuit. Because there were four sensors (or 3 sensors and a force resistor), I had a lot of things to connect to ground and 3.3V, and that’s where most issues began. I had to solder 4 cables into these pins, which is clearly too many to fit there, but because I had too little time left, I got a bit anxious and piled each one on top of the other, instead of actually finding a simpler and nicer solution. This caused them to keep breaking apart constantly and probably made the sensors stop working, because once I finished soldering and connected everything together, nothing worked anymore.

After realizing that half of my project wasn’t working anymore, I decided to go ahead and detach everything I just soldered and test each component one by one. By doing this I realized that all the sensors were working properly except for the pulse sensor. Sadly, there wasn’t much I could do about it, so I decided that instead of risking ruining more components, I would just make the necklace with more time after the course was over.

![](/images/2026/isidora-pesce/final-project/1ab4e40f2584fdc96875c6bb.jpeg)

##   
One week after:

After presenting our projects, I worked a bit more to see if I would be able to do what I initially wanted to show.

I started by planning more the steps of how to get the soldering to be less prone to fail, I drew a simple (and not very good) diagram of the connections for the sender circuit so I’ll know what to solder before doing it, and I also prepared some extra steps to make the soldering job cleaner.

![](/images/2026/isidora-pesce/final-project/fcf68de186c00c6d07a29221.jpeg)

I started by soldering the PIR sensor and it worked perfectly, but as I went on to the second one is when the issues started once more. Neither the tilt or the FSR were working, so I tested with a multimeter if the sensors were getting any voltage or if the board shorted; the sensors were getting energy and the board was not shorted, so I was left very confused. Because I was a bit frustrated I started working on the battery for the receiver circuit, which would allow my mobile device to be actually mobile and not wired. I basically soldered a button and a mini JST connector to the bottom of the Xiao S3 and circuit, as well as another JST connector to a lipo battery charger, so if I ran out of battery, I would be able to charge it without having to solder and desolder anything. And just like that the circuit was now independent and I could turn it on and off with a button so I wouldn’t waste too much battery.  

Having the receiver code done meant I had to face the sender circuit again, but after some time and help, I got into better debugging the circuit. I started by resoldering the sensors in a better way, followed by isolating each sensor with a very simple code to read their values, which yielded only zeros and lastly I checked both of these with a multimeter by themselves rather than on the circuit. The tilt sensor, as it is a switch, was tested with the beeping function to see if there was a change in states and the FSR was tested to see if the ohms fluctuated whenever pressing it. Neither of these tests were passed by the sensors, which meant they were most probably dead. This was made even more evident after seeing how replacing only the sensors (not changing the connections or code) fixed everything, so I soldered everything back together and the circuit was working!!

Because I didn’t have time, I unfortunately didn’t attach the sensors to the necklace itself, but it’s a very good motivation to continue this project onwards.

![](/images/2026/isidora-pesce/final-project/c246666e408d8742f0b425db.jpeg)

![](/images/2026/isidora-pesce/final-project/dd431bc3be2c24362061d4b3.jpeg)

(Pictures of the "finished" project (I will continue to work on it)).  

![](/images/2026/isidora-pesce/final-project/1ab4e40f2584fdc96875c6bb.jpeg)

![](/images/2026/isidora-pesce/final-project/3b9aaaf0c487b440616993f5.jpeg)

![](/images/2026/isidora-pesce/final-project/07d25e25e722e944d67f4dd8.jpeg)

![](/images/2026/isidora-pesce/final-project/27a8f277bc2a46176e318c97.jpeg)

![](/images/2026/isidora-pesce/final-project/86bea4b0c7dfe2bcb1965d65.jpg)

![](/images/2026/isidora-pesce/final-project/240fb27b32ce495b7291c00f.jpg)

![](/images/2026/isidora-pesce/final-project/cfc1bd4aa57e1f0b7c5d1d3d.jpeg)

![](/images/2026/isidora-pesce/final-project/d1b65c4d02b48c7f5cbae7f6.jpeg)

![](/images/2026/isidora-pesce/final-project/ed1b49588803068aec2719a3.jpeg)

![](/images/2026/isidora-pesce/final-project/fcf68de186c00c6d07a29221.jpeg)

![](/images/2026/isidora-pesce/final-project/c246666e408d8742f0b425db.jpeg)

![](/images/2026/isidora-pesce/final-project/dd431bc3be2c24362061d4b3.jpeg)

# Changes and future ideas:

- Implementing the sensors on the necklace.
- Add an alarm that is set off if the connection between the two circuits is lost (if someone takes the device away from the necklace).
- Change the PIR sensor to a human detection sensor for more accuracy.
- Smooth the surface of the 3D print and paint it
- It would be nice to have components on a PCB to reduce the size of the mobile device
- Having each sensor have its own solution if the alarm goes off. For example, if the anxiety bar is maxed out, it makes sense to lay down to solve the issue, but if the hunger bar is maxed out, then there should be a solution to this that makes more sense
- Install switches comfortably reachable to turn both systems on and off, as of now only the mobile device has one and it is in a bit of an uncomfortable place.