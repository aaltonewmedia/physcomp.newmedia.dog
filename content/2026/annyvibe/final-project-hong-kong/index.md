---
title: Final Project-Hong Kong
date: 2026-12-11T12:46:00Z
authors:
  - annyvibe
image: /images/2026/annyvibe/Final/33c7da0e5baa45b37e507cf3.png
bgimage: 8d152dcfd601a3998b884d51.jpg
showBgImage: true
showComments: true
heroStyle: background
draft: false
---
# **Monsoon / 季候風**

*A miniature Hong Kong, played live*

### **Description**

Monsoon is a small audio-visual performance inspired by The Weeknd's song "Hong Kong". It recreates a little Hong Kong street inside a clear acrylic hood, where projected visuals, neon street lights and a moving tram turn the scene into a night-time memory of the city.

The performance is played live with a handmade wireless controller. Its knobs and spinning discs light up the street, drive the tram, switch between scenes and bring wind and afterimages into the visuals. The visuals are built in TouchDesigner, while an ESP32 in the controller and a Raspberry Pi Pico in the installation connect the physical scene to the screen.

The work has three parts.

**The installation.** A laser-cut acrylic base holds a street printed on paper, a building and a small tram. Above it, a three-sided acrylic hood (two sides and a top) frames the scene, and the open back is covered with mesh fabric. Inside the base, a Raspberry Pi Pico 2 W on a custom board drives a 120-LED WS2812 strip and a NEMA 17 stepper motor through a TMC2209 driver. The motor pulls a GT2 belt under the base top, and the tram is connected to the belt through a slot cut along its track, so it travels along the street.

![](/images/2026/annyvibe/Final/d25fc3bc28b145d7e74cb196.jpg)

**The controller.** A laser-cut acrylic box with four rotary encoders (turn and press), four latching buttons and two spinning CD discs. A Seeed XIAO ESP32-S3 reads all the inputs through two 74HC4051 multiplexers and sends them over Wi-Fi as OSC messages. The Pico runs its own Wi-Fi access point, so the controller talks to both the installation and TouchDesigner without any cable between them.

![](/images/2026/annyvibe/Final/eb6b6111e72e9135203c0d01.jpg)

![](/images/2026/annyvibe/Final/de09091770446f3e7cd29e9e.jpg)

**The visuals.** TouchDesigner plays a timeline synced to the song. It opens with an intro of "HONG KONG / 香港" jump-cutting in red, white and grey on black, with an old DV look. Then come video scenes (a taxi ride, rain on glass over a street, a Wong Kar-wai-style smear). The Faye Wong sample section is the emotional peak: three thermal-imaging-style scenes cut on the beat, ending with a flashback.

![](/images/2026/annyvibe/Final/33c7da0e5baa45b37e507cf3.png)

![](/images/2026/annyvibe/Final/7bd5beffc7deae032c840930.png)

![](/images/2026/annyvibe/Final/86fd95c68b9c8547cd7cbd46.png)

![](/images/2026/annyvibe/Final/3e8b3501032554923611f1e3.png)

![](/images/2026/annyvibe/Final/dc2aac1d1a703f1844533dd8.png)

![](/images/2026/annyvibe/Final/9c47ae88e7adef3c05789234.png)

During the performance:

- One button starts the music and the show.
- The first knob turns the street lights on. Turning right goes from warm light to brighter warm light, then switches to colourful neon and keeps getting brighter. Pressing it switches the lights on or off.
- The second knob switches between visuals.
- The third knob drives the tram, one step per click, left or right.
- The fourth knob degrades the image like an old tape and sets the intensity of the effects.
- The two discs control the wind and the afterimages on screen. The faster you spin them, the stronger the effect.

The controller was designed to use every input, but this version uses only some of them.

## **Process of my work**

### **Sketch**

![](/images/2026/annyvibe/Final/6b74af24077f138b8759e941.jpg)

![](/images/2026/annyvibe/Final/2bd720d4ec9a415bde48ea87.jpg)

![](/images/2026/annyvibe/Final/bb41b8f81806662877495d06.jpg)

