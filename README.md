# 🎙 VOCALYZE — Voice Analysis System

> A browser-based vocal analysis tool that runs entirely on the client side — no server, no backend, no installation. Works on Android, iOS, and desktop.

---

## 🚀 Live Demo (GitHub Pages)

After deploying (see below), your app will be live at:
```
https://<your-username>.github.io/vocalyze/
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎙 Live Recording | Capture voice directly from microphone |
| 📁 File Upload | Analyze pre-recorded audio (MP3, WAV, M4A, OGG, AAC, FLAC) |
| ▶ Playback | Play back captured or uploaded audio with progress control |
| 📊 Frequency Spectrum | 7-band spectral visualization (Sub Bass → Air) |
| 🎯 Formant Analysis | F1–F4 formant detection with range benchmarks |
| 🕸 Vocal Profile Radar | 5-dimension radar chart of vocal qualities |
| 📐 Parameter Definitions | Expandable explanations of every measurement |
| 📝 Full Narrative Report | Personalized written analysis across 5 dimensions |
| 📱 Mobile-First | Responsive design for Android & iOS |

---

## 📋 Analysis Script

The app includes a 5-passage analysis script designed to elicit all acoustic features needed for thorough analysis:

| Section | Purpose | Key Measurements |
|---|---|---|
| §1 Fundamental Frequency Baseline | Slow, deliberate speech | F0, pitch range, vibrato |
| §2 Formant & Resonance Mapping | Harvard sentences / vowel-rich text | F1–F4, vowel space |
| §3 Sibilance & High-Frequency Content | Sibilant-rich tongue twisters | Fricatives, 4–8 kHz |
| §4 Low-Frequency & Chest Resonance | Resonant low-frequency words | Sub-200 Hz, chest voice |
| §5 Dynamic Range & Prosody | Expressive, varied speech | Jitter, shimmer, prosody |

---

## 📐 Parameters Measured

### 1. Fundamental Frequency (F0)
- **What it is**: Rate of vocal fold vibration; perceived pitch
- **Unit**: Hz
- **Benchmarks**: 85–155 Hz (bass/baritone) | 155–210 Hz (tenor/mezzo) | 210–255 Hz (soprano)
- **Pleasantness weight**: 20%

### 2. Harmonics-to-Noise Ratio (HNR)
- **What it is**: Ratio of tonal energy to noise energy
- **Unit**: dB
- **Benchmarks**: < 7 dB (poor) | 7–14 dB (fair) | 14–22 dB (good) | > 22 dB (excellent)
- **Pleasantness weight**: 30%

### 3. Jitter (Pitch Perturbation)
- **What it is**: Cycle-to-cycle variation in F0
- **Unit**: %
- **Benchmarks**: < 0.5% (excellent) | 0.5–1.04% (normal) | 1.04–2.5% (elevated) | > 2.5% (high)
- **Pleasantness weight**: 20%

### 4. Shimmer (Amplitude Perturbation)
- **What it is**: Cycle-to-cycle variation in amplitude
- **Unit**: dB
- **Benchmarks**: < 0.8 dB (excellent) | 0.8–1.5 dB (normal) | 1.5–3.0 dB (elevated) | > 3.0 dB (high)
- **Pleasantness weight**: 15%

### 5. Spectral Centroid
- **What it is**: "Center of mass" of the frequency spectrum; perceived brightness
- **Unit**: Hz
- **Benchmarks**: < 1200 Hz (dark/warm) | 1200–2000 Hz (balanced) | 2000–3000 Hz (bright) | > 3000 Hz (harsh)
- **Pleasantness weight**: 15%

### 6. Formants (F1–F4)
- **F1**: 250–900 Hz — Vowel height (open/close)
- **F2**: 900–2800 Hz — Vowel backness (front/back)
- **F3**: 2800–4000 Hz — Vocal tract individuality, "singer's formant"
- **F4**: 4000–5000 Hz — Glottal source quality

### 7. Frequency Band Analysis (7 bands)
| Band | Range | Perceptual Role |
|---|---|---|
| Sub Bass | 20–80 Hz | Rumble, body |
| Bass | 80–300 Hz | Warmth, fullness |
| Low Mid | 300–800 Hz | Body, muddiness |
| Mid | 800–2000 Hz | Presence, intelligibility |
| Presence | 2000–4000 Hz | Attack, clarity |
| Sibilance | 4000–8000 Hz | Sibilants, air |
| Air | 8000–16000 Hz | Sparkle, airy quality |

---

## 📱 Mobile Compatibility

| Platform | Browser | Status |
|---|---|---|
| iOS Safari | 14.5+ | ✅ Full support |
| iOS Chrome | Any | ✅ Full support |
| Android Chrome | 80+ | ✅ Full support |
| Android Firefox | Any | ✅ Full support |
| Samsung Internet | 12+ | ✅ Full support |
| Desktop Chrome | Any | ✅ Full support |
| Desktop Firefox | Any | ✅ Full support |
| Desktop Safari | Any | ✅ Full support |

> **Note**: Microphone recording requires HTTPS (which GitHub Pages provides automatically). File upload works on all platforms.

---

## 🛠 Deploy to GitHub Pages (Step by Step)

### Method 1: Upload via GitHub Web Interface

1. Go to [github.com](https://github.com) and sign in
2. Click **"New repository"**
3. Name it `vocalyze` (or any name you prefer)
4. Set to **Public**, check **"Add a README file"**
5. Click **"Create repository"**
6. Click **"Add file" → "Upload files"**
7. Upload `index.html`
8. Click **"Commit changes"**
9. Go to **Settings → Pages**
10. Under **"Source"**, select **"Deploy from a branch"**
11. Branch: `main`, Folder: `/ (root)` → Click **Save**
12. Wait ~2 minutes, then visit `https://<username>.github.io/vocalyze/`

