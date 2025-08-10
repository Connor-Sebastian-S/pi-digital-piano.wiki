*Where things get difficult*

A digital piano can be functional with just a sensor, a MIDI message, and a soundfont — but it rarely feels alive. Real pianos are physical beasts: wood, felt, and steel, all slightly imperfect, breathing with the room’s air and reacting to your touch. This project — powered by two ESP32 devices and the Python script `monitoringc.py` — is about chasing that realism. Not just 'does it make the right note?', but *how* it makes it: the subtle clicks, the shimmer of resonating strings, the way old hammers soften over years. You’ll see how raw key and pedal data travels from the ESP32s, through a complex modelling pipeline in Python, and finally out as MIDI commands to Fluidsynth or a custom-built audio engine. We’ll also unpack each model — what it simulates, and why it has been implemented.

---

## Quick visualisation — the data flow

Below is a high-level flow diagram showing how events move through the system.

```
[ESP32 sensors (keys + pedals)]
              │  serial (JSON/CSV per line)
              ▼
     Serial handling & device mapper
              │  KeyEvent / PedalEvent (timestamped)
              ▼
       RealisticProcessor (central coordinator)
              │
   ┌──────────┼──────────┬────────────┐
   │          │          │            │
   ▼          ▼          ▼            ▼
Realistic  Key Action  Hammer      Pedal System
Velocity   Engine      Model       (continuous)
Engine     (escapement) (voicing)
   │          │          │            │
   └──────────┼──────────┴────────────┘
              ▼
    String & resonance modeling (sympathetic, inharmonicity)
              ▼
       Soundboard & Case resonance models
              ▼
  Extended techniques / preparations / mechanical noises
              ▼
    Output mapping layer (per-note pitchbend, CC)
              │
   ┌──────────┴────────────┬───────────────────┐
   │                       │                   │
 MidiEngine (to Fluidsynth)│ InternalAudioEngine (additive/ granular voices)
                           │
                    Optional reverb / mix / file output
```

For readers who want an alternate view, the same flow as a list:

1. ESP32 → serial line (JSON/CSV)
2. Serial parsing → KeyEvent / PedalEvent (timestamped)
3. Velocity calculation, key action and hammer modelling run in parallel
4. Hammer → string excitation → resonance, coupling, soundboard
5. Pedal state modifies sustain/resonance
6. Preparations and mechanical noises are injected
7. Output layer maps model parameters to either MIDI (per-note channel pooling, pitchbend, CC) or to the internal synth voices

---

## Introduction — why we do all this

**Plain language:**
A single sample per key will always be limited. Real pianos are complicated physical instruments — hammers compress, felt wears, wood resonates, strings couple, and the room and humidity alter pitch and timbre. The goal here is to model *enough* of that physical behavior to make a digital piano feel alive and reactive to touch and environment, while remaining efficient enough to run live.

**Implementation focus:**
We treat the system as an **event-driven physical modelling front end** for synthesis. The ESP32s supply precise, per-key timing and pedal position; the Python side models physical cause-and-effect (hammer properties → string excitation → soundboard radiation) and exposes many human-readable knobs so you can shape the instrument from "pristine concert grand" to "worn upright" or "honky-tonk".

---

## 1) ESP32 & serial communication

### Plain language (Why this matters)

Think of the ESP32s as the job of "fingertips and foot feel". They report *what actually happened physically* (switch closures, pedal travel). If the data is noisy, badly timed, or ambiguous, all downstream realism is lost. Good sensor data is the foundation for believable piano behaviour.

### Deep technical breakdown

**Where in the code**

* Serial handling and device mapping are implemented in the script’s serial routines near the top-level I/O code (the script reads ports, maps `/dev/ttyACMx` to logical device names per `config.json`).

**What it produces**

* `KeyEvent` and `PedalEvent` objects (dataclass structures in the script). Each event contains:

  * `device_id` (which ESP32)
  * `key_number` / `pedal_number`
  * `contact` (make / break)
  * `action` (press / release)
  * `velocity` (raw or estimated)
  * `timestamp` (system time when the event was read)

**Input formats supported**

* JSON per line (preferred): allows flexible fields and robust parsing.
* CSV-like line (compact): useful for constrained firmware.

