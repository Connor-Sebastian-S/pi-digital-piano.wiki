# Part4: Scanning the Matrix – Code-Level Implementation

With the hardware decisions made and our ESP32-S3 module wired up, we turned our attention to the firmware that would handle **scanning the keyboard matrix**, **detecting key presses**, and **tracking velocity-sensitive input**.

This part of the project required careful attention to timing and signal interpretation. Below is an overview of the logic and structure of our matrix scanning firmware written in C++ using the Arduino framework.

---

## 🧠 How Matrix Scanning Works

Our keybed uses a **velocity-sensitive switch matrix**, organised into:

- **8 row lines (T0–T7)**
- **22 column lines**, split between:
  - 11 **Make (MK)** columns
  - 11 **Break (BR)** columns

This gives us the ability to detect the moment a key is first pressed (Make contact) and the moment the key bottoms out (Break contact). The **time between these two events** is used to calculate the **velocity** of the key press — a critical feature for expressive digital pianos.

---

## 🧰 The Hardware Setup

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

## 🔍 Scanning Logic
The firmware cycles through all 8 rows. For each row:

- That row is driven LOW (others are HIGH).

- The firmware checks all MK lines for a LOW signal (indicating a key has been pressed on that row).

- If a MK press is detected, it checks all BR lines for a corresponding LOW (if the Break contact has also engaged).

- It logs the detected MK and BR pair for that row.

- It waits until the MK line returns HIGH (key release) before continuing.