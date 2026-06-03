# 🎹 RESONANCE — Grand Piano

> A stunning, physics-based 88-key piano synthesizer built entirely in the browser.  
> **No dependencies. No frameworks. Just HTML, CSS & the Web Audio API.**

https://tanish-sareen.github.io/resonance-piano/ open here 

---

## ✨ Features

| Feature | Details |
|---|---|
| 🎹 **Full 88-Key Keyboard** | All notes A0 → C8, scrollable |
| 🎵 **Physics-Based Synthesis** | Inharmonic partials using real string stiffness formula |
| 🔨 **Hammer Strike Simulation** | Bandpass-filtered noise burst on every key press |
| 🌊 **Brightness Filter Envelope** | Note starts bright, darkens as it decays — like a real string |
| 📉 **Dual-Stage Decay** | Fast initial drop + long sustain tail |
| 🎛️ **6 Instrument Tones** | Grand Piano, Electric Piano (FM), Honky Tonk, Pipe Organ, Crystal, Synth Lead |
| 🔊 **Convolution Reverb** | Impulse-response hall reverb with adjustable wet/dry mix |
| 🎚️ **Volume / Reverb / Bass** | Real-time audio controls |
| 🦶 **Sustain Pedal** | `Space` key or on-screen toggle |
| 🎙️ **Record & Playback** | Record your performance and replay it |
| 💾 **MIDI Export** | Download your recording as a real `.mid` file |
| 🎯 **Stereo Panning** | Bass notes pan left, treble right — just like a real grand |
| ⌨️ **Keyboard Mapping** | Play with your computer keyboard |
| 📊 **Live Spectrum Visualizer** | Real-time frequency bars + waveform overlay |
| ✨ **Particle Background** | Animated ambient gold particles |

---

## 🚀 Live Demo

> **[▶ Open in Browser](./index.html)** — No install needed, just open the file!

---

## 🖥️ How to Use

### Mouse / Touch
- **Click** any key to play it
- **Click and hold** for sustained notes

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `A` `S` `D` `F` `G` `H` `J` `K` `L` | White keys (C4 → B4) |
| `W` `E` `T` `Y` `U` `O` `P` | Black keys |
| `Space` | Hold Sustain Pedal |
| `Z` / `X` (+ Shift) | Octave Down / Up |

### Controls
- **Volume** — Master output level  
- **Reverb** — Hall reverb wet/dry mix  
- **Bass** — Low-shelf boost  
- **Tone** — Switch instrument preset  
- **Octave ± ** — Transpose keyboard range  
- **Sustain** — Toggle sustain pedal  
- **⏺ Record** — Start/stop recording; then Play or Download as MIDI  

---

## 🔬 How the Sound Works

The **Grand Piano** preset uses real acoustic physics:

```
Partial frequency: fn = n · f0 · √(1 + B·n²)

Where:
  f0 = fundamental frequency
  n  = harmonic number (1–8)
  B  = inharmonicity coefficient (0.00015 for piano strings)
```

This produces the characteristic slight sharpness of upper harmonics that
makes a piano sound like a piano rather than a simple sine wave.

On top of that:
- **Hammer noise** — 80ms bandpass-filtered white noise burst at note onset
- **Brightness envelope** — LPF starts wide open, closes as note decays
- **Dual-stage amplitude decay** — fast initial drop, then long resonant tail
- **Stereo width** — subtle panning across L→R by note position

---

## 📁 Project Structure

```
resonance-piano/
├── index.html        # The entire app — self-contained
├── README.md
├── LICENSE
└── assets/
    └── screenshot.png
```

---

## 🛠️ Tech Stack

- **HTML5** — Structure
- **Vanilla CSS** — Styling (glassmorphism, animations)
- **Vanilla JavaScript** — All logic
- **Web Audio API** — Synthesis, reverb, analysis
- **Google Fonts** — Playfair Display + Outfit

**Zero npm. Zero build step. Zero dependencies.**

---

## 📄 License

MIT License — see [LICENSE](./LICENSE)

---

## 👨‍💻 Author

**Tanish Sareen**