**Important behaviors implemented**

* **Port mapping**: `devices.manual_mapping` in `config.json` maps serial device paths to logical devices (MASTER\_BASS\_PEDALS, SLAVE\_TREBLE).
* **Debounce**: `performance.key_debounce_ms` and `performance.pedal_debounce_ms` prevent noisy sensors from producing duplicate events.
* **Reconnect logic**: serial reading loops implement retries and delays configured under `devices.serial.*`.

**Why implemented this way**

* Using structured events (time-stamped dataclasses) keeps all later models deterministic and traceable. With accurate timestamps we can compute exact times between "make" and "break", which gives realistic velocity and hammer motion information. Using both JSON and CSV parsing provides flexibility between expressive and low-latency firmware.

**How changing this layer affects sound**

* Increasing debounce times smooths spurious noises but increases input latency.
* Poor mapping or missing timestamps will produce wrong velocities and therefore flat, unexpressive dynamics.

---

## 2) Realistic Velocity Engine

### Plain language (Why this matters)

Real pianists control dynamics not just by "hard" vs "soft" but by how their fingers move and how the action responds per register. We compute a velocity (MIDI 0-127) from actual mechanical timing in a way that reflects human technique.

### Deep technical breakdown

**Class**: `RealisticVelocityEngine`
**Key methods**:

* `_build_key_weight_map()` — creates weight profile per key (basically different "feel" across the keyboard).
* `_build_velocity_curves()` — constructs timing→velocity transfer functions for bass/mid/treble.
* `calculate_realistic_velocity(key_id, contact, timestamp, midi_note, section, finger_hint)` — main public function: it reads the `make` and `break` timestamps, computes the ms time difference and maps that to a velocity.

**Inputs**:

* `key_id` and `contact` strings from the Serial layer
* Timestamps for make/break
* `midi_note` (the mapped canonical MIDI note number)
* Optional `finger_hint` (not required; may be used for humanisation)

**Outputs**:

* Velocity in 8-bit MIDI scale (8..127 by default), with lower bound filter `min_audible_velocity`.

**Config knobs used** (examples; full mapping at end):

* `midi.velocity.min`, `.max`, `.max_time_diff_ms` — bounds and timing sensitivity.
* Engine internals: `optimal_time_window`, `min_audible_velocity`, register-specific curve parameters.

**Why I implemented a custom velocity model**:

* Simple timers (like reading a single contact closure) are insufficient to capture the “feel” across registers and for different tempo/articulations. Real hammers and jack mechanism introduce non-linear mapping between travel time and hammer speed. A custom model gives us:

  * register-sensitive responses (bass generally slower travel but heavier momentum),
  * per-key weight compensation,
  * the ability to simulate finger fatigue or hand-position variance for realistic micro-variations.

**How tuning affects sound**:

* Shorter mapping time windows yield higher velocities for the same physical motion (brighter attacks).
* Increasing humanisation moves dynamics away from exact deterministic velocities toward a more musical, organic response.

---

## 3) Advanced Key Action (escapement, resistance & mechanical noise)

### Plain language (Why this matters)

Pressing a piano key isn’t linear. There’s resistance, a let-off (escapement) where the hammer is released, an aftertouch travel, and then a bottom-out. Those mechanical idiosyncrasies shape the attack and produce tiny audible clicks. Modeling them makes a keyboard feel mechanical, tactile, and real.

### Deep technical breakdown

**Class**: `AdvancedKeyActionEngine`
**Key methods**:

* `_build_escapement_map()` — per-note map of escapement points, let-off distances and resistance curve type.
* `_build_advanced_key_weights()` — per-note base weight, resistance profiles, spring constants.
* `_generate_action_noise()` — creates synthetic stochastic noise samples for escapement click, bottom thump, and release click.
* `process_key_motion(key_id, contact, timestamp, midi_note)` — main function: simulates travel over `dt` using resistance profiles, checks for escapement crossing, computes aftertouch depth and mechanical noise triggers.

**Inputs**:

* `key_id`, `contact` (make/break), `timestamp`, `midi_note`.

**Outputs** (returned dict):

