# Part 3: Integrating the Keys and Pedals

Now that we had a solid understanding of the keyboard matrix and pedal layout, the next step was figuring out how to integrate all 88 keys and the three pedals into a working system. This turned out to be more complicated than just wiring everything directly into a Raspberry Pi — we quickly hit the limitations of what the Pi’s GPIO pins could handle.

---

## The Pedals

Let’s start with the simpler part: the pedals. There are three of them — soft, sostenuto, and sustain — and they’re electrically straightforward. The pedal unit uses **four wires**:

- **1 common ground (earth)**
- **3 signal wires** — one per pedal

These are just **on/off switches**, meaning that when a pedal is pressed, its circuit closes. No complex velocity or pressure sensing — just a binary state. This makes them easy to read from any GPIO-capable microcontroller or computer.

---

## The Keys: A Bigger Challenge

As detailed in the previous chapter, the keys form a **22-column x 8-row matrix** and use **velocity-sensitive** switches (Make/Break). Reading this matrix reliably requires:

- **30 GPIO lines minimum**
  - 8 for the row lines (T0–T7)
  - 22 for the column lines (MK/BR0–10)

Unfortunately, the **Raspberry Pi doesn't have enough GPIO pins** to handle this directly. The Pi (e.g. the 4B or 5) has **around 26 usable GPIOs**, but not all of them are ideal for fast matrix scanning:

- Some GPIOs are used for system functions (I2C, SPI, UART, etc.)
- Others are less suitable for high-speed digital reads
- The Pi’s GPIO performance in Linux is not real-time — latency can vary due to the OS

### Why Not Just Use a Multiplexer?

We considered using **multiplexers or shift registers** to expand the GPIOs, but this adds complexity, latency, and still doesn't solve the underlying issue of **real-time input scanning** — especially when velocity sensitivity is involved, which demands tight timing between Make and Break contacts.

---

## Enter the ESP32-S3

To solve this, we introduced an **ESP32-S3 microcontroller module**.

### Why the ESP32-S3?

The ESP32-S3 has several major advantages:

- ✅ **Plenty of GPIOs** — over 40 available in most configurations  
- ✅ **Real-time capabilities** — it can run bare-metal or with RTOS for predictable timing  
- ✅ **High-speed processing** — ideal for scanning the matrix quickly and accurately  
- ✅ **USB, UART, and WiFi/Bluetooth** — makes it easy to communicate with the Pi  
- ✅ **Low power consumption**  
- ✅ **Built-in support for advanced IO operations**  

The ESP32-S3 can easily handle the entire matrix scan, calculate the velocity of each keypress, and monitor the state of the pedals. Then, it simply **sends the interpreted input data to the Pi** for further processing and sound generation.

### How It Works

- The **ESP32-S3** scans:
  - The **88-key matrix**
  - The **3 pedal switches**
- It interprets key events and pedal states in real-time
- It **sends structured data** (likely via USB serial or UART) to the **Raspberry Pi**
- The Pi:
  - Interprets the input data
  - Converts key/pedal states to MIDI messages
  - Handles sound generation or forwards MIDI externally

---

## Why the Pi Is Still Central

Even though the ESP32 does the scanning, the **Raspberry Pi remains the brain** of the system:

- It runs the **main software stack**
- It may handle **synthesis** (e.g., FluidSynth or Pianoteq)
- It provides a user interface and connects to external devices
- It can record MIDI or output audio

This **division of labour** between the ESP32-S3 and Raspberry Pi allows us to get the best of both worlds: **real-time performance** and **flexible, powerful processing**.

---

## Summary

We tackled the integration challenge by offloading input reading from the Raspberry Pi to an **ESP32-S3 module**. This allowed us to:

- Monitor all 88 keys with their velocity-sensitive switches
- Read all three pedals reliably
- Avoid the Pi's GPIO limitations
- Maintain real-time responsiveness

With this architecture, we're now ready to develop the software layer that will turn these low-level signals into playable music.
