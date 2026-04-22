# Natal Synth

A synthesizer tuned to your natal chart. Enter a birth date, time, and location — the synth parameters are derived from planetary positions, aspects, and elemental dominance.

## Live demo

Deploy to GitHub Pages (see below) and visit `https://<your-username>.github.io/natal-synth/`.

## Files

```
index.html          — the synth UI and audio engine (~47KB)
natal-chart-lib.js  — astrological calculation library (~747KB, loaded separately)
README.md
```

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `natal-synth`)
2. Push both files:

```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/<your-username>/natal-synth.git
git push -u origin main
```

3. In the repo → **Settings → Pages → Source**: set branch to `main`, folder to `/ (root)`
4. Visit `https://<your-username>.github.io/natal-synth/`

## Deploy to Netlify (drag & drop)

Drag the folder onto [netlify.com/drop](https://app.netlify.com/drop) — done.

## Deploy to Vercel

```bash
npx vercel --prod
```

No build step needed. Both files are static assets.

## How it works

### Astrology → sound mapping

| Planet | Parameter | Range |
|---|---|---|
| Mercury | Filter cutoff | 80 Hz → 18 kHz (exponential) |
| Venus | Osc 2 detune + sustain | ±1200 cents (full octave) |
| Mars | LFO rate | 0.05 Hz → 18 Hz (audio-rate flutter) |
| Jupiter | LFO depth + delay time | Full filter sweep |
| Saturn | Filter resonance + release | Q 1→30, release 0.05→6s |
| Uranus | Bitcrush depth + ring mod mix | 16-bit clean → 2-bit destruction |
| Neptune | Osc 3 mix + reverb tail | 0.3s → 8s |
| Sun sign | Attack (exponential) | 1ms → 3s |
| Moon sign | Decay | 20ms → 2s |
| Rising sign | Ring mod interval ratio | Harmonious → dissonant clang |
| Mars sign element | LFO waveform shape | sine / square / saw / triangle |
| Dominant element | Oscillator waveforms + filter type | Fire=saw/highpass, Water=sine/lowpass, etc. |

### Signal chain

```
Osc1 + Osc2 (detuned) + Ring mod (Osc3 × Osc1)
  → Bitcrusher
  → Waveshaper distortion
  → Biquad filter (type varies by element)
  → Stereo chorus (L/R detuned delay lines)
  → Delay (with feedback)
  → Reverb (synthetic IR convolver)
  → Master output
```

Two LFOs run globally: LFO1 modulates filter frequency, LFO2 modulates pitch per note.

### Keyboard

| Row | Keys | Notes |
|---|---|---|
| Octave 3 white | `Z X C V B N M` | C3 – B3 |
| Octave 3 black | `S D G H J` | C#3 D#3 F#3 G#3 A#3 |
| Octave 4–5 white | `Q W E R T Y U I O` | C4 – D5 |
| Octave 4–5 black | `2 3 5 6 7 9 0` | C#4 D#4 F#4 G#4 A#4 C#5 D#5 |

Click keys or use the computer keyboard. Octave shift and manual overrides (distortion, bit depth, reverb, delay feedback) are available via sliders.

## License

MIT
