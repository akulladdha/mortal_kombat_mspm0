# Mortal Kombat — TI MSPM0G3507

A two-player fighting game built from scratch on a TI MSPM0G3507 microcontroller for ECE319H (Lab 9H). Inspired by Mortal Kombat, the game features character selection, health bars, round-based combat, animated sprites, background music, and sound effects — all running on bare-metal embedded C++. Prioritized organized breadboard development for LCD visibility and gameplay ease.

---

## Demo Video

>
<video src="ECE319K_Lab9H/docs/IMG_7729.mov" width="100%" height="100%" controls></video>
---

## Project Photos

| Hardware Setup | Character Select Screen | In-Game |
|---|---|---|
|![Hardware Setup](ECE319K_Lab9H/docs/IMG_7721.jpeg)| ![Character Select](ECE319K_Lab9H/docs/IMG_7722.jpeg)| ![In Game](ECE319K_Lab9H/docs/IMG_7724.jpeg) |

| Round Screen | Victory Screen |
|---|---|
|![Round Screen](ECE319K_Lab9H/docs/IMG_7723.jpeg)|![Victory Screen](ECE319K_Lab9H/docs/IMG_7725.jpeg)|

---

## Hardware

| Component | Part / Pin |
|---|---|
| MCU | TI MSPM0G3507 (80 MHz) |
| Display | 128×160 ST7735 LCD via SPI |
| Audio | Internal 12-bit DAC on PA15, SysTick ISR at 11 kHz |
| P1 Slide Pot | PB17 |
| P1 Punch | PA8 |
| P1 Kick | PA24 |
| P1 Block | PA18 |
| P2 Slide Pot | PB18 |
| P2 Punch | PA27 |
| P2 Kick | PA17 |
| P2 Block | PA28 |

---

## Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| Move | Slide pot (PB17) | Slide pot (PB18) |
| Punch | PA8 | PA27 |
| Kick | PA24 | PA17 |
| Block | PA18 | PA28 |
| **Character select** | Kick = select, Block = cycle | same |

---

## Game Flow

1. **Character Select** — Each player cycles through 3 characters and confirms. Sprites display horizontally using the ST7735 portrait-mode coordinate space (rotation 0).
2. **Round Screen** — "ROUND X — FIGHT!" text + audio effect plays before each round.
3. **Combat** — 30 Hz game loop driven by `TIMG12_IRQHandler`. Players move, attack, and block. Hit detection reduces health; blocking reduces damage taken.
4. **Round End** — First player to deplete the opponent's HP wins the round.
5. **Match End** — Best of 3. Winner is declared after 2 round wins.

---

## Build & Flash

Open the project in **Code Composer Studio**, import `ECE319K_Lab9H/`, and flash to the LaunchPad.

To convert a WAV file to a C array for use as a sound effect:
```bash
python3 convert_wav.py <file.wav> <varname> >> ECE319K_Lab9H/sounds/sounds.h
```
The script searches for the `data` chunk to skip any non-standard header bytes, outputs raw 8-bit PCM, and defines `<VARNAME>_LEN`.

---

## Architecture

```
Lab9HMain.cpp       — game loop, screen state machine, input handling
Character.cpp/.h    — Character struct, hit detection, health, rendering
Sound.cpp           — SysTick ISR at 11 kHz, Note sequencer, DAC output
sounds/sounds.h     — PCM waveform arrays + Note sequences (bgMusic, sound effects)
sprite_data.cpp/.h  — 16-bit 565 sprite pixel arrays
images/images.h     — background and UI image data
inc/DAC.h/.cpp      — 12-bit DAC driver (PA15)
inc/ST7735.*        — SPI LCD driver
```

**Display coordinate quirk:** `ST7735_DrawBitmap` always uses portrait (128×160) coordinates and ignores `SetRotation`. Sprites are drawn in rotation 0; text overlays that must appear horizontal call `ST7735_SetRotation(1)` and map coordinates as `r1x = r0y, r1y = r0x`.

**Audio:** 8-bit PCM samples are left-shifted by 4 (`<< 4`) to fill the 12-bit DAC range. Music is a `Note[]` sequence; each note specifies a waveform, pitch (SysTick reload period), and duration (`repeats = sampleRate / waveLen / 2` ≈ 500 ms). Sound effects preempt music via the `PlayingEffect` flag and music resumes automatically when the effect finishes.

---

## Errors Debugged

### Music sounded like a single continuous buzz
Each `Note` had `len=64` (one 4.5 ms waveform cycle). With no repeat mechanism, the 8-note sequence looped at ~28 Hz — perceptually a single pitch. Fixed by adding a `repeats` field to `Note` and adding waveform-loop logic in `SysTick_Handler`: when `SoundCount` hits 0 and `NoteRepeatsLeft > 1`, decrement the counter and reload the waveform pointer without advancing the note index. `repeats = Hz/2` gives exactly 500 ms per note regardless of pitch.

### WAV converter outputting garbage bytes
The original script read from byte 0, which is the RIFF header (`82 73 70 70` = "RIFF"). Fixed `convert_wav.py` to walk WAV chunks starting at offset 12, locate the `data` chunk, and output only its payload.

---

## Debugging Methods

- **Logic analyzer / oscilloscope on PA15** — confirmed DAC output was toggling and waveform shape was correct before suspecting software.
- **`ST7735_DrawChar` test strings** — placed temporary on-screen labels at known coordinates to verify rotation/coordinate mapping before drawing sprites.
- **Minimized ISR side effects** — when audio was broken, stripped `SysTick_Handler` down to just `DAC_Out(2048)` (silence) and added behavior back one piece at a time.
- **`convert_wav.py` hex dump** — printed the first 16 output values and cross-checked against a hex editor to confirm the script was hitting the PCM region, not the header.
- **`PlayingEffect` trace** — added a temporary LED toggle on `PlayingEffect` transitions to verify sound effect preemption and release of music were happening at the right times.
- **Hardcoded `repeats` sweep** — tried `repeats = 1, 10, 50, 110` to find the value that produced an audible note duration before deriving the `Hz/2` formula.

---

## Known Gaps / Future Work

- Third character sprite is a placeholder (reuses character 1 data).
- No combo system or special moves.
- Building a housing and a transferring wiring to a PCB for a more polished finish
