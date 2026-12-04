# Driftwire Air Synth

Driftwire is a one-voice synth you play by sliding a finger or a mouse across the panel. It has a touch field for theremin-style swoops, a two-octave note ribbon for tunes, a little oscilloscope, and three banks of controls: Voice, Wobble and Echo. The whole thing is one `index.html` file and runs in the browser.

**[Play Driftwire](https://martinsolent.github.io/driftwire_air_synth/index.html)** · **[About page and video walkthrough](https://martinsolent.github.io/driftwire_air_synth/about.html)**

[![Still from the Driftwire video walkthrough](assets/driftwire-poster.jpg)](https://martinsolent.github.io/driftwire_air_synth/about.html)

## Getting started

1. Open [the live version](https://martinsolent.github.io/driftwire_air_synth/index.html), or download this repo and open `index.html` in Chrome, Edge, Firefox or Safari.
2. Press **Power**. The lamp lights up and the scope comes on. Browsers won't play sound until you've clicked something, which is why the power switch is there.
3. Drag across the cream touch field to play.

Works with a mouse, a trackpad or a touchscreen. Check your volume first, because the square and saw waves are quite loud.

## Playing it

**Touch field.** Left to right is pitch, across three octaves. Up is louder and down is quieter, so you can fade a note in and out by moving your finger vertically. The amber dot shows where you are.

**Note ribbon.** The strip below the field covers two octaves, starting on C. Tap or slide along it to play tunes. The current note and its frequency appear above the ribbon on the right, for example `G4 · 392 Hz`.

## Controls

### Voice

| Control | What it does |
|---|---|
| Wave | Sine is soft and round. Tri (triangle) is a bit brighter. Sqr (square) is hollow and buzzy, and Saw (sawtooth) is the brightest. |
| Range | Lo, Mid or Hi moves both the field and the ribbon down or up an octave. |
| Glide | How long the pitch takes to slide from one note to the next (0 to 600 ms). |
| Fade | How long a note takes to die away after you let go (0.03 to 3 seconds). |
| Hold | Keeps the note sounding after you lift your finger. Turn it off to stop the note. |
| Snap to notes | On: the pitch locks to proper notes. Off: it slides smoothly between them, like a theremin. |

### Wobble

Wobble is vibrato. **Speed** sets how fast the pitch wavers (0.5 to 12 Hz) and **Depth** sets how far it moves (0 to 120 cents, where 100 cents is one semitone). Turn Depth right down if you want a steady tone.

### Echo

**Time** is the gap between repeats (50 ms to 1 second). **Repeats** is the feedback amount, so higher values give more echoes that take longer to die away. **Mix** sets how loud the echo is against the dry sound. Set Mix to zero to switch the echo off.

### Turning knobs

Drag a knob up to turn it up and down to turn it down. You can also press Tab to move between knobs and use the arrow keys. Each knob shows its current value underneath.

## Things to try

- Turn Snap off, set Glide to about 200 ms and drag slowly across the field for a classic sci-fi theremin sound.
- Pick Saw, turn on Hold and sweep Depth and Speed in the Wobble section.
- Set Echo Time to around 350 ms with Repeats at 50%, then tap short notes on the ribbon.
- Use Lo range with the square wave for a bass line.

## How it works

Driftwire uses the Web Audio API. One oscillator goes through a volume control and then a feedback delay for the echo. A second, slow oscillator bends the main oscillator's pitch to make the wobble. The scope reads the output with an analyser node and draws it on a canvas. There are no libraries and no build step. All the HTML, CSS and JavaScript are in `index.html`, apart from two Google Fonts (Bricolage Grotesque and Sometype Mono).

## Files

| File | Purpose |
|---|---|
| `index.html` | The synth |
| `about.html` | About page with the narrated video walkthrough |
| `assets/driftwire-overview.mp4` | The walkthrough video |
| `assets/driftwire-overview.vtt` | Captions for the video |
| `assets/driftwire-poster.jpg` | Video poster image |
