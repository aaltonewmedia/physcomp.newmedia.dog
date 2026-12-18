---
title: Final Project
date: 2026-12-14T12:28:00Z
authors:
  - Amanda
showBgImage: false
showComments: true
heroStyle: background
draft: false
---
# Jari in a Cage

Jari in a Cage is a project that explores the complex relationship between independence and isolation, as well as tension between a desire for connection and personal space. The project invites the viewer to question what it means to be independent and whether independence can ultimately lead to isolation.

The soft and fluffy material Jari is made of, invites the viewer to approach, interact and even touch Jari. This fuzzy material evokes a sense of comfort and warmth that suggests that Jari is open to interaction. However, this interaction is contrasted with Jari's hard and metallic cage as well as his threatening voice. The cage acts as a physical barrier between Jari and the viewer, limiting the possibility of a meaningful interaction. In addition,  Jari’s threatening voice enhances the sense of distance, creating an unsettling contrast with his soft and harmless appearance.

On the whole, Jari in a Cage explores the paradox of wanting to remain independent while simultaneously longing for interaction and a meaningful relationship, raising questions about whether the barriers we build to protect ourselves may also be the very things keeping us isolated.

## Technical Details

Jari is made out of an electrical circuit wrapped in a yarn. The circuit consists of the following components:

- Raspberry Pi Pico 2w
- 4 ohm speaker
- amplifier
- capacitive touch sensor (MPR121)
- 5V battery
- cables

The components are connected using cables and loosely wrapped in a fluffy yarn. The material of the yarn is unknown but I found it at a really cute flea market called Kirsikka in Kerava. A 5V powerbank is used as a power source. Although capacitors and resistors can be used to enhance the sound quality, I choose to leave them out, since these components would have been harder to wrap in yarn.

The cage is made from steel wire knitted into a round  structure. The touch sensor is connected to a wire that connects to the  cage when the cage is touched.   

![](/images/2026/amanda/61d770f5567b5abaf00c06b2.png)

(other images added later when I have recovered from the flu and get to the paja)

## Reflection on Learning

Through this project, I gained a better understanding of how physical computing can be used to create interactive experiences and communicate ideas beyond the visual aspects of an object. Before this project, I mainly thought about the physical appearance and concept of the work. However, working with physical computing taught me to consider how electronics, sound, and different forms of interaction can influence the viewer's experience and contribute to the meaning of an artwork.

## The Code

The sound file is stored on the Pico's flash drive and stored there with the help of library called LittleFS. BackgroundAudioWAV library was used to play the sound file in a correct form. 

```
// Some including stuff
#include <Arduino.h>
#include <Wire.h>
#include <LittleFS.h>
#include <Adafruit_MPR121.h>

#include <BackgroundAudioWAV.h>
#include <PWMAudio.h>


//This is the pin connected to amp -> speaker
#define AUDIO_PIN 6
//Touch sensor
Adafruit_MPR121 cap = Adafruit_MPR121();

// Six sounds
const char *soundFiles[6] = {
  "/sound1.wav"
};

//Touch places on the sensor
const int touches[] = {
  0
};
//Some preventing stupid stuff
uint16_t previousTouch = 0;
uint16_t touch = 0; 
uint8_t fileBuffer[2048];
//I guess this initializes what pin is used for the audio for the librarys
PWMAudio audio(AUDIO_PIN);
//This is the player. Does all the work for me!!!
BackgroundAudioWAV player(audio);

void playSound(const char* filename){
  File file = LittleFS.open(filename, "r");

  if (file) {
    player.flush();
    while (file.available()) {
      if (player.availableForWrite() < sizeof(fileBuffer)) {
        delay(1);
        continue;
    }
    int amount = file.read(
      fileBuffer,
      sizeof(fileBuffer)
    );
    if (amount <= 0) break;
  player.write(fileBuffer, amount);
  }
  }
  file.close();
  while (!player.done()) {
    delay(1);
  }
  delay(40);
}


void setup(){
  Serial.begin(115200);
  delay(2000);

  Wire.begin();
  Wire.setClock(400000);
  //Then the scary part
  while(!LittleFS.begin()){
    Serial.println("OOPSIE with littlefs!");
    delay(500);
  }
  while (!cap.begin(0x5A)) {
    Serial.println("OOPSIE WITH MPR121");
    delay(500);
  }
  for (int i = 0; i < 1; i++) {
    Serial.println(soundFiles[i]);
      if (LittleFS.exists(soundFiles[i])) {
    Serial.println("FOUND!");
  } 
  }

  while(!player.begin()){
    Serial.println("OOPSIE WITH WAV player!");
    delay(500);
  }
}

void loop(){
  int touched = cap.touched();
  //Serial.print("Touch value: ");
  //Serial.println(touched);

  delay(10);
  int touchValue = 10;
  int padNro = -1;

  for (int i =0; i < 6; i++){
    int n = touches[i];
    int m = cap.filteredData(n);
    if(m < touchValue){
      touchValue = m;
      padNro = i;
    }
  }

      if(padNro != -1){
            Serial.println("binary");
      playSound(soundFiles[padNro]);
      previousTouch = cap.touched();
    }

  previousTouch = touched;
  delay(10);
}

```