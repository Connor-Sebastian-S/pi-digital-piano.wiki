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
const int ROW_PINS[] = {15, 16, 17, 18, 8, 3, 46, 9};  // T0–T7

const int MK_PINS[]  = {
  10, 11, 12, 13, 14,   // MK0–MK4
  1, 2, 42, 41, 39,     // MK5–MK9
  40                   // MK10
};

const int BR_PINS[]  = {
  38, 37, 36, 35, 45,   // BR0–BR4
  48, 47, 4, 5, 6,      // BR5–BR9
  7                    // BR10
};
```

Rows are set as outputs, and each is set LOW one at a time during scanning.

MK and BR columns are set as inputs with pull-ups, and we read them to detect which keys are active.

## Scanning Logic
The firmware cycles through all 8 rows. For each row:

- That row is driven LOW (others are HIGH).

- The firmware checks all MK lines for a LOW signal (indicating a key has been pressed on that row).

- If a MK press is detected, it checks all BR lines for a corresponding LOW (if the Break contact has also engaged).

- It logs the detected MK and BR pair for that row.

- It waits until the MK line returns HIGH (key release) before continuing.

```cpp
#include <Arduino.h>

const int ROW_PINS[] = {15, 16, 17, 18, 8, 3, 46, 9};  // T0–T7
const int NUM_ROWS = 8;

const int MK_PINS[] = {
  10, 11, 12, 13, 14,   // MK0–MK4
  1, 2, 42, 41, 39,     // MK5–MK9
  40                   // MK10
};

const int BR_PINS[] = {
  38, 37, 36, 35, 45,   // BR0–BR4
  48, 47, 4, 5, 6,      // BR5–BR9
  7                    // BR10
};

const int NUM_MK = sizeof(MK_PINS) / sizeof(int);
const int NUM_BR = sizeof(BR_PINS) / sizeof(int);

bool last_state[NUM_MK][NUM_ROWS] = {false};

void setup() {
  Serial.begin(115200);

  for (int i = 0; i < NUM_ROWS; i++) {
    pinMode(ROW_PINS[i], OUTPUT);
    digitalWrite(ROW_PINS[i], HIGH);
  }

  for (int i = 0; i < NUM_MK; i++) {
    pinMode(MK_PINS[i], INPUT_PULLUP);
  }

  for (int i = 0; i < NUM_BR; i++) {
    pinMode(BR_PINS[i], INPUT_PULLUP);
  }

  Serial.println("🎹 Key Matrix Logger Ready");
  Serial.println("Press keys in order (A0 to C8). Each press will log MK+BR+row.");
}

void loop() {
  for (int row = 0; row < NUM_ROWS; row++) {
    for (int i = 0; i < NUM_ROWS; i++) {
      digitalWrite(ROW_PINS[i], (i == row) ? LOW : HIGH);
    }

    delayMicroseconds(10);  // Allow line to settle

    for (int mk = 0; mk < NUM_MK; mk++) {
      bool mk_pressed = (digitalRead(MK_PINS[mk]) == LOW);

      if (mk_pressed && !last_state[mk][row]) {
        int br_match = -1;
        for (int br = 0; br < NUM_BR; br++) {
          if (digitalRead(BR_PINS[br]) == LOW) {
            br_match = br;
            break;
          }
        }

        Serial.print("KEY DETECTED: ");
        Serial.print("Row="); Serial.print(row);
        Serial.print(", MK="); Serial.print(mk);
        if (br_match >= 0) {
          Serial.print(", BR="); Serial.print(br_match);
        } else {
          Serial.print(", BR=none");
        }
        Serial.println();

        while (digitalRead(MK_PINS[mk]) == LOW) {
          delay(10);
        }
      }

      last_state[mk][row] = mk_pressed;
    }
  }

  delay(1);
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