### **Physical Computing**  

Solder Pico and motor driver and other components to a PCB board  
Connect Pico with LED and motor  
Connect encoders and buttons with ESP 32

![](/images/2026/annyvibe/Final/3cb2e4a192bf716ee121d15a.jpg)

![](/images/2026/annyvibe/Final/461345eb405e73d69b549294.jpg)

![](/images/2026/annyvibe/Final/b8d28b8a2e566e57c90155da.jpg)

###   
**Laser cutting &amp; 3D printing**  

![](/images/2026/annyvibe/Final/4f1e6231ab4f28ba58de163d.jpg)

![](/images/2026/annyvibe/Final/8166a7d3aeb7345ab0822264.jpg)

![](/images/2026/annyvibe/Final/6df6ed11429058f1e70e47e4.png)

![](/images/2026/annyvibe/Final/69b5f34cf7457fb130cf568e.png)

![](/images/2026/annyvibe/Final/8774b6ef57395ec3784531e4.jpg)

###   
**Code**

ESP32

```
#include <ArduinoOSCWiFi.h>

const char* WIFI_SSID = "HK-Taxi";
const char* WIFI_PASS = "hongkong123";
const char* PICO_HOST = "192.168.4.1";    
const char* TD_HOST   = "192.168.4.17";
const bool  SEND_TO_TD = true;            
const int   OSC_PORT  = 9000;

const int KNOB_MAX = 40;         
const int STEPS_PER_CLICK = 4;   
const int8_t TABLE[16] = {0, -1, 1, 0, 1, 0, 0, -1, -1, 0, 0, 1, 0, 1, -1, 0};

// ---------- Two 74HC4051 multiplexers ----------
const int S0 = D4, S1 = D5, S2 = D8;
const int CHIP_A = D9, CHIP_B = D10;

const int KNOB_A_CH[4] = {3, 1, 4, 7};   // pins 12, 14, 1, 4
const int KNOB_B_CH[4] = {0, 2, 6, 5};   // pins 13, 15, 2, 5
const int PRESS_CH[4]  = {4, 6, 7, 5};   // pins 1, 2, 4, 5
const int BUTTON_CH[4] = {2, 1, 3, 0};   // pins 15, 14, 12, 13

int readCh(int sigPin, int ch) {          // 1 = open, 0 = connected to GND
  digitalWrite(S0, ch & 1);
  digitalWrite(S1, (ch >> 1) & 1);
  digitalWrite(S2, (ch >> 2) & 1);
  delayMicroseconds(10);
  return digitalRead(sigPin);
}

// ---------- Knobs ----------
uint8_t knobAB[4];
long knobSteps[4] = {0, 0, 0, 0};
uint8_t readKnob(int i) {
  return (readCh(CHIP_A, KNOB_A_CH[i]) << 1) | readCh(CHIP_A, KNOB_B_CH[i]);
}

// ---------- Discs  ----------
const int DISC_A[2] = {D2, D0};   // disc 1 is on D2/D3, disc 2 on D0/D1
const int DISC_B[2] = {D3, D1};
volatile long discSteps[2] = {0, 0};
volatile uint8_t discAB[2] = {0, 0};
void IRAM_ATTR discUpdate(int i) {
  uint8_t ab = (digitalRead(DISC_A[i]) << 1) | digitalRead(DISC_B[i]);
  discSteps[i] += TABLE[((discAB[i] << 2) | ab) & 0x0F];
  if (discSteps[i] < 0) discSteps[i] = 0;    // never below 0
  discAB[i] = ab;
}
void IRAM_ATTR discIsr0() { discUpdate(0); }
void IRAM_ATTR discIsr1() { discUpdate(1); }

// ---------- Debounce ----------
struct Debounced {
  unsigned long holdMs;
  bool stable = false;
  bool last = false;
  unsigned long since = 0;
  Debounced(unsigned long ms) : holdMs(ms) {}
  bool update(bool raw) {               // returns true when the stable state changes
    unsigned long now = millis();
    if (raw != last) { last = raw; since = now; return false; }
    if (raw != stable && now - since >= holdMs) { stable = raw; return true; }
    return false;
  }
};

const unsigned long BUTTON_HOLD_MS = 80;    // if buttons switch by themselves again, try 150
Debounced buttons[4] = {Debounced(BUTTON_HOLD_MS), Debounced(BUTTON_HOLD_MS), Debounced(BUTTON_HOLD_MS), Debounced(BUTTON_HOLD_MS)};
Debounced presses[4] = {Debounced(20), Debounced(20), Debounced(20), Debounced(20)};

// ---------- OSC ----------
const char* KNOB_ADDR[4]   = {"/knob1", "/knob2", "/knob3", "/knob4"};
const char* PRESS_ADDR[4]  = {"/press1", "/press2", "/press3", "/press4"};
const char* BUTTON_ADDR[4] = {"/button1", "/button2", "/button3", "/button4"};
const char* DISC_ADDR[2]   = {"/disc1", "/disc2"};

int lastKnobSent[4] = {-1, -1, -1, -1};
long lastDiscSent[2] = {-1, -1};

void sendQuiet(const char* addr, int value) {
  if (WiFi.status() != WL_CONNECTED) return;   // not connected: skip sending
  OscWiFi.send(PICO_HOST, OSC_PORT, addr, value);
  if (SEND_TO_TD) OscWiFi.send(TD_HOST, OSC_PORT, addr, value);
}

void sendOsc(const char* addr, int value) {
  Serial.print(addr);
  Serial.print(" ");
  Serial.println(value);
  sendQuiet(addr, value);
}

int knobValue(int i) { return knobSteps[i] / STEPS_PER_CLICK; }

// ---------- Wi-Fi ----------
void connectWiFi() {
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);               // no Wi-Fi power saving: much lower delay
  WiFi.setAutoReconnect(true);        // reconnects by itself if the Pico restarts
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting to ");
  Serial.println(WIFI_SSID);
}

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("controller v5 starting");
  Serial.print("Sending to Pico ");
  Serial.print(PICO_HOST);
  Serial.print(" and TouchDesigner ");
  Serial.println(TD_HOST);

  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(CHIP_A, INPUT_PULLUP);
  pinMode(CHIP_B, INPUT_PULLUP);
  for (int i = 0; i < 4; i++) knobAB[i] = readKnob(i);

  for (int i = 0; i < 2; i++) {
    pinMode(DISC_A[i], INPUT_PULLUP);
    pinMode(DISC_B[i], INPUT_PULLUP);
    discAB[i] = (digitalRead(DISC_A[i]) << 1) | digitalRead(DISC_B[i]);
  }
  attachInterrupt(digitalPinToInterrupt(DISC_A[0]), discIsr0, CHANGE);
  attachInterrupt(digitalPinToInterrupt(DISC_B[0]), discIsr0, CHANGE);
  attachInterrupt(digitalPinToInterrupt(DISC_A[1]), discIsr1, CHANGE);
  attachInterrupt(digitalPinToInterrupt(DISC_B[1]), discIsr1, CHANGE);

  connectWiFi();   // does not wait: the controls keep working while it connects
}

void loop() {
  OscWiFi.update();
  static bool wasConnected = false;
  static unsigned long lastReport = 0;
  wl_status_t st = WiFi.status();
  bool connected = (st == WL_CONNECTED);
  if (connected && !wasConnected) {
    Serial.print("WiFi connected, IP = ");
    Serial.println(WiFi.localIP());
  }
  if (!connected && millis() - lastReport >= 5000) {
    lastReport = millis();
    Serial.print("WiFi not connected, status = ");
    Serial.println((int)st);   // 1 = hotspot not found, 4 = wrong password, 6 = disconnected / still connecting
  }
  wasConnected = connected;

  // Knobs: read as often as possible, keep inside 0 ~ KNOB_MAX
  for (int i = 0; i < 4; i++) {
    uint8_t ab = readKnob(i);
    knobSteps[i] += TABLE[((knobAB[i] << 2) | ab) & 0x0F];
    if (knobSteps[i] < 0) knobSteps[i] = 0;
    if (knobSteps[i] > (long)KNOB_MAX * STEPS_PER_CLICK) knobSteps[i] = (long)KNOB_MAX * STEPS_PER_CLICK;
    knobAB[i] = ab;
  }

  // Presses (1 = pressed) and latching buttons (1 = locked down; read inverted)
  for (int i = 0; i < 4; i++) {
    if (presses[i].update(readCh(CHIP_B, PRESS_CH[i]) == 0)) {
      sendOsc(PRESS_ADDR[i], presses[i].stable ? 1 : 0);
    }
    if (buttons[i].update(readCh(CHIP_B, BUTTON_CH[i]) == 1)) {
      sendOsc(BUTTON_ADDR[i], buttons[i].stable ? 1 : 0);
    }
  }

  // Send knob and disc changes at most 100 times per second
  static unsigned long lastSend = 0;
  if (millis() - lastSend >= 10) {
    lastSend = millis();
    for (int i = 0; i < 4; i++) {
      int v = knobValue(i);
      if (v != lastKnobSent[i]) {
        lastKnobSent[i] = v;
        sendOsc(KNOB_ADDR[i], v);
      }
    }
    for (int i = 0; i < 2; i++) {
      long d = discSteps[i];
      if (d != lastDiscSent[i]) {
        lastDiscSent[i] = d;
        sendOsc(DISC_ADDR[i], (int)d);
      }
    }
  }

  static unsigned long lastSync = 0;
  if (connected && millis() - lastSync >= 1000) {
    lastSync = millis();
    for (int i = 0; i < 4; i++) {
      sendQuiet(BUTTON_ADDR[i], buttons[i].stable ? 1 : 0);
      sendQuiet(PRESS_ADDR[i], presses[i].stable ? 1 : 0);
      sendQuiet(KNOB_ADDR[i], knobValue(i));
    }
    for (int i = 0; i < 2; i++) {
      sendQuiet(DISC_ADDR[i], (int)discSteps[i]);
    }
  }
}

```

