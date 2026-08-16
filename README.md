# 🎵 Spotify Web Player Clone

An ultra-modern, feature-packed Spotify Web Player clone built with **Vanilla JavaScript, HTML5, and CSS3**. Includes a standalone **Web Audio Synthesizer Engine**, dynamic **Live Audio Visualizers**, interactive **Karaoke-style Lyrics**, a realistic **Vinyl Turntable player**, custom **Playlists**, and a **5-Band Graphic Equalizer** — all zero-dependency and running entirely in the browser.

---

## ✨ Key Features

### 🎧 Audio & Playback Engine
- **Built-in Generative Synth Engine**: Multi-track, zero-latency Web Audio Synthesizer with 6 genre-specific musical arrangements (Synthwave, Indie Pop, Cyberpunk, Lo-Fi, Folk, and Electro). No broken external MP3 links or CORS issues.
- **5-Band Graphic Equalizer**: Real-time parametric EQ (`60Hz`, `230Hz`, `910Hz`, `3.6kHz`, `14kHz`) powered by Web Audio `BiquadFilterNode` with presets (*Bass Boost, Electronic, Vocal, Acoustic, Treble, Flat*).
- **Live Real-time Audio Visualizer**: 3 distinct canvas visualization modes (*Frequency Bars, Oscilloscope Waveform, Radial Spectrum Circle*) driven by live FFT `AnalyserNode` data.
- **Playback Controls**: Seek scrubber, Volume with mute toggle, Variable Speed (`0.5x` – `2.0x`), Shuffle, Repeat (`Off`, `All`, `One`), and Crossfade.

### 🎨 Visuals & Aesthetics
- **Dual Now Playing Display Modes**:
  - **Cover Art Mode**: Crisp artwork with beat-pulsing ambient glow and a floating glassmorphism animated live equalizer badge.
  - **Vinyl Turntable Mode**: Realistic concentric micro-grooved vinyl record spinning smoothly at 14s/rev with dynamic specular sheen and an authentic tonearm that pivots on/off during play/pause.
- **Dynamic Background Backdrops**: Smooth ambient color gradient backdrops that automatically adapt to the accent color of the currently playing track.
- **Fullscreen Immersive Mode**: Distraction-free playback with oversized album art, real-time lyrics, and controls.

### 📝 Lyrics & Library
- **Synchronized Karaoke Lyrics**: Live scrolling lyrics highlighting current verses in sync with playback timestamp. Click any lyric line to jump directly to that timestamp.
- **Playlists & Queue Management**: Create custom playlists, add/remove songs, edit metadata, reorder the play queue, and manage Liked Songs.
- **Listening Stats & Analytics**: Track your listening minutes, top genres, play counts, and listening streaks.
- **Search & Discovery**: Instant client-side search across tracks, artists, and genres with top result spotlight cards.

### 📱 Responsive & Accessible
- **Mobile Optimized**: Bottom tab bar, sticky mini player bar, and slide-up full-screen mobile player sheet.
- **Rich Keyboard Shortcuts**: Control playback, seek, volume, like songs, open lyrics, and toggle fullscreen with single keypresses.
- **Theme Customizer**: Dark mode, Light mode, OLED Pure Black, and custom accent colors.
- **Persistent State**: Automatically saves liked songs, playlists, queue history, volume, and EQ preferences in `localStorage`.

---

## 🎹 Tracklist & Musical Arrangements

| # | Title | Artist | Genre | Key & BPM |
|---|-------|--------|-------|-----------|
| 1 | **Midnight Signal** | Neon Pulse | Synthwave / Electronic | D minor • 118 BPM |
| 2 | **Paper Planes** | The Sunday Club | Indie Pop | G Major • 104 BPM |
| 3 | **Neon Harbor** | Cyberdrive | Cyberpunk / Synthwave | F# minor • 126 BPM |
| 4 | **Slow Tide** | Luna Bay | Lo-Fi Chillout | E♭ Major • 82 BPM |
| 5 | **Copper Sky** | Cedar & Pine | Acoustic / Indie Folk | A minor • 94 BPM |
| 6 | **Little Machines** | Pixel Drift | Electro / Chiptune | C Major • 128 BPM |

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| <kbd>Space</kbd> / <kbd>K</kbd> | Play / Pause |
| <kbd>J</kbd> / <kbd>←</kbd> | Rewind 5 seconds |
| <kbd>L</kbd> / <kbd>→</kbd> | Fast-forward 5 seconds |
| <kbd>N</kbd> / <kbd>Shift</kbd> + <kbd>→</kbd> | Next track |
| <kbd>P</kbd> / <kbd>Shift</kbd> + <kbd>←</kbd> | Previous track |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Volume Up / Down (5%) |
| <kbd>M</kbd> | Toggle Mute |
| <kbd>S</kbd> | Toggle Shuffle |
| <kbd>R</kbd> | Cycle Repeat Mode (`Off` → `All` → `One`) |
| <kbd>Heart</kbd> / <kbd>H</kbd> | Like / Unlike current track |
| <kbd>Y</kbd> | Toggle Lyrics View |
| <kbd>Q</kbd> | Toggle Play Queue View |
| <kbd>F</kbd> | Toggle Fullscreen Mode |
| <kbd>?</kbd> | Show / Hide Keyboard Shortcuts Modal |
| <kbd>Esc</kbd> | Close active modal / Fullscreen / Context menu |

---

## 🚀 Getting Started

### Option 1: Run Directly in Browser
No build tools, package managers, or local web servers required!
1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/spotify-clone.git
   ```
2. Navigate into the folder:
   ```bash
   cd spotify-clone
   ```
3. Open `index.html` in any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari, Brave, etc.):
   ```bash
   # On Windows
   start index.html

   # On macOS
   open index.html

   # On Linux
   xdg-open index.html
   ```

### Option 2: Run with Live Server (VS Code)
1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Click **"Go Live"** in the bottom status bar or right-click `index.html` and select **"Open with Live Server"**.

---

## 🛠️ Technology Stack

- **Markup**: Semantic HTML5 with accessible ARIA tags
- **Styling**: Vanilla CSS3 (Custom Properties, CSS Grid, Flexbox, Glassmorphism, CSS Keyframe Animations)
- **Audio Engine**: Web Audio API (`AudioContext`, `GainNode`, `BiquadFilterNode`, `AnalyserNode`, `OscillatorNode`, `AudioBufferSourceNode`)
- **Graphics**: HTML5 Canvas 2D Context (Live Audio Visualizer)
- **Icons & Graphics**: Inline SVG vector graphics
- **Storage**: Browser `localStorage` API for state persistence

---

## 📂 Project Structure

```
spotify-clone/
├── index.html        # Complete Single-Page Application (HTML, CSS & JS)
├── README.md         # Documentation & Guide
└── spec/
    └── Tracks.md     # Audio track metadata, lyrics & arrangement specs
```

---

## 📄 License

Distributed under the **MIT License**. Free for personal, educational, and open-source use.
