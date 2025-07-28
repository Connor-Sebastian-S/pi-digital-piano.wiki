```markdown
## Chapter 1: Peering Inside a Silent Piano

When my digital piano went dark — its circuit boards lifeless and unresponsive — I knew the only way forward was to look under the hood. What started as a simple “let’s see why it won’t turn on” soon turned into a full-blown teardown, multimeter in hand.

### Disassembly Day  
I set up my workspace with a clean bench, screwdrivers at the ready, and a fresh notebook. Step by step, I removed:

- **Outer Panels and Faceplate**  
- **Control Knobs & Power Switch**  
- **MIDI, USB, and Power Ports**  
- **Bass and Treble Keyboard Cables**  
- **Pedal Connectors (Sustain, Soft, Sostenuto)**  
- **Four Speaker Leads** (two 6 Ω, two 8 Ω—likely two woofers and two tweeters)  

By the time the last screw came out, I was staring at two crowded circuit boards: the **Interface Board** (the piano’s nerve centre) and the **Sound Board** (where all the audio magic — or failure — happened).

### Mapping the Maze  
With ribbons and headers exposed, I grabbed my multimeter to chart the flow of power and signals:

- **Voltage Rails**: Checked +5 V, +3.3 V, GND across both boards.  
- **Continuity Tests**: Ensured no shorts or breaks on every ribbon cable.  
- **Signal Tracing**: Labelled each connector — USB, MIDI, keyboard lines, pedals, speakers.

Every beep of the meter told a story. Nothing seemed out of place…until I unplugged the ribbon from the interface board to the sound board. Suddenly, the piano sprang to life—no audio, but the LEDs flickered, and the display lit up.

### A Fork in the Road  
I sourced an OEM replacement sound board — price tag: almost £400. But why replace one proprietary board with another when this project’s whole point is to rewrite the story? I decided to strip everything out, keep only the chassis, keyboard mechanics, pedals, and speakers, and build a new “brain” around a Raspberry Pi.

Disassembly complete, lab notes full of sketches and voltage readings — I’m ready to jump into the Raspberry Pi side of things.
```