* `position` (0.0..1.0 along travel), `velocity` (motion speed), `escapement_triggered` (bool), `aftertouch_depth`, `resistance_level`, `mechanical_noise` (list of noise events).

**Config knobs / model constants**:

* Per-key `escapement_point` (typical: 0.82–0.88) and `letoff_distance` (mm).
* `resistance_profile` arrays (6-step or so) — shape how resistance changes through travel.
* `friction_coefficient`, `spring_constant`, `regulation_variation` — fine regulation parameters.

**Why we implemented this model**:

* Escapement determines whether the hammer continues free of the key. If I didn’t model it, I'd lose:

  * the release timing behavior that gives “snappiness” vs “dull” attack,
  * audible clicks and thumps that provide context of a real action,
  * realistic aftertouch/extra travel possibilities (useful for extended techniques or mapping to expression controls).

**How tuning affects sound**:

* Moving escapement earlier (lower `escapement_point`) → hammer released sooner → potentially faster attack characteristics (a snappier sound).
* Increasing friction / spring → heavier feel, slower response.
* Raising mechanical noise gain increases audible click/thump events — great for authenticity, but can sound intrusive for studio recording.

---

## 4) Advanced Hammer Modelling (voicing, felt layers, wear)

### Plain language (Why this matters)

The felt on a hammer is the “voice” of a piano. How dense or compact it is, whether it has grooves worn by strings, and whether it compresses over years — these determine brightness, attack transience, and long-term evolution of tone. Modelling the hammer allows us to change the character of the instrument in musically meaningful ways.

### Deep technical breakdown

**Class**: `AdvancedHammerModelingEngine`
**Key data structures**:

* `HammerState` dataclass: `position`, `velocity`, `felt_density`, `wear_level`, `temperature`.
* `voicing_profiles` mapping: per note profile including `felt_density`, `strike_area`, `hardness_gradient`, `age_factor`, `groove_depth`, `asymmetry`.

**Key methods**:

* `_build_voicing_profiles()` — constructs per-note hammer profiles with region-aware defaults (bass/mid/treble).
* `calculate_hammer_strike(note, velocity, key_motion_data, timestamp)` — computes hammer velocity, applies escapement influence, and calls `_calculate_strike_physics()`.
* `_calculate_strike_physics(hammer, profile, velocity, key_motion)` — computes `impact_duration`, `effective_hardness`, `contact_area`, `strike_phases` for multiple felt layers, `inharmonicity_factor`, `felt_compression`, `asymmetry_factor`, `groove_effect`.
* `_update_hammer_wear(note, velocity, timestamp)` — tracks wear accumulation and modifies voicing profiles over time.

**Inputs**:

* Note number, derived velocity (from RealisticVelocityEngine), key motion/escapement flags, and timestamp.

**Outputs**:

* Strike data dict: `impact_duration`, `effective_hardness`, `contact_area`, `strike_phases`, `inharmonicity_factor`, `felt_compression`, `asymmetry_factor`, `groove_effect`.

**Config knobs**:

* `sound_model.hammer.felt_density` (min/max) — initial randomness per hammer.
* `sound_model.hammer.hardness_layers` — list of hardness values modelling layered contact.
* `sound_model.hammer.age_compression_rate` — determines how quickly the felt compresses/softens.
* `voicing_profile.soft_phase_duration_ms` and `hard_phase_duration_ms` — control microscopic attack shape.

**Why we implemented this model**:

* Real hammer–string contact is multi-phasic (soft compressive contact followed by harder contact), and this shapes the attack spectrum: first contact excites lower harmonics more softly, while later harder contact brings brighter partials. Modeling multi-phase contact allows the system to alter the attack transient in a physically plausible way when you change felt density or voicing.

**How tuning affects sound**:

* Lower felt density → longer impact durations, rounder attack, less high-end.
* Increasing groove depth or wear → subtle inharmonicity and spectral filtering (a “thuddy” quality).
* Asymmetry introduces tiny left/right or time-dependent differences which create a more organic, less synthetic sound.

---

## 5) Comprehensive String Resonance Engine (inharmonicity, coupling, sympathetic tones)

### Plain language (Why this matters)

