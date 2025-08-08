Part 5 - Where things get complicated

A digital piano can be functional with just a sensor, a MIDI message, and a soundfont — but it rarely feels alive. Real pianos are physical beasts: wood, felt, and steel, all slightly imperfect, breathing with the room’s air and reacting to your touch.

This project — powered by two ESP32 devices and the Python script `monitoringc.py` — is about chasing that realism. Not just 'does it make the right note?', but *how* it makes it: the subtle clicks, the shimmer of resonating strings, the way old hammers soften over years.

You’ll see how raw key and pedal data travels from the ESP32s, through a complex modelling pipeline in Python, and finally out as MIDI commands to Fluidsynth or a custom-built audio engine. We’ll also unpack each model — what it simulates, what knobs you can turn, and why those knobs matter to a pianist’s ear.

---

## From wood and felt to bytes: ESP32 and serial communication

**Purpose in plain terms:**
The piano’s 'fingers and nerves' are the ESP32s — one handling keys, the other the pedals (and more keys). They sense exactly when a key starts moving, when it bottoms out, when a pedal lifts or drops. Without clean, reliable data here, all the realism downstream collapses.

**Technical breakdown:**
The **SerialDeviceReader** class is the doorman — opening the right ports, recognising devices, and translating raw sensor chatter into structured events. It supports both JSON and CSV-like string formats, depending on firmware. Configurable debounce filters prevent spurious triggers. Accurate timing here ensures that velocity calculations and key-action models receive realistic input.

---

## Realistic Velocity: decoding your touch

**Purpose in plain terms:**
Ever notice how the same note can be tender or sharp depending on how you hit it? That’s velocity — but in a real piano, it’s tied to more than just how hard you press. We capture these nuances so every note carries your intention.

**Technical breakdown:**
The **RealisticVelocityEngine** takes timing between sensor triggers and maps them to MIDI velocities using register-specific curves for bass, mid, and treble. Random variation simulates human imperfection. A correct velocity model is essential for dynamic response — without it, all notes feel the same regardless of your touch.

---

## Key Action: the feel under your fingers

**Purpose in plain terms:**
On an acoustic piano, pressing a key involves resistance, escapement, and bottoming out — sensations that subtly affect sound. We model these to make digital keys feel physical.

**Technical breakdown:**
The **AdvancedKeyActionEngine** simulates resistance curves, escapement points, and aftertouch depth. It also triggers mechanical noise events for key actions. Escapement points are adjustable per key, and the resulting MIDI or internal parameters affect tone and noise output.

---

## Hammer Modelling: shaping the strike

**Purpose in plain terms:**
A hammer’s felt determines much of a piano’s tone, and it changes over time. Soft felt produces warmth; hardened felt adds brilliance. We model felt wear and imperfections for realism.

**Technical breakdown:**
The **AdvancedHammerModelingEngine** calculates strike physics based on felt density, hardness layers, groove depth, asymmetry, and compression rate over time. These parameters directly control attack sharpness, brightness, and harmonic balance, and can be adjusted to simulate pianos of different ages and conditions.

---

## Strings and Resonance: the soul of the piano

**Purpose in plain terms:**
Strings don’t just play in isolation — they sing together. Slight tuning differences and stiffness create a living, shifting sound. We capture this interplay to make chords breathe.

**Technical breakdown:**
The **ComprehensiveStringResonanceEngine** models per-string inharmonicity, unison detuning, coupling between strings, and decay shaping. Adjustable coefficients allow simulation of pristine tuning or rich, chorus-like beating between strings.

---

## The Soundboard: breathing wood

**Purpose in plain terms:**
The soundboard amplifies and colours the strings. Its response changes with weather and time. We simulate this to give the sound a wooden body.

**Technical breakdown:**
The **SoundboardResonanceModel** defines resonant modes with frequency and Q values. It applies environmental drift parameters to simulate humidity and temperature effects on pitch and tone. A warped board factor can be added to emulate older instruments.

---

## The Pedals: more than on/off switches

**Purpose in plain terms:**
Pedals shape how notes sustain and blend. They can be pressed gently or fully, and make their own noises. We model these subtleties for expressive control.

**Technical breakdown:**
The **UltraAdvancedPedalSystem** tracks continuous pedal positions, supports half-pedaling, models una corda hammer shifts, and generates pedal noise sounds. This allows realistic control over sustain and tone shaping.

---

## Extras: preparations and mechanical noises

**Purpose in plain terms:**
Not all piano music is pure. Sometimes you add paper for a buzz or enjoy the clunks of the mechanism. We can add these for character.

**Technical breakdown:**
The **ExtendedTechniquesEngine** allows for prepared piano effects like muting and inserting objects between strings. Mechanical noise synthesis adds key thumps and pedal clicks to the output for realism.

---

## Output: talking to Fluidsynth and beyond

**Purpose in plain terms:**
All the realism we model needs to reach your ears. We send it to Fluidsynth or a custom synth engine so you hear the results in real time.

**Technical breakdown:**
The **MidiEngine** manages channel allocation to apply per-note pitch bends and CC changes for sample playback in Fluidsynth. The **InternalAudioEngine** can directly synthesise notes with inharmonic partials and unison spread. These ensure that playback reflects the nuances modelled upstream.

---

## Why all these parameters exist
Every adjustable parameter reflects a real physical aspect of a piano. Changing them changes the sound for the same reasons a real piano would change. By understanding each, you can shape your instrument’s personality — from concert grand to pub upright — and feel those changes under your fingers.
