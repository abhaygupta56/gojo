# Hollow Purple

A browser-based, anime-inspired augmented reality experiment that brings gesture-controlled energy effects to a live webcam feed. Inspired by the Red, Blue and Hollow Purple abilities in *Jujutsu Kaisen*.

## Features

- Real-time two-hand tracking using MediaPipe Hands.
- Intentional energy summoning through a closed-fist-to-open-palm gesture.
- Fingertip tracking and directional projectile release.
- Red and Blue fusion into a larger Hollow Purple orb.
- Animated sprite sheets, dynamic lighting, branching lightning and particle effects.
- Simulated gravitational attraction, shockwaves, debris and environmental damage.
- Minimal, edge-to-edge camera interface.

## Getting started

Requirements: a modern browser (Chrome or Edge recommended), a webcam, internet access for MediaPipe, and a local HTTP server. No backend or npm installation is required.

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Open `index.html` with the Live Server extension.
4. Allow camera access. If automatic startup fails, click **Start camera**.
5. Optionally press F11 for browser fullscreen.

Alternatively, if Python is installed, run the following from the project root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser. Camera access requires localhost or HTTPS.

## Gesture controls

| Gesture | Action |
| --- | --- |
| Close fist, then open right palm | Summon Red |
| Close fist, then open left palm | Summon Blue |
| Extend a single finger | Transfer energy to its tip |
| Extend another finger | Switch fingertip focus |
| Quickly flick the active fingertip | Launch the energy projectile |
| Bring Red and Blue fingertips together | Generate Hollow Purple |
| Close fist | Dismiss held Red or Blue energy |

Hollow Purple expands from the original orb size rather than starting as a tiny spark. Once a fingertip is selected, the tracking logic avoids automatically switching back to the palm.

## Project structure

```text
Hollow-Purple/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
├── assets/
│   ├── loop.png
│   ├── summoning.png
│   ├── red-shoot.png
│   ├── red-impact.png
│   ├── blue-loop.png
│   ├── blue-summoning.png
│   ├── blue-shoot.png
│   ├── blue-impact.png
│   ├── purple-loop.png
│   ├── purple-summoning.png
│   ├── purple-shoot.png
│   └── purple-impact.png
├── .gitignore
└── README.md
```

## How it works

```mermaid
flowchart TD
    A[Webcam feed] --> B[MediaPipe Hands]
    B --> C[Hand landmarks and gesture recognition]
    C --> D[Energy state and fingertip tracking]
    D --> E[Summoning and fusion]
    D --> F[Projectile motion and impact]
    E --> G[Canvas rendering]
    F --> G
    H[Animated PNG sprite sheets] --> G
    G --> I[Live visual overlay]
```

- **HTML:** Camera, canvas and minimal startup interface.
- **CSS:** Fullscreen layout and mirrored camera presentation.
- **JavaScript:** Gesture recognition, hand assignment, animation, motion simulation and rendering.
- **Assets:** Locally stored energy animation sprite sheets.
- **MediaPipe Hands:** Estimates hand landmarks from webcam frames in the browser.

## Performance and limitations

The project uses bounded particle counts, cached damage textures and a frame-based rendering loop. Optional camera lens distortion is disabled by default to reduce rendering overhead.

Effects are simulated overlays, not real-world physics or 3D wall detection. Forward shooting uses approximate landmark depth; gesture accuracy and performance depend on lighting, camera quality and hardware. The camera feed is processed by the browser application; MediaPipe dependencies are loaded from a CDN.

## Credits

- Hand tracking: [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe).
- Visual assets: AI-generated and adapted for this project.
- Creative inspiration: *Jujutsu Kaisen* by Gege Akutami. This is an unofficial fan-inspired project and is not affiliated with the rights holders.

No project license has been specified. Review the applicable asset and dependency terms before redistribution or commercial use.
