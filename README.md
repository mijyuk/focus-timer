# Focus Timer

A simple, privacy-focused Pomodoro timer for focused work sessions.

## What It Does

Focus Timer is a clean, distraction-free Pomodoro timer that helps you work in focused 25-minute intervals. It tracks your completed sessions, persists your progress across browser refreshes, and works completely offline after the first load.

## Why It Exists

In a world full of distractions, maintaining focus is challenging. The Pomodoro Technique has proven effective for improving concentration and productivity. Focus Timer provides this time-tested method in the simplest possible form—no signup, no tracking, no distractions. Just you and your work.

## Features

- **Three Timer Modes**
  - Focus: 25 minutes for deep work
  - Short Break: 5 minutes to recharge
  - Long Break: 15 minutes for extended rest

- **Session Tracking**
  - Counts completed focus sessions each day
  - Automatically resets at midnight
  - Persists across browser refreshes

- **Offline Capable**
  - Works without internet after first load
  - All data stored locally on your device

- **Optional Sound Notifications**
  - Browser-based beep when timer completes
  - Default OFF to respect quiet environments
  - Uses Web Audio API (no external files)

- **Mobile Optimized**
  - Responsive design works on all screen sizes
  - Large touch targets (minimum 44x44px)
  - Works perfectly on phones starting at 320px width

- **Keyboard Shortcuts**
  - **Space**: Start/Pause timer
  - **R**: Reset timer

- **Accessible**
  - Semantic HTML5 structure
  - ARIA labels for screen readers
  - High contrast design (WCAG AA compliant)
  - Full keyboard navigation support

## How to Use

### Quick Start

1. Open `index.html` in any modern web browser
2. Click "Start" to begin a 25-minute focus session
3. Work until the timer completes
4. Take a break using the Short Break or Long Break buttons
5. Repeat

### Tips

- Complete 4 focus sessions before taking a long break
- Enable sound notifications if you want audio alerts
- Use keyboard shortcuts (Space to start/pause, R to reset) for faster control
- The timer works offline—perfect for focused work without internet distractions

## Privacy

**This app respects your privacy completely:**

- ✅ No account required
- ✅ No data collection
- ✅ No tracking or analytics
- ✅ No external requests
- ✅ No cookies
- ✅ All data stays on your device

Your session count and timer state are stored in your browser's localStorage only. Nothing is ever sent to any server.

## Deployment

### GitHub Pages (Recommended)

1. **Create a GitHub repository**
   ```bash
   git init
   git add .
   git commit -m "Initial release: Focus Timer v1.0"
   ```

2. **Push to GitHub**
   ```bash
   # Create a new repository on github.com first, then:
   git remote add origin https://github.com/YOUR-USERNAME/focus-timer.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select **main** branch
   - Select **/ (root)** folder
   - Click **Save**

4. **Access your app**
   - Your app will be live at: `https://YOUR-USERNAME.github.io/focus-timer/`
   - It may take a few minutes to deploy

### Alternative: Open Locally

Simply open `index.html` in any web browser. No server required.

## Browser Compatibility

### Minimum Requirements

- **Chrome/Edge**: Version 90+ (2021)
- **Firefox**: Version 88+ (2021)
- **Safari**: Version 14+ (2020)
- **Mobile browsers**: iOS Safari 14+, Chrome Mobile 90+

### Required Features

- ES6 JavaScript support
- localStorage API
- Web Audio API (for sound notifications)
- CSS Grid and Flexbox

All modern browsers from 2021 onwards are fully supported.

## Technical Details

- **Tech Stack**: Vanilla HTML, CSS, and JavaScript
- **Dependencies**: None
- **Build Process**: None required
- **File Size**: ~12KB (single file)
- **Performance**: Instant load, minimal memory usage

## License

MIT License

Copyright (c) 2026 Focus Timer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

**Made with focus. Built for focus.**