After the hammer strikes, the strings do the singing. But strings don’t sing alone: they pull on each other, excite the soundboard, and produce harmonics that are slightly out of tune due to stiffness. These interactions are what give a piano its bloom and richness. Modeling these phenomena gives realistic sustain and overtones.

### Deep technical breakdown

**Class**: `ComprehensiveStringResonanceEngine`
**Key elements**:

* `string_states` — current per-note string condition (tension, temperature, age, coupling strength, last strike time, decay coefficient).
* `string_coupling_map` — a precomputed map of resonances for every fundamental to a set of coupled notes: harmonics, sub-harmonics, interval resonances, adjacent strings, and soundboard region coupling.
* `string_tensions` and `inharmonicity_coefficients` — physics-informed base values calculated for each note.

**Key methods**:

* `_build_advanced_coupling_map()` — builds harmonics and coupling relationships across the keyboard.
* `_calculate_string_tensions()` — computes expected tension per note based on an assumed string length and linear density model.
* `_calculate_inharmonicity()` — computes inharmonicity coefficient per note (higher for bass, lower for treble).
* `trigger_advanced_resonance(note, velocity, hammer_data, timestamp, pedal_states)` — the main method used at note on to compute and schedule sympathetic resonances. Returns a list of resonant responses (note, velocity, delay, resonance\_data).
* `_calculate_advanced_coupling_strength()` — determines actual coupling strength for each pair by considering velocity, hammer hardness, pedal state, age effects, humidity, and soundboard coupling.
* `_calculate_propagation_delay()` — models how fast resonant waves propagate through the structure (soundboard transmission vs string adjacency).
* `_calculate_resonant_decay()` — returns decay rates depending on note region and coupling type.

**Inputs**:

* Note that was struck, strike velocity, hammer strike data (effective hardness, contact area, etc.), current pedal states, timestamp.

**Outputs**:

* Scheduled resonance events (which may generate additional note-on messages or internal synth excitations, each possibly delayed and with their own decay and inharmonicity data).

**Config knobs**:

* `sound_model.string.base_tension`, `temperature_pitch_drift_cents_per_deg`
* `sound_model.string.inharmonicity_coefs` (bass/mid/treble)
* `sound_model.coupling.adjacent_strength`, `harmonic_strength`, `velocity_dependence`, `pedal_factor`
* `sound_model.polyphony.resonance_capture` (whether sustain captures active resonances)

**Why I implemented this model**:

* Sympathetic resonance and inharmonic partials are the primary reasons sustained chords enrich over time and why a piano "breathes." A sampled instrument without these dynamics will sound flat when you sustain chords or press the sustain pedal. By modeling coupling explicitly, we get:

  * natural growth of overtones when a chord is held,
  * delayed sympathetic responses in other registers,
  * pitch/proportion shifts from inharmonicity to produce authentic timbre for real strings.

**How tuning affects sound**:

* Increase `harmonic_strength` → stronger harmonics and choral bloom.
* Increase `adjacent_strength` → neighboring strings ring more noticeably (useful for old, poorly damped instruments).
* Increase `inharmonicity_coefs` → partials deviate more from integer multiples (gives metallic or "short-stringed" character).

---

## 6) Soundboard Resonance Model (modes, environmental drift, timbre shaping)

### Plain language (Why this matters)

Strings put energy into wood — the soundboard shapes how that energy radiates into the room. The wood's modes, and even tiny changes in humidity, make a huge difference in tone and pitch stability. Modeling the soundboard gives each note a realistic woody body that changes over time.

### Deep technical breakdown

**Class**: `SoundboardResonanceModel`
**Core concepts**:

* `resonance_modes`: an array of modes (each mode has `frequency`, `damping`, `amplitude`, `phase`, `q_factor`).
* `current_excitations`: bookkeeping of what frequencies are currently exciting the board.
* `mode_coupling`: which notes couple strongly to which modes (computed by frequency proximity).

**Key methods**:

* `_calculate_soundboard_modes()` — creates a default set of bending modes for the soundboard (primary bending modes etc.).
* `_build_mode_coupling()` — determines which notes couple to which board modes.
* `add_excitation(note, velocity, timestamp)` — called when a note is struck; adds energy to the board.
* `_update_pitch_drift(dt)` — applies slow pitch drift to per-note pitch offsets based on simulated temperature & humidity drift.
* `get_pitch_deviation(note)` — returns current pitch deviation (cents) for a given note.
* `get_timbre_modification(note)` — returns brightness/sustain modifiers driven by current environment variables.

