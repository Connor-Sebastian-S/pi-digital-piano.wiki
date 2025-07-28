# Part 2: Understanding the Keyboard Matrix

The keyboard is the heart of the digital piano, and getting to grips with how it works electrically is essential for rebuilding the system from scratch. In this part, I document my research into the keyboard’s wiring, matrix layout, and how velocity-sensitive switches are arranged.

---

## Overview of the Keyboard Connection

The piano’s 88 keys are split into two sections connected via two ribbon cables:

- **J4 (Treble section)**  
- **J5 (Bass section)**

Each section uses a matrix of switches arranged as rows and columns, enabling the electronics to detect which keys are pressed by scanning these lines.

---

## Matrix Dimensions

| Section | Columns | Rows | Keys | Switches (Make + Break) |
|---------|---------|------|------|------------------------|
| Bass    | 10      | 8    | 40   | 80                     |
| Treble  | 12      | 8    | 48   | 96                     |
| **Total** | **22**   | **8**  | **88** | **176**                 |

The Bass and Treble matrices combine to form a full 88-key layout:

- **Rows:** 8 total, labelled T0 through T7, duplicated on both connectors for convenience  
- **Columns:** 22 total, split as:  
  - Bass: 10 columns (MK0-4, BR0-4, plus MK10/BR10)  
  - Treble: 12 columns (MK5-9, BR5-9)  

---

## Ribbon Cable Pinouts

Each ribbon cable is a 20-pin (10x2) connector.

### Bass Cable (J5)

- 8 pins — Rows T0 to T7  
- 10 pins — Bass columns (Make and Break lines): MK0-4, BR0-4, plus MK10, BR10  
- 2 pins — Likely ground, power, or duplicates for signal integrity  

### Treble Cable (J4)

- 8 pins — Rows T0 to T7 (duplicated)  
- 12 pins — Treble columns (Make and Break lines): MK5-9, BR5-9  

## Original diagram

I found a service manual hidden online which detailed how a similar piano - from the same brand - worked. In this, there were a number of schematics; this one below shows the details for the Bass and Treble cables. This is what helped me begin to understand how it worked. We can see the two ribbon connectors on the right, with their pins labelled. 

![](https://github.com/Connor-Sebastian-S/pi-digital-piano/blob/main/keyboard_diagram.png?raw=true)
---

## How the Keyboard Matrix Works

### Rows and Columns

Each key on the keyboard connects a specific row and column line via velocity-sensitive switches. The controller scans the matrix by driving signals on columns and reading rows (or vice versa), detecting which keys are pressed based on closed circuits at intersections.

### Make and Break Switches (MK and BR)

Velocity sensitivity is achieved by using two contacts per key: **Make** and **Break** switches.

- **Make switch (MK):** Closes first when a key is pressed  
- **Break switch (BR):** Opens shortly after the Make switch closes  

By measuring the time difference between the Make and Break switch signals, the system calculates how quickly the key was pressed, translating this into velocity (how hard the key was struck).

### Velocity Sensing

This dual-switch design allows for precise velocity measurement because the timing between the two switch contacts indicates the speed of key press or release, enabling expressive playing dynamics.

---

## Summary: I/O Requirements

To fully scan all 88 velocity-sensitive keys, the system requires:

- **8 Row lines (T0-T7)** — only need one set since rows are duplicated on both cables  
- **22 Column lines**  
  - 10 columns on Bass (Make and Break lines combined)  
  - 12 columns on Treble (Make and Break lines combined)  

**Total unique I/O signals needed:** approximately **30** lines.

---

## What’s Next?

The goal now is to replicate this scanning process using the Raspberry Pi’s GPIO pins, accurately detecting key presses and velocities. This will involve:

- Wiring the 30 lines to Pi GPIOs  
- Developing firmware/software to scan the matrix rapidly  
- Implementing velocity calculation from the Make/Break timing  

With this knowledge of the keyboard matrix and velocity switches, the foundation is set for capturing the essence of the original piano’s expressive playing.  
