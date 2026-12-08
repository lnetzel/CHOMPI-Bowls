# CHOMPI-BOWLS Video Tutorial Outline

For a first-time user, introduce one control at a time and let each sound example ring before adding another layer. Save MIDI and computer-connected workflows for an optional final chapter.

## 1. Meet the instrument and make a first sound

- Show the 25-key layout, four sound encoders, transport wheel, volume encoder, SHIFT, PLAY, and LOOP.
- Play a few keys with the default factory preset; explain that black keys work too.
- Point out the LEDs: held keys and ringing bowls show play state, while encoder bars briefly show edited values.
- Set a comfortable master volume with the volume encoder.

## 2. Learn the three play modes

- Select modes with SHIFT plus the lower F#, G#, and A# keys: Split, Strikes, and Rimming, respectively.
- **Strikes:** play keys to hear separate bowl strikes; explain that releasing a key does not cut off its ringing tail.
  - Tap PLAY to latch notes, then use SHIFT+PLAY to cycle through Duration Loop, Bottom Pair, Top Pair, Middle Pair, Up, Down, Up & Down, and Random patterns.
- **Rimming:** press keys for sustained pads; turn the wheel clockwise for friction texture and counter-clockwise for a clean sustained tone.
  - Tap LOOP to latch the rimming notes.
- **Split:** demonstrate the lower C3–B3 keys selecting bowls for wheel rimming, the C4–B4 keys striking those bowls, and C5 striking the added top bowl.
- Switch modes while a note rings to show that mode changes do not cut off ringing voices; explain that the six voices are shared.

## 3. Shape a bowl and hear the changes

- Select a key with Encoder 1, then demonstrate that each key has its own sound settings in each mode.
- Turn each encoder through its pages:
  - Encoder 1: bowl volume, pan, coarse fundamental tuning, and 1 Hz fine tuning.
  - Encoder 2: brightness and added rhythmic beating.
  - Encoder 3: decay and resonance profile (Temple, Deep, Bright, Wide, or Thin).
  - Encoder 4: strike hardness and paired-mode shimmer.
- Compare settings by replaying the same key before and after each change.
- Show SHIFT+turn bulk editing for bowl volume, brightness/beating, decay, or profile across all 25 keys in the active mode.
- Point out that these bulk edits do not change pan or tuning.
- Tune a key, including the 0 Hz mute setting; note that a changed pitch takes effect the next time that bowl is struck or started for rimming.
- Click the volume encoder to cycle between master volume, reverb mix, and reverb decay; use SHIFT+turn on the reverb page to set decay.

## 4. Save and manage presets

- Explain that the embedded factory preset loads at startup; saved SD-card slots do not load automatically.
- Load one of the 15 SD-card slots with its white key and explain that unsaved edits remain in memory.
- Demonstrate saving to a slot, copying a slot, and erasing a slot with SHIFT plus A#4, G#4, and F#4, respectively; show the release-and-press SHIFT confirmation.
- If a latch is active while loading a preset, show that its mode and latch state are retained.
- Optional: show that presets can be edited as JSON on the SD card, then safely eject the card and reboot.

## 5. Record and play back a performance

- Hold PLAY+LOOP for 2 seconds to arm recording; hold both for 1 second to stop. Point out the stereo WAV files saved under `BOWLS/RECORDINGS/`.
- Hold PLAY for 2 seconds to enter playback, select a take with a white key, and demonstrate tap PLAY to pause/resume and LOOP to repeat.
- Hold PLAY for 2 seconds again to exit playback and return to live playing.

## 6. Explore reverb and external effects

- Adjust reverb mix and decay, then compare a dry/low-mix sound with a wetter, longer tail.
- Describe the room-reverb character: short pre-delay, low/high-frequency shaping, and subtle stereo modulation; the strike send is softened while the dry attack stays unchanged.
- Explain the routing choices:
  - **Normal:** bowl audio goes to headphones and line out.
  - **Send FX:** dry bowls go to line out, while AUX IN is monitored through the headphones.
- Show SHIFT+Black 6/Black 7 as the Normal/Send FX selectors.
- Show the external-effects connection: line out to the effect, then the effect output to AUX IN.

## 7. Optional: connect a computer or MIDI controller

- Show MIDI over USB or 5-pin DIN on channel 1; incoming notes follow the selected play mode, and MIDI clock can sync the Strikes arpeggio.
- Demonstrate that MIDI notes cover the 25-key range and follow the active mode; supported CCs control sound parameters, mode, rimming level/texture, and sustain. Mention MIDI clock sync for Strikes and that direct-Hz tuning/reverb decay have no MIDI CC controls.
- Show that local key presses send notes out, but incoming MIDI is not echoed; the physical keybed sends fixed-velocity notes.
- Connect the USB MIDI port to a computer and open the web preset editor in a Web MIDI-capable browser; grant the requested MIDI/SysEx permission.
- In the editor, show saved/empty slots, load a saved slot or import a JSON preset, edit individual or global bowl settings, apply a tuning, randomize bowl values, export a JSON backup, and save to an SD-card slot.
- Clarify that the editor changes saved SD-card slots, not the embedded factory preset, and requires compatible firmware and an SD card.

## 8. Close with a short musical example

- Combine a few tuned bowls, a mode change, one latch/arpeggio pattern, and a modest reverb setting.
- Finish with a quick recap: modes change how the keys behave; per-key sound edits shape each bowl; presets preserve setups; recording and MIDI add performance and studio workflows.