**Inputs**:

* Note excitations (note, velocity), environment variables (temperature, humidity, optionally pressure).

**Outputs**:

* Pitch deviation (cents), timbre modification object, and changes in coupling factors used by the string engine.

**Config knobs**:

* `sound_model.soundboard.modes` — list of `{freq_hz, q, amp}` objects.
* `sound_model.soundboard.env_drift.humidity_coeff`, `pressure_coeff`
* `sound_model.soundboard.board_warp_factor`, `dust_accumulation` (aging attributes).

**Why we implemented this model**:

* The soundboard is why pianos resonate and sustain differently across registers and over time. Modeling it provides:

  * note-specific pitch drift (real pianos go sharp/flat over thermal/humidity changes),
  * timbre shifts (higher humidity often yields darker tone), and
  * mode-based amplification of certain frequency regions.

**How tuning affects sound**:

* Raising `humidity` (in config) typically reduces sustain and brightens/dulls the tone depending on model sign.
* Changing `modes` (freqs and Q) can simulate a small upright board vs a large grand.

---

## 7) Case / Rim Resonance

### Plain language (Why this matters)

The physical case (rim, lid, plate) is a subtle but important contributor to the piano's sound — especially in the cavity and the lower spectrum. Modeling it adds weight and body to low notes.

### Deep technical breakdown

**Class**: `CaseResonanceModel`
**Key features**:

* `case_modes` list of simple modal resonances (freqs like 85, 120, 180, etc.).
* `rim_coupling` mapping for bass notes where case resonance is strongest.

**Key methods**:

* `_calculate_case_modes()` — initializes typical rim/case resonance frequencies & damping.
* `add_excitation(note, velocity, timestamp)` — register low notes produce extra energy in `rim_coupling`.

**Why implemented**:

* Adds low-frequency coloration. For a realistic grand vs upright distinction, case/resonance is an easy knob to tweak.

**Tuning effects**:

* Strengthening case modes → fatter bass; reducing them makes the instrument leaner.

---

## 8) UltraAdvancedPedalSystem (sustain, sostenuto, una corda)

### Plain language (Why this matters)

Pedals are expressive tools. Sustain lifts dampers so everything resonates; sostenuto selectively sustains; una corda shifts hammers for a darker timbre. Modeling pedal physics (not just boolean on/off) enables half-pedaling and realistic gradual sustain and tonal shifts.

### Deep technical breakdown

**Class**: `UltraAdvancedPedalSystem`
**Key capabilities**:

* Tracks continuous pedal positions and velocities (not just pressed/unpressed).
* Uses spring/damper models with friction to compute pedal movement and engagement.
* `damper_lift_curve` per note — some dampers lift earlier/later than others, enabling partial sustain behavior.
* `sostenuto_captured_dampers` set — when sostenuto is engaged it records current held notes to sustain only those.

**Key methods**:

* `_build_engagement_curves()` — returns engagement functions for sustain, sostenuto, and soft pedals.
* `_build_damper_lift_curve()` — builds lift thresholds across the keyboard.
* `_calculate_pedal_physics(pedal_name, action, timestamp)` — physics update step using spring + friction.
* `_handle_sustain_advanced`, `_handle_sostenuto_advanced`, `_handle_una_corda_advanced` — produce per-note effects and CC outputs.

**Outputs**:

* Per-note `damper_state` (lifted/lift\_amount), global CC outputs for pedal positions (`64` for sustain etc.), and mechanical noise events.

**Config knobs**:

* `piano.pedals.sustain_cc`, `sostenuto_cc`, `soft_cc` mapping to MIDI CCs.
* `pedal_springs`, `friction_coefficients`, `catch_positions` (internal defaults), and `damper_lift_curve` details in `sound_model` or pedal config sections.

**Why implemented**:

* Half-pedaling and variable damper lift are expressive techniques vital to realistic playing. Without continuous pedal modeling, sustain feels binary and unnatural. Also, physical pedal movement produces audible noises (felt brush, creaks), which add realism.

