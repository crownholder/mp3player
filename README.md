# MP3 Player

A sleek, cross‑platform MP3 player with playlists, shuffle, repeat, and background audio. Built for reliability and simple UX.

![screenshot](docs/screenshot.png)

## Features

- Play, pause, seek, next/previous
- **Shuffle** (true random, no immediate repeats) and **Repeat** (track or queue)
- Playlists & queue management
- Background/lock‑screen controls (where supported)
- Media notifications & headset controls (where supported)
- Local files and remote streaming URLs
- Lightweight, modular architecture

> This repo is framework‑agnostic by default. See the **Getting Started** for React Native (Expo) or Web templates.

---

## Tech Stack (suggested)

- **React Native (Expo)** + [`react-native-track-player`](https://github.com/doublesymmetry/react-native-track-player) for robust background audio
- **TypeScript** for type‑safe code
- **Jest** for unit tests
- Optional: **Web** demo using the HTML5 `Audio` element

> You can swap in a different audio layer if preferred. The app logic (queue, shuffle, repeat, UI) is decoupled from the player engine.

---

## Getting Started

### 1) Prerequisites

- Node 18+ and pnpm or yarn
- Xcode (for iOS), Android Studio (for Android)
- Expo CLI (if using Expo)

### 2) Clone

```bash
git clone https://github.com/<your-username>/mp3player.git
cd mp3player
```

### 3) Install

```bash
# choose one
pnpm install
# or
yarn install
# or
npm install
```

### 4) Configure (optional)

Create `.env` (or app config) for any remote URLs, analytics keys, etc.

```
MEDIA_BASE_URL=https://example.com/audio/
```

### 5) Run (React Native / Expo)

```bash
# start the dev server
pnpm expo start
# or yarn expo start
```

- **iOS**: press `i` (Simulator) or run from Xcode
- **Android**: press `a` (Emulator) or run from Android Studio
- **Web (demo)**: press `w`

### 6) Run (Web‑only demo)

```bash
pnpm dev
# or: yarn dev / npm run dev
```

---

## Project Structure

```
mp3player/
├─ app/                      # screens, navigation (RN/Expo)
├─ src/
│  ├─ player/                # thin wrapper around audio engine
│  │   ├─ index.ts           # player interface
│  │   ├─ trackPlayer.ts     # RN Track Player adapter
│  │   └─ webAudio.ts        # Web adapter (HTMLAudioElement)
│  ├─ core/                  # queue, shuffle, repeat logic (pure TS)
│  ├─ components/            # UI components
│  ├─ hooks/                 # reusable hooks
│  └─ utils/
├─ assets/                   # icons, sample audio (LFS recommended)
├─ docs/                     # screenshots, design notes
└─ tests/                    # unit tests
```

The **core** module contains pure functions for queue management, shuffle, and repeat. This keeps the player engine pluggable.

---

## Audio Files (Git LFS recommended)

If you commit `.mp3` files, use **Git LFS** to avoid huge git objects:

```bash
git lfs install
git lfs track "*.mp3"
git add .gitattributes
git add path/to/audio/*.mp3
git commit -m "Track audio with LFS"
git push
```

Alternatively, stream from remote URLs (recommended for large libraries).

---

## Usage

### Add Tracks

```ts
import { addToQueue, play } from "@/player";

await addToQueue([
  {
    id: "track-001",
    url: "https://example.com/audio/song1.mp3",
    title: "Song One",
    artist: "Artist",
    artwork: "https://example.com/cover1.jpg"
  },
  {
    id: "track-002",
    url: require("../assets/audio/local-song.mp3"), // RN asset
    title: "Local Song",
    artist: "Band"
  }
]);

await play();
```

### Shuffle & Repeat

```ts
import { setShuffle, setRepeatMode } from "@/core";

setShuffle(true);               // enable true random without immediate repeats
setRepeatMode("queue");         // "off" | "track" | "queue"
```

### Background Controls (React Native)

When using `react-native-track-player`, register the service:

```ts
// index.js (or entry file)
import TrackPlayer from "react-native-track-player";
import playbackService from "./src/player/playbackService";

TrackPlayer.registerPlaybackService(() => playbackService);
```

---

## Scripts

```bash
pnpm lint
pnpm test
pnpm typecheck
pnpm build
```

---

## Troubleshooting

### “failed to push some refs”

Your local branch likely doesn’t match the remote’s branch name/history.

```bash
git fetch origin
git branch -r                       # see remote branches
git remote show origin              # see default branch
git rebase origin/HEAD              # rebase onto the remote default
git push -u origin HEAD             # set upstream & push
```

If the repo is empty, the first push creates the branch:

```bash
git push -u origin HEAD
```

### Large files rejected

Enable Git LFS (see **Audio Files** above).

### iOS build issues

- Ensure you’ve run `npx pod-install` in the iOS directory (for RN native modules).
- Clean derived data in Xcode if weird linker errors appear.

### Android build issues

- Ensure Android SDK and NDK versions match plugin requirements.
- If release build fails, try `cd android && ./gradlew clean`.

### Web playback quirks

- Most browsers require a **user gesture** to start audio.
- Some formats need CORS headers if hosted remotely.

---

## Roadmap

- Equalizer & audio effects
- Download for offline playback
- Smart playlists (recently added, most played)
- Crossfade & gapless playback
- Lyrics & waveform view

---

## Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit changes: `git commit -m "Add my feature"`
4. Push: `git push -u origin feature/my-feature`
5. Open a Pull Request

---

## License

MIT © {year} {author}

Replace `{year}` and `{author}` as needed.