### Method 2: Git CLI

```bash
# Clone or create repo
git clone https://github.com/<your-username>/vocalyze.git
cd vocalyze

# Copy index.html into this folder
cp /path/to/index.html .

# Push to GitHub
git add index.html README.md
git commit -m "Add VOCALYZE voice analysis app"
git push origin main

# Enable GitHub Pages in repo Settings → Pages
```

### Method 3: GitHub CLI

```bash
gh repo create vocalyze --public --source=. --remote=origin --push
```

---

## 🏗 Project Structure

```
vocalyze/
├── index.html        # Complete single-file application
└── README.md         # This file
```

The entire app is a single self-contained HTML file with no dependencies, no npm, no build step.

---

## 🎤 How to Use

### Recording Mode
1. Open the app
2. Read the **Analysis Script** (shown on screen) aloud
3. Tap the **red record button** to start
4. Speak all 5 passages naturally (~60–90 seconds)
5. Tap again to stop
6. Use the **playback bar** to review your audio
7. Tap **RUN FULL ANALYSIS**

### Upload Mode
1. Switch to the **UPLOAD** tab
2. Tap the upload zone or drag & drop an audio file
3. Supported formats: MP3, WAV, M4A, OGG, AAC, FLAC
4. Preview with the playback controls
5. Tap **RUN FULL ANALYSIS**

---

## 📊 Pleasantness Score Interpretation

| Score | Label | Description |
|---|---|---|
| 85–100 | EXCEPTIONAL | Top tier; broadcast/professional quality |
| 75–84 | VERY PLEASANT | Highly appealing; well-balanced |
| 65–74 | PLEASANT | Agreeable; minor refinements possible |
| 55–64 | MODERATE | Functional; noticeable areas for improvement |
| 40–54 | NEEDS ATTENTION | Several parameters outside optimal range |
| 0–39 | CHALLENGING | Significant vocal work recommended |

---

## 🔬 Technical Notes

- **Analysis engine**: Web Audio API (built into all modern browsers)
- **F0 estimation**: Autocorrelation method on raw PCM data
- **FFT size**: 8192 bins for high frequency resolution
- **Formant detection**: Peak-picking in smoothed spectral regions
- **No data leaves the device** — all processing is local
- **No API keys, no accounts, no tracking**

---

## 🤝 Contributing

PRs welcome! Ideas for enhancement:
- [ ] Long-term vocal tracking (localStorage)
- [ ] Export PDF report
- [ ] Comparison mode (two recordings)
- [ ] Pitch contour display over time
- [ ] More detailed jitter/shimmer via PRAAT-style algorithm

---

## 📄 License

MIT — use freely for personal or commercial purposes.