**How tuning affects sound**:

* Tighter spring constants = snappier pedal return and less half-pedal range.
* Increasing damper lift thresholds in treble creates a sustain bias towards the bass (useful for dramatic bloom effects).

---

## 9) ExtendedTechniquesEngine — prepared piano, harmonics, and "silent press" detection

### Plain language (Why this matters)

Preparations (paper, bolts, coins) and extended techniques (silent key presses to excite harmonics) are artistic choices. Providing mechanisms to apply those changes makes the system flexible for modern composition and experimentation.

### Deep technical breakdown

**Class**: `ExtendedTechniquesEngine`
**Key capabilities**:

* `prepared_notes` map: note → preparation type + parameters.
* `harmonic_nodes` per string (node positions for harmonics) for silent key harmonic excitation.
* `detect_silent_key_press()` — if a key is pressed slowly (no hammer strike) we mark it for harmonic excitation if a compatible active note exists.
* `calculate_preparation_effect(note, velocity, hammer_data)` — returns timbre and pitch modifications for prepared notes (mutes, bolts, paper, coins).
* `generate_prepared_sound_events()` — synthesise or schedule additional events for metallic buzz, rattles, etc.

**Inputs/Outputs**:

* Takes `note`, `velocity`, `hammer_data` and returns:

  * `velocity_modification`, `pitch_modification` (cents), `timbre_changes`, `additional_sounds` (events you can route to internal synth or MIDI).

**Config knobs**:

* `sound_model.extended.preparation_effects` — multipliers per preparation type (e.g., `"mute": 0.8`, `"bolt": 1.2`).

**Why implemented**:

* Prepared piano effects (and natural harmonic excitation) are used widely in contemporary repertoire. The engine gives you programmatic control over these techniques without physically modifying the instrument.

**How tuning affects sound**:

* Adding a bolt raises inharmonic content and may produce buzzing; paper introduces rattling & high-frequency filtering; coins add metallic ringing with slightly detuned pitch.

---

## 10) Mechanical noises — escapement clicks, bottom thumps, pedal creaks

### Plain language (Why this matters)

Those little extraneous sounds — the click when the hammer lets off, the thud when a key hits the bottom, the creak of a pedal — are not mistakes; they are cues that the instrument exists. In close recordings or intimate playing they matter a lot.

### Deep technical breakdown

**Implementation**:

* Mechanical noises are produced in two ways:

  1. **Synthetic noise waveforms** generated on the Python side (Gaussian noise enveloped and filtered). Implemented in `_generate_action_noise()` and `_generate_pedal_noise()` of AdvancedKeyActionEngine and UltraAdvancedPedalSystem.
  2. **Mapped to MIDI percussion** via `mechanical_noises.map` in `config.json`: small note ons on a percussion channel so a sampled SF2 can render escapement clicks etc.

**Config knobs**:

* `mechanical_noises.enable` — global on/off
* `mechanical_noises.map` — noise type → percussion note, velocity scaling, MIDI channel
* `mechanical_noises.global_gain` — mix level for mechanical noises
* `sound_model.transient.escapement_click_gain` — per-event gain

**Why implemented**:

* In a live performance or a close mic recording, mechanical noises contribute to intimacy and realism. They also provide percussive cues that help listeners interpret articulation.

**How tuning affects sound**:

* Increase `global_gain` for an “authentic” but noisy sound — useful for old uprights. Reduce for studio clarity.

---

## 11) Output mapping — MidiEngine & InternalAudioEngine

### Plain language (Why this matters)

All model outputs — pitch shifts, brightness, extra partials — need to be expressed to a sound generator. We support two parallel approaches:

* **Fluidsynth** (SF2 sample playback) with per-note pitchbend and CC control, and
* **An internal audio engine** that can synthesize partials/inharmonicity directly when samples can’t be manipulated enough.

### Deep technical breakdown

**MidiEngine (class)**

