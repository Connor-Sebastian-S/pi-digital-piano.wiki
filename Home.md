# Chapter 1: Peering Inside a Silent Piano

Welcome to the first page of the Raspberry Pi Digital Piano rebuild wiki. Here you’ll find a step‑by‑step account of how I stripped down a defunct digital piano, mapped its wiring, and decided to re‑architect it around a Raspberry Pi “brain”. All spelling uses UK conventions.

---

## 📖 Overview

When my digital piano went dark—its factory circuit boards dead—I embarked on a teardown to discover what really went wrong. This page documents:

1. The disassembly process  
2. How I mapped wires and signals  
3. Fault isolation and key findings  
4. The decision to scrap the OEM boards  
5. A glimpse at next steps

---

## 🛠 Disassembly and Testing

1. **Preparation**  
   - Cleared a bench with good lighting  
   - Collected tools: screwdrivers, multimeter, notebook  

2. **Panel Removal**  
   - Detached all outer panels and the faceplate  
   - Removed control knobs, power switch, MIDI, USB and power ports  

3. **Keyboard & Pedal Access**  
   - Unplugged “Bass” and “Treble” keybed cables  
   - Disconnected pedal harness (sustain, soft, sostenuto)  

4. **Speaker Leads**  
   - Exposed four speaker wires:  
     - Two at 6 Ω (woofers)  
     - Two at 8 Ω (tweeters)  

5. **Circuit Boards Identified**  
   - **Interface Board**: handles inputs, key matrix, pedals, power, MIDI/USB  
   - **Sound Board**: processes audio and drives the speakers  

---

## 🔍 Investigation & Fault Isolation

- **Voltage & Continuity Checks**  
  - Measured +5 V, +3.3 V and GND rails on both boards  
  - Ran continuity tests on every ribbon and header  

- **Signal Tracing**  
  - Labelled each harness in my notebook and wiring diagram  
  - Tracked which lines originate from the interface board versus the sound board  

- **Key Discovery**  
  - With both boards connected, piano remained silent  
  - Unplugging the ribbon from interface→sound board caused system to boot (LED/display active, but no sound)  

---

## 💡 Decision Point

- **OEM Replacement**  
  - Quotation: ~£400 for a factory sound board  
- **DIY Rebuild**  
  - Decided to leverage this teardown as the foundation for a full redesign  
  - Retained only:  
    - Keyboard mechanism  
    - Pedals  
    - Speaker drivers  
    - Chassis  

---

## 🚀 Next Steps

1. **Key Matrix Scanning**  
   - Map each key row/column to Raspberry Pi GPIO pins  
2. **Custom MIDI Interface**  
   - Implement USB‑MIDI bridge in Python (e.g. `python-rtmidi`)  
3. **Audio Engine Integration**  
   - Experiment with FluidSynth + SF2 sample libraries  
4. **Amplifier Stage Design**  
   - Low‑latency amp circuit for original speakers  
5. **Prototype Build**  
   - Assemble Pi, wiring harness, amplifier and test basic functionality  

---