Pico

```
#include <Adafruit_NeoPixel.h>
#include <ArduinoOSCWiFi.h>

// ---------- Wi-Fi hotspot + OSC ---------
const char* AP_SSID = "HK-Taxi";
const char* AP_PASS = "hongkong123";   // at least 8 characters
const int   OSC_PORT = 9000;
const IPAddress AP_IP(192, 168, 4, 1);
const IPAddress AP_GATEWAY(192, 168, 4, 1);
const IPAddress AP_SUBNET(255, 255, 255, 0);


#define FAN_PIN     -1    

#define LED_PIN     16
#define BUTTON_PIN  17
#define NUM_LEDS    120
#define KNOB_MAX        40    
#define KNOB_HALF       20   
#define MIN_BRIGHTNESS  1    
#define MAX_BRIGHTNESS  50  
#define SPEED       3.0   

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

const uint32_t WARM = Adafruit_NeoPixel::Color(255, 120, 20);

// ---------- Bus stepper motor (TMC2209) ----------
#define STEP_PIN    11    
#define DIR_PIN     10     
#define EN_PIN      15    

#define MICROSTEPS      8                             
#define STEPS_PER_MM    (200.0f * MICROSTEPS / 40.0f)   
#define TRAVEL_MM       70      
#define JOG_MM          3       
#define INVERT_DIR      0      
#define MAX_SPEED_MM_S  50      
#define MIN_SPEED_MM_S  4       
#define ACCEL_MM_S2     120    

long motorPos = 0;              
volatile long motorTarget = 0;  
float motorSpeed = 0;           
int motorDir = 1;               
unsigned long lastStepUs = 0;

void motorUpdate() {
  const float a = ACCEL_MM_S2 * STEPS_PER_MM;
  const float vmax = MAX_SPEED_MM_S * STEPS_PER_MM;
  const float vmin = MIN_SPEED_MM_S * STEPS_PER_MM;
  long dist = motorTarget - motorPos;
  if (dist == 0 && motorSpeed <= vmin) {      
    motorSpeed = 0;
    return;
  }
  float v = motorSpeed < vmin ? vmin : motorSpeed;
  if (micros() - lastStepUs < (unsigned long)(1000000.0f / v)) return;
  lastStepUs = micros();

  int want = dist > 0 ? 1 : (dist < 0 ? -1 : motorDir);
  if (motorSpeed <= vmin && want != motorDir) {            
    motorDir = want;
  }
  digitalWrite(DIR_PIN, ((motorDir > 0) ^ INVERT_DIR) ? HIGH : LOW);
  float stopSteps = motorSpeed * motorSpeed / (2.0f * a);
  if (want != motorDir || dist == 0 || labs(dist) <= stopSteps) {
    motorSpeed -= a / v;                                    
    if (motorSpeed < vmin) motorSpeed = vmin;
  } else {
    motorSpeed += a / v;                                   
    if (motorSpeed > vmax) motorSpeed = vmax;
  }
  if (dist == 0 && motorSpeed <= vmin) return;              
  digitalWrite(STEP_PIN, HIGH);
  delayMicroseconds(3);
  digitalWrite(STEP_PIN, LOW);
  motorPos += motorDir;
}

volatile int mode = 0;                  
volatile bool ledOn = true;            
volatile bool ledPower = true;        
volatile int knob1 = 10;              
volatile int knob3 = 0;                 
volatile bool knob3Known = false;       
volatile bool ledChanged = false;       
volatile bool brightnessChanged = false;
volatile int lastPress1 = 0;
uint8_t level8 = 80;                    
int warmPhase = 0;                      
bool fanOn = false;


uint32_t dim(uint32_t c) {
  uint8_t r = (c >> 16) & 0xFF, g = (c >> 8) & 0xFF, b = c & 0xFF;
  r = (r * level8 + 127) / 255;
  g = (g * level8 + 127) / 255;
  b = (b * level8 + 127) / 255;
  return ((uint32_t)r << 16) | ((uint32_t)g << 8) | b;
}
void px(int i, uint32_t c) { strip.setPixelColor(i, dim(c)); }

void setFan(bool on) {
  fanOn = on;
  if (FAN_PIN >= 0) digitalWrite(FAN_PIN, on ? HIGH : LOW);
}

uint8_t knobToBrightness(int k) {
  if (k < 1) k = 1;
  if (k > KNOB_MAX) k = KNOB_MAX;
  float t = (float)(((k > KNOB_HALF) ? k - KNOB_HALF : k) - 1) / (KNOB_HALF - 1);  // inside its half
  return MIN_BRIGHTNESS + (MAX_BRIGHTNESS - MIN_BRIGHTNESS) * t * t;
}

void drawWarm() {
  for (int i = 0; i < NUM_LEDS; i++) px(i, (i % 2 == warmPhase) ? WARM : 0);
  strip.show();
}

// knob1 decides LED on/off, mode and brightness
void applyKnob1(int k) {
  if (k < 0) k = 0;
  if (k > KNOB_MAX) k = KNOB_MAX;
  if (k != knob1) ledPower = true;      
  knob1 = k;
  bool on = (k > 0) && ledPower;
  int m = (k > KNOB_HALF) ? 1 : 0;
  if (on != ledOn || m != mode) {
    ledOn = on;
    mode = m;
    ledChanged = true;
  }
  brightnessChanged = true;
}


void jogTram(int clicks) {
  long travel = (long)(TRAVEL_MM * STEPS_PER_MM);
  long t = motorTarget + (long)(clicks * JOG_MM * STEPS_PER_MM);
  if (t < 0) t = 0;
  if (t > travel) t = travel;
  motorTarget = t;
}
void applyKnob3(int k) {
  if (!knob3Known) {                   
    knob3Known = true;
    knob3 = k;
    return;
  }
  int d = k - knob3;
  knob3 = k;
  if (d != 0) jogTram(d);
}
bool lastButton = HIGH;
unsigned long lastPress = 0;

bool checkInput() {
  OscWiFi.update();                    
  if (brightnessChanged) {
    brightnessChanged = false;
    if (knob1 > 0) {
      level8 = knobToBrightness(knob1);
      if (ledOn && mode == 0) drawWarm();   
    }
  }
  if (ledChanged) {
    ledChanged = false;
    Serial.print("LED ");
    Serial.print(ledOn ? "on" : "off");
    Serial.print(", mode ");
    Serial.println(mode == 0 ? "warm" : "colour show");
    return true;
  }

  bool toggled = false;

  bool b = digitalRead(BUTTON_PIN);
  if (b == LOW && lastButton == HIGH && millis() - lastPress > 250) {
    lastPress = millis();
    toggled = true;
  }
  lastButton = b;


  while (Serial.available()) {
    char c = Serial.read();
    if (c == '+' || c == '-') {
      applyKnob1(knob1 + ((c == '+') ? 2 : -2));
      Serial.print("knob1 -> ");
      Serial.println(knob1);
    } else if (c == 'b') {
      jogTram(5);
      Serial.println("tram -> 5 clicks forward");
    } else if (c == 'v') {
      jogTram(-5);
      Serial.println("tram -> 5 clicks back");
    } else if (c == 'f' && FAN_PIN >= 0) {
      setFan(!fanOn);
      Serial.println(fanOn ? "Fan -> ON" : "Fan -> OFF");
    }
  }

  if (toggled) {
    mode = 1 - mode;
    Serial.print("Mode -> ");
    Serial.println(mode == 0 ? "warm" : "colour show");
  }
  return toggled;
}


bool wait(unsigned long ms) {
  ms = ms * SPEED;
  unsigned long start = millis();
  unsigned long lastCheck = 0;
  while (millis() - start < ms) {
    motorUpdate();                       
    if (millis() - lastCheck >= 5) {
      lastCheck = millis();
      if (checkInput()) return true;
    }
  }
  return false;
}


const uint8_t PALETTE[][3] = {
  {255,  20, 120},   // neon pink
  {255,  25,  25},   // neon red
  {255, 130,   0},   // amber
  {  0, 200, 110},   // jade green
  {  0, 190, 255},   // cyan
  {140,  40, 255},   // violet
};
const int NUM_COLOURS = sizeof(PALETTE) / sizeof(PALETTE[0]);


uint32_t wheel(uint16_t i, uint16_t total, uint16_t offset = 0) {
  uint16_t pos = (uint32_t)(i * 65536UL / total + offset) & 0xFFFF;
  uint32_t scaled = (uint32_t)pos * NUM_COLOURS;
  int a = scaled >> 16;
  int b = (a + 1) % NUM_COLOURS;
  uint32_t f = scaled & 0xFFFF;
  uint8_t r = PALETTE[a][0] + ((int32_t)(PALETTE[b][0] - PALETTE[a][0]) * (int32_t)f >> 16);
  uint8_t g = PALETTE[a][1] + ((int32_t)(PALETTE[b][1] - PALETTE[a][1]) * (int32_t)f >> 16);
  uint8_t bl = PALETTE[a][2] + ((int32_t)(PALETTE[b][2] - PALETTE[a][2]) * (int32_t)f >> 16);
  return strip.gamma32(strip.Color(r, g, bl));
}

void warmAlternate() {
  for (int phase = 0; phase < 2; phase++) {
    warmPhase = phase;
    drawWarm();
    if (wait(700)) return;
  }
}


bool rainbowWipe() {
  strip.clear();
  for (int i = 0; i < NUM_LEDS; i++) {
    px(i, wheel(i, NUM_LEDS));
    strip.show();
    if (wait(15)) return true;
  }
  return wait(400);
}

bool rainbowBlink(int times) {
  for (int t = 0; t < times; t++) {
    for (int i = 0; i < NUM_LEDS; i++) px(i, wheel(i, NUM_LEDS));
    strip.show();
    if (wait(300)) return true;
    strip.clear();
    strip.show();
    if (wait(300)) return true;
  }
  return false;
}


bool colourAlternate(int steps) {
  for (int s = 0; s < steps; s++) {
    int phase = s % 2;
    uint16_t offset = s * 4096;
    for (int i = 0; i < NUM_LEDS; i++) {
      px(i, (i % 2 == phase) ? wheel(i, NUM_LEDS, offset) : 0);
    }
    strip.show();
    if (wait(400)) return true;
  }
  return false;
}

bool rainbowFlow(int frames) {
  for (int f = 0; f < frames; f++) {
    for (int i = 0; i < NUM_LEDS; i++) px(i, wheel(i, NUM_LEDS, f * 512));
    strip.show();
    if (wait(20)) return true;
  }
  return false;
}


bool colourChase(int rounds) {
  const int len = 12;
  for (int r = 0; r < rounds; r++) {
    for (int head = 0; head < NUM_LEDS + len; head++) {
      strip.clear();
      for (int k = 0; k < len; k++) {
        int p = head - k;
        if (p >= 0 && p < NUM_LEDS) px(p, wheel(k, len, r * 16384));
      }
      strip.show();
      if (wait(12)) return true;
    }
  }
  return false;
}

void colourShow() {
  if (rainbowWipe()) return;
  if (rainbowBlink(4)) return;
  if (colourAlternate(8)) return;
  if (rainbowFlow(200)) return;
  if (colourChase(2)) return;
}

void setup() {
  Serial.begin(115200);
  delay(2000);
  Serial.println("Pico installation v6. Test keys: + / - = LED knob, b / v = tram forward / back, f = fan");
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(STEP_PIN, OUTPUT);
  pinMode(DIR_PIN, OUTPUT);
  if (EN_PIN >= 0) {
    pinMode(EN_PIN, OUTPUT);
    digitalWrite(EN_PIN, LOW);  
  }

  if (FAN_PIN >= 0) {
    pinMode(FAN_PIN, OUTPUT);
    digitalWrite(FAN_PIN, LOW);
  }

  // Wi-Fi hotspot for the controller and the computer
  WiFi.softAPConfig(AP_IP, AP_GATEWAY, AP_SUBNET);
  WiFi.softAP(AP_SSID, AP_PASS);
  Serial.print("Hotspot ");
  Serial.print(AP_SSID);
  Serial.print(" started, IP = ");
  Serial.println(WiFi.softAPIP());

  OscWiFi.subscribe(OSC_PORT, "/knob1", [](const int& v) {
    if (v != knob1) applyKnob1(v);
  });
  OscWiFi.subscribe(OSC_PORT, "/press1", [](const int& v) {
    if (v == 1 && lastPress1 == 0 && knob1 > 0) {   
      ledPower = !ledPower;
      ledOn = ledPower;
      ledChanged = true;
    }
    lastPress1 = v;
  });
  OscWiFi.subscribe(OSC_PORT, "/knob3", [](const int& v) {
    if (!knob3Known || v != knob3) applyKnob3(v);
  });
  OscWiFi.subscribe(OSC_PORT, "/button3", [](const int& v) {
    bool on = (v != 0);
    if (on != fanOn) {
      setFan(on);
      Serial.println(on ? "Fan -> ON" : "Fan -> OFF");
    }
  });
  strip.begin();
  strip.setBrightness(255);           
  level8 = knobToBrightness(knob1);
  strip.clear();
  strip.show();
}

void loop() {
  if (!ledOn) {                        
    strip.clear();
    strip.show();
    wait(20);
    return;
  }
  if (mode == 0) warmAlternate();
  else colourShow();
}
```

### **Touch Designer**

![](/images/2026/annyvibe/Final/0b8d70f85427be0d7aa13717.png)

![](/images/2026/annyvibe/Final/338595cfabe1888edaee677d.png)

![](/images/2026/annyvibe/Final/cae4d9106de65e9bd3ce6556.png)

![](/images/2026/annyvibe/Final/e957045550ad10ceb0646dba.png)

![](/images/2026/annyvibe/Final/14bf721d17ed28bd126c14cc.png)