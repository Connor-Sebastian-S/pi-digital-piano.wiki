# Part 4: Scanning the Matrix – Code-Level Implementation

With the hardware decisions made and our ESP32-S3 module wired up, we turned our attention to the firmware that would handle **scanning the keyboard matrix**, **detecting key presses**, and **tracking velocity-sensitive input**.

This part of the project required careful attention to timing and signal interpretation. Below is an overview of the logic and structure of our matrix scanning firmware written in C++ using the Arduino framework.

---

## How Matrix Scanning Works

Our keybed uses a **velocity-sensitive switch matrix**, organised into:

- **8 row lines (T0–T7)**
- **22 column lines**, split between:
  - 11 **Make (MK)** columns
  - 11 **Break (BR)** columns

This gives us the ability to detect the moment a key is first pressed (Make contact) and the moment the key bottoms out (Break contact). The **time between these two events** is used to calculate the **velocity** of the key press — a critical feature for expressive digital pianos.

---

## The Hardware Setup

We defined each set of pins in the code:

```cpp
// SLAVE ESP32 - Treble Section Only
// Handles: Treble keys (48 keys)
// Outputs standardized JSON for Raspberry Pi monitoring

#include <Wire.h>
#include <ArduinoJson.h>

// TREBLE SECTION - New pins for treble T0-T7 + existing MK5-MK10, BR5-BR10
const uint8_t strobePins[8] = {4, 5, 6, 7, 15, 16, 17, 18}; // T0-T7 for TREBLE
const uint8_t makePins[6] = {8, 9, 10, 11, 12, 13}; // MK5-MK10 (treble, 6 pins)
const uint8_t breakPins[6] = {36, 37, 38, 39, 40, 41}; // BR5-BR10 (treble, 6 pins)

// Treble key states (8 strobes × 6 makes = 48 keys)
bool trebleMakeStates[8][6] = {false};
bool trebleBreakStates[8][6] = {false};
bool lastTrebleMakeStates[8][6] = {false};
bool lastTrebleBreakStates[8][6] = {false};

// Device identifier
const char* DEVICE_ID = "SLAVE_TREBLE";

void setup() {
  Serial.begin(115200);
  delay(2000);
  
  // Send initialization message
  sendStatusMessage("INIT", "Slave ESP32 - Treble section initialized");

  // Initialize treble pins
  for (int i = 0; i < 8; i++) {
    pinMode(strobePins[i], INPUT_PULLUP);
    delay(50);
  }
  
  for (int i = 0; i < 6; i++) {
    pinMode(makePins[i], INPUT_PULLDOWN);
    pinMode(breakPins[i], INPUT_PULLDOWN);
    delay(50);
  }
  
  sendStatusMessage("READY", "Treble section (48 keys) ready");
}

void loop() {
  scanTrebleKeys();
  delay(5); // Faster scanning for responsiveness
}

void scanTrebleKeys() {
  for (int strobe = 0; strobe < 8; strobe++) {
    // Activate strobe
    pinMode(strobePins[strobe], OUTPUT);
    digitalWrite(strobePins[strobe], HIGH);
    delayMicroseconds(200);
    
    // Read treble contacts (6 make/break pairs for treble)
    for (int make = 0; make < 6; make++) {
      bool makePressed = (digitalRead(makePins[make]) == HIGH);
      bool breakPressed = (digitalRead(breakPins[make]) == HIGH);
      
      // Detect treble make changes
      if (makePressed && !lastTrebleMakeStates[strobe][make]) {
        int keyNumber = 40 + make * 8 + strobe; // 40-87 for treble
        sendKeyEvent(keyNumber, "make", "press", strobe, make);
      }
      else if (!makePressed && lastTrebleMakeStates[strobe][make]) {
        int keyNumber = 40 + make * 8 + strobe;
        sendKeyEvent(keyNumber, "make", "release", strobe, make);
      }
      
      // Detect treble break changes
      if (breakPressed && !lastTrebleBreakStates[strobe][make]) {
        int keyNumber = 40 + make * 8 + strobe;
        sendKeyEvent(keyNumber, "break", "press", strobe, make);
      }
      else if (!breakPressed && lastTrebleBreakStates[strobe][make]) {
        int keyNumber = 40 + make * 8 + strobe;
        sendKeyEvent(keyNumber, "break", "release", strobe, make);
      }
      
      lastTrebleMakeStates[strobe][make] = makePressed;
      lastTrebleBreakStates[strobe][make] = breakPressed;
      trebleMakeStates[strobe][make] = makePressed;
      trebleBreakStates[strobe][make] = breakPressed;
    }
    
    // Deactivate strobe
    pinMode(strobePins[strobe], INPUT_PULLUP);
    delayMicroseconds(150);
  }
}

void sendKeyEvent(int keyNumber, const char* contactType, const char* action, int strobe, int make) {
  StaticJsonDocument<200> doc;
  
  doc["device"] = DEVICE_ID;
  doc["type"] = "key";
  doc["timestamp"] = millis();
  doc["key_number"] = keyNumber;
  doc["section"] = "treble";
  doc["contact"] = contactType;
  doc["action"] = action;
  doc["strobe"] = strobe;
  doc["make"] = make;
  
  String output;
  serializeJson(doc, output);
  Serial.println(output);
}

void sendStatusMessage(const char* status, const char* message) {
  StaticJsonDocument<200> doc;
  
  doc["device"] = DEVICE_ID;
  doc["type"] = "status";
  doc["timestamp"] = millis();
  doc["status"] = status;
  doc["message"] = message;
  
  String output;
  serializeJson(doc, output);
  Serial.println(output);
}
```

## What This Gives Us
This matrix scanning approach:

- Identifies which key was pressed by combining MK index, BR index, and the active row.

- Tracks key events individually and debounces them naturally by checking for state changes.

- Logs velocity info by measuring time between MK and BR — to be added in the next firmware iteration.

- Can scale easily from detecting single keypresses to full polyphony.

We chose to log all detected events to serial for now. This helps us validate hardware behaviour before integrating with our MIDI or sound generation layer.

## What’s Next?
Future firmware updates will focus on:

- Calculating velocity from MK–BR timing

- Buffering and sending key events as MIDI messages

- Communicating key and pedal states to the Raspberry Pi

- Integrating pedal switch reading alongside key matrix scanning

With this foundation, our ESP32 is ready to serve as a dedicated controller for translating physical input into expressive digital signals.