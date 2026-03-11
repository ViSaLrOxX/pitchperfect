# PitchPerfect 

A browser-based chromatic guitar tuner using real-time microphone input and pitch detection. No install, no dependencies just open `index.html` in Chrome and allow microphone access.

## Features
- Real-time pitch detection via microphone
- Chromatic tuner — detects any note (C through B, all octaves)
- Animated needle meter with ±50 cent range
- Displays frequency in Hz, note name, and octave
- Highlights the closest guitar string in standard tuning
- Clear in-tune / tune-up / tune-down feedback
- Works for guitar, bass, ukulele, or any instrument

## Tech Stack
- Vanilla JavaScript
- Web Audio API (MediaStream, AnalyserNode)
- Autocorrelation algorithm for pitch detection
- HTML5 / CSS3

## How to Run
1. Open `index.html` in Chrome or Firefox
2. Click **Start Tuner**
3. Allow microphone access when prompted
4. Play a string — the note and tuning status appear in real time

## Algorithm
Pitch is detected using an autocorrelation function on time-domain audio data from an `AnalyserNode`. The detected frequency is converted to cents offset from the nearest equal-tempered note using:

```
semitones = 12 × log₂(f / 440)
cents = (semitones − round(semitones)) × 100
```

## Standard Tuning Reference
| String | Note | Frequency |
|--------|------|-----------|
| 6th (low) | E2 | 82.41 Hz |
| 5th | A2 | 110.00 Hz |
| 4th | D3 | 146.83 Hz |
| 3rd | G3 | 196.00 Hz |
| 2nd | B3 | 246.94 Hz |
| 1st (high) | E4 | 329.63 Hz |