* Purpose: produce per-note MIDI with independent pitchwheel and CC control.
* Problem solved: pitchwheel and many CCs are per-MIDI-channel. To apply *per-note* pitchbend we allocate a channel per active note (channel pool).
* Key functions:

  * `allocate_channel_for_note(note)` — grabs a free channel or reuses one if exhausted.
  * `send_pitch_bend(channel, cents)` — maps cents to pitchwheel value using `midi.pitch_bend_range_semitones`.
  * `send_note_on(note, velocity, pitch_bend_cents=0.0, brightness_cc=None)` — sets pitchbend + CCs then note\_on.
  * `send_note_off(note)` — note\_off + release channel mapping.

**InternalAudioEngine (class)**

* Purpose: synthesise per-note voices with explicit control of partials and inharmonicity (e.g., `GranularPianoVoice`) when sample playback cannot capture the desired effect.
* Key features:

  * voice management (start/stop), streaming output via `sounddevice` callback, mixing voices, and applying simple ADSR/grain envelopes and partial scheduling.
  * Fine control of `inharmonicity_coef`, `unison_detune_cents`, partials count, and grain size.

**Why both approaches**

* SF2/Fluidsynth gives high fidelity recorded piano timbre, but is limited in the per-note manipulations it can react to. The MidiEngine lets us push per-note pitchbend and CCs to reshape samples in real time. The internal synth fills in when we need to generate inharmonic partials, granular textures, or metal buzzes that aren’t available in the sample set.

**How tuning affects sound**

* `midi.pitch_bend_range_semitones` larger range → ability to express wider cents range in pitchwheel (but may expose artifacts in single-sample banks).
* Increasing internal synth `partials` or `unison` → thicker, chorus-like textures but higher CPU.

---

## Final section: Why we implemented each model — an explicit rationale

Below I've summarise the core reasons for each major model (the “design rationale”) and the real-world piano phenomena they are aimed to capture:

* **Serial/ESP32 input** — physical timing fidelity: hammer contact, key travel, and pedal travel are the raw data that let us compute velocity, escapement, and continuous pedal effects.
* **RealisticVelocityEngine** — register-sensitive human dynamics: we want the same physical travel to map differently in bass vs treble and to allow sensitive musical control.
* **AdvancedKeyActionEngine** — tactile action behaviour & mechanical noises: modelling resistance, let-off, and bottoming gives the instrument a believable mechanical identity.
* **AdvancedHammerModelingEngine** — multi-phase hammer contact and wear: the hammer’s felt composition is central to tone colour; modelling layers and wear gives an instrument evolution axis.
* **ComprehensiveStringResonanceEngine** — inharmonicity & sympathetic resonance: the complex inter-string coupling creates bloom and complexity; we simulate it in a controlled way.
* **SoundboardResonanceModel** — radiation, mode coloration, environmental drift: the board is the acoustic body; its modes and environmental sensitivity shape tone and pitch.
* **CaseResonanceModel** — low-end body coloration: small but useful for grand vs upright distinctions.
* **UltraAdvancedPedalSystem** — half-pedal and una corda: pedals are expressive and do more than toggling sustain.
* **ExtendedTechniquesEngine** — prepared piano and harmonics for creative extension beyond standard piano sound.
* **Mechanical noise injection** — adds intimacy and a sense of tangible mechanics in recorded/close contexts.
* **MidiEngine & InternalAudioEngine** — two complementary rendering modalities: best-in-class sample playback (Fluidsynth) + a programmable internal synth to fill gaps and add bespoke behaviours.

---

## Config reference (grouped by subsystem)

> This is a compact, practical reference I can use while editing `config.json`. For each key I list purpose and suggested ranges.

### top-level: MIDI & audio

* `midi.virtual_port_name` — name of the created virtual MIDI port. (string)
* `midi.max_midi_channels` — how many channels MidiEngine may pool for per-note allocation. (int) — *range*: 16..256 (higher reduces channel reuse artifacts).
* `midi.pitch_bend_range_semitones` — RPN pitch range set per channel. (float) — *suggested*: 2–4 semitones for sample banks.
* `audio.use_internal_synth` — boolean to enable internal synthesis.
* `audio.fluidsynth.enabled` — whether the script will expect Fluidsynth to play SF2.
* `audio.fluidsynth.soundfont_path` — path to SF2 file (string).
* `audio.sample_rate`, `audio.buffer_size`, `audio.gain` — standard audio parameters.

### Serial/device I/O

* `devices.auto_detect` — whether to auto-detect serial ports. (bool)
* `devices.manual_mapping` — map `"/dev/ttyACM0"` → logical device name. (dict)
* `devices.serial.baudrate` — e.g., 115200 (int).
* `performance.key_debounce_ms` — debounce threshold for key events (int ms).
* `performance.pedal_debounce_ms` — debounce threshold for pedal sensors (int ms).
* `performance.config_watch_poll_s` — how often to watch the `config.json` for live changes.

### Sound model — hammer

* `sound_model.hammer.felt_density` — `{min, max}` float 0.05–1.0: lower = softer/dulled.
* `sound_model.hammer.hardness_layers` — list `[soft, mid, hard]` (0..1).
* `sound_model.hammer.age_compression_rate` — float; higher = felt compresses quicker with use.
* `sound_model.hammer.asymmetry_factor` — small float 0.0–0.2 to vary left/right attack.
* `sound_model.hammer.voicing_profile.soft_phase_duration_ms` — milliseconds for soft initial contact.
* `sound_model.hammer.groove_depth_factor` — 0..1, stronger -> more "thud".

### Sound model — string

* `sound_model.string.base_tension` — base tension used in internal tension model.
* `sound_model.string.temperature_pitch_drift_cents_per_deg` — cents/°C (0.05–0.2).
* `sound_model.string.inharmonicity_coefs` — object `{"bass":0.0005,"mid":0.0003,"treble":0.00012}` typical.
* `sound_model.string.unison_detune_cents` — float e.g., 1.0 (tight) → 8.0 (aged/chorus).
* `sound_model.string.unison_variation_cents` — randomness per unison string.

### Sound model — coupling & resonance

* `sound_model.coupling.adjacent_strength` — 0..1 (adjacent string cross coupling).
* `sound_model.coupling.harmonic_strength` — 0..1 (strength of harmonic resonances).
* `sound_model.coupling.velocity_dependence` — increases coupling at stronger strikes.
* `sound_model.polyphony.max_active_notes` — e.g., 32–128.
* `sound_model.polyphony.resonance_capture` — boolean.

### Soundboard & case

* `sound_model.soundboard.modes` — list of `{freq_hz, q, amp}`. Typical mode freq e.g., 200, 450, ...
* `sound_model.soundboard.env_drift.humidity_coeff` — e.g., 0.01–0.03.
* `sound_model.soundboard.board_warp_factor` — 0..1, adds unevenness/aging.
* `sound_model.case.modes` — `[{"freq_hz":50,"q":8,"amp":0.3}, ...]`.
* `sound_model.case.creak_probability` — 0..1.

### Transient & mechanical noises

* `sound_model.transient.attack_phases` — e.g., `["hammer","string","soundboard"]`.
* `sound_model.transient.harmonic_decay_rates` — list of floats controlling relative sustain times.
* `sound_model.transient.mechanical_noise_mix` — 0..1 mix of the mechanical noises into final output.
* `mechanical_noises.enable` — bool.
* `mechanical_noises.map` — mapping of noise types to percussion note numbers and channels.
* `mechanical_noises.global_gain` — overall gain for noise events.

### Pedals

* `piano.pedals.sustain_cc` — CC number used to broadcast sustain pedal continuous value. (default 64)
* `piano.pedals.sostenuto_cc` — CC number for sostenuto (default 66).
* `piano.pedals.soft_cc` — CC number for una corda (default 67).
* `piano.pedals.partial_sustain_threshold` — normalized position threshold for damper lift per note.

### Internal synth (if enabled)

* `internal_synth.partials` — number of partials to synthesize per voice (8–20 typical).
* `internal_synth.unison` — number of unison detuned copies (1–4).
* `internal_synth.unison_spread_cents` — total cents spread for unison detune (0–20).
* `internal_synth.grain_size_ms` — grain size for granular voices (5–20ms).
* `internal_synth.master_gain` — 0..1.

---

## Closing notes

* This system trades absolute physical fidelity (a finite element model or full time-domain string solver would be required for that) for a *controllable* set of musically meaningful parameters that produce convincing and flexible piano behaviour in real time.