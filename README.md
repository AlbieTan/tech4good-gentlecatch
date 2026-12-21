# GentleCatch

A camera-controlled movement game developed for Precious Active Ageing Centre. Players move their hands to catch falling garden shapes and avoid hazards, either on their own or in a local split-screen game with another player.

**[Play the browser demo](https://tech4good-gentlecatch.vercel.app/)** · **[Raspberry Pi kiosk guide](docs/raspberry-pi-kiosk.md)** · **[Developer handover](docs/getting-started-next-team.md)**

**Status:** Completed and handed over on 12 November 2026.

## The experience

GentleCatch brings game selection and play into one camera-based flow for older adults. Players can choose the player count, pace and round length with hand gestures, then play seated or standing. A staff-operated menu and keyboard practice mode offer alternative ways to get started.

The kiosk returns to its gesture menu after each round, so the next session can begin without a mouse once camera access has been configured. Adjustable pace and short rounds let players choose how they want to play.

![Camera-only round-time menu, with the camera feed omitted](docs/screenshots/kiosk-menu.png)

*Players hold a hand beside their face to choose a round length. This documentation preview omits the camera feed.*

![Two-player split-screen gameplay preview](docs/screenshots/pvp-preview.png)

*Local two-player gameplay with sample scores and cursors. In a live session, the camera feed appears behind the game; no player is captured in this preview.*

## My contribution

I built on [Hakrrrm's initial Tech4Good prototype](https://github.com/Hakrrrm/tech4good), developing the later interface, camera-only kiosk flow and local two-player versions. My work focused on connecting setup, player registration, gameplay and results into a repeatable session, alongside Raspberry Pi deployment and handover documentation for the next team.

The project brought together interface design, browser-based movement tracking and the practical requirements of running a shared kiosk. The developed prototype includes gesture-based setup, solo and two-player play, and automatic return to the menu. Sustained tracking performance on the target Raspberry Pi still needs further validation.

## User testing and design decisions

**Keeping the interaction simple.** During our initial user testing, older adults expressed a preference for a simple experience. An additional controller introduced another component to learn and manage, so we shifted towards camera-based gesture control for both setup and gameplay.

**Adding a shared experience.** Participants also wanted multiplayer, which led us to explore local two-player play. Supporting two players made tracking more demanding, particularly when hands overlapped or players moved close together, creating trade-offs between responsiveness and reliable player tracking.

**Comparing tracking approaches.** We retained palm tracking as the default and introduced an optional pose-first tracking beta to compare how the approaches handle two-player interaction. The beta remains an exploratory alternative, with its own performance requirements.

**Limits of the user feedback.** We did not hold a follow-up testing session with participants after these changes. The initial feedback informed our direction, but we have not established whether the revised controls made the experience easier to use or whether multiplayer met participants' expectations.

**What remains unresolved.** Tracking can still become unreliable when players overlap or bystanders enter the camera view. Sustained solo and multiplayer performance on the target Raspberry Pi also needs further validation. These limitations are documented in the handover to guide the next team's testing and development.

## Project status and handover

**Completed and handed over on 12 November 2026.** The team's Tech4Good project has ended, and this repository preserves the prototype and documentation for future development. Handover does not mean the remaining tracking and Raspberry Pi performance limitations have been resolved; see the deployment checks and known limitations below.

**Next team:** start with the [developer getting-started and handover guide](docs/getting-started-next-team.md).

| Resource | Link |
| --- | --- |
| Original foundation by Hakrrrm | [Hakrrrm/tech4good](https://github.com/Hakrrrm/tech4good) |
| Developed GentleCatch version by AlbieTan | [AlbieTan/tech4good-gentlecatch](https://github.com/AlbieTan/tech4good-gentlecatch) |
| Browser testing site | [GentleCatch on Vercel](https://tech4good-gentlecatch.vercel.app/) |

## What you can play

| Mode | Setup and controls | What happens |
| --- | --- | --- |
| **Camera-only kiosk** (default `/`) | Hands choose player count, pace and time. No mouse is needed after the first camera-permission setup. | Eight-second safety notice → three gesture choices → face-and-hand registration → three-second countdown → game → results → automatic return to the gesture menu. |
| **Classic menu** (`/?mode=manual`) | A staff member uses mouse or keyboard to choose settings. Camera-controlled play still uses tracked hands. | Offers the same solo and two-player game, plus a clearly labelled pose-first PvP tracker **beta** for comparison. |
| **Keyboard practice** (classic menu, solo only) | Choose **Try solo with keyboard**, then use arrow keys or W/A/S/D. | Lets someone try the game without granting camera access. Space or Escape pauses during keyboard play. |

The camera-only kiosk uses the palm tracker for **both** solo and two-player play. The optional pose-first beta is available only from the classic menu; it is not the default kiosk path.

### Camera-only session, step by step

1. The opening notice stays on screen for **at least eight seconds** while the camera and local tracking models start. Only players should remain in camera view.
2. At **Players**, one person raises one hand for Solo; two people stand or sit side by side and each raise one hand for Together. Hold the detected choice until the progress bar fills.
3. At **Difficulty** and **Round time**, either player holds **one** raised hand left, middle or right of their own face. Lower hands briefly between choices so a previous gesture does not select the next screen. The settings are Gentle / Steady / Lively and 20 / 30 / 60 seconds.
4. Registration checks the expected number of visible faces, associates a nearby hand with each player, and waits for stable detections. The face and hand positions lock when the **three-second countdown** begins; brief detector reordering cannot restart it.
5. During play, the palm position drives a circular cursor. In Together mode, Player 1 stays left and Player 2 stays right. Each side receives the same object type and starting position within its lane, with separate scores and streaks.
6. Results stay visible for **eight seconds**, then the kiosk returns to the camera menu. Players must lower their hands before making the next choice. A healthy camera stream and tracker are reused instead of being reloaded.

The menu needs a valid face–hand pairing and a hold of about **1.2 seconds**. A pending two-player choice pauses through a brief missed detection of up to **450 ms**, then resumes when the same face slots return. A longer gap resets the choice. Difficulty and round time use the **same** tracker and thresholds and reset on detection loss.

## Game rules

- Catch **leaves, flowers, hearts and stars** for 10, 15, 20 and 25 points respectively. Every three consecutive catches raises the multiplier by one, up to **×4**.
- Avoid **bombs and germs**. They deduct 25 and 15 points respectively (never below zero) and reset the streak.
- A missed collectible increases the missed count; missed hazards do not. The round ends when its time expires or the pace's miss limit is reached. In two-player play, the shared miss limit is doubled.
- Gentle, Steady and Lively increase falling speed, spawn frequency and on-screen object count while reducing the allowed misses. Players can choose a comfortable pace; seated and standing play are both welcome.
- Two-player mode is a **local split-screen score battle**, not network multiplayer. Each player collects objects only in their own half. The higher score wins; ties are possible.

## Tracking: models, APIs and safeguards

There is **no cloud vision API**. The app uses browser camera access (`getUserMedia`) and runs model inference on the device. Model files and WebAssembly assets are bundled under [`public/models`](public/models) and [`public/wasm`](public/wasm).

| Path | Technology | Use |
| --- | --- | --- |
| Default kiosk and normal classic camera play | [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/web_js) **Hand Landmarker** plus **Face Detector** | Palm landmarks control the cursor. Face detection supports menu choices, player registration and classic-menu re-entry checks. Tracking runs in a Web Worker; it tries GPU for hands, then falls back to CPU. |
| Optional classic-menu PvP beta | [TensorFlow.js MoveNet MultiPose](https://github.com/tensorflow/tfjs-models/tree/master/pose-detection) on WebGL | Associates a pose's nose, torso and wrist for each player. It is a comparison path and may be slower or unavailable on a Raspberry Pi. |

When several people appear during setup, the palm path estimates proximity from face-box size and considers only the largest face for Solo or the two largest separated faces for Together. The pose-first beta uses apparent shoulder span instead. Once chosen in the kiosk menu, those face slots are retained through the remaining choices and registration; hands closer to an ignored face are rejected. These are **2-D estimates, not true depth measurements**.

The face check is **positional tracking, not facial recognition or biometric identity verification**. It does not know whether a returning person is the same individual. In the kiosk, a player missing for roughly 1.8 seconds ends the round rather than allowing a new person to inherit their controls. In the classic menu, the game can pause for positional re-entry checks; the pose-first beta additionally asks for manual same-player confirmation. Normal palm-tracked gameplay turns face detection off to save work, so an extra person cannot be reliably detected or locked out throughout a round. Keep bystanders outside the camera view.

For performance, the kiosk requests approximately **640 × 360** camera frames, downsamples hand inference to **384 × 216**, and caps palm inference at **30 FPS**. Face checks run at most **8 FPS** during setup and recovery. The game loop is capped at 30 updates per second, and inference frames are not queued while the worker is busy. These are **ceilings, not guaranteed frame rates**. Real FPS depends on browser, lighting, camera, thermals and hardware.

Camera frames are processed in browser memory and are not uploaded or saved by the app. GentleCatch is a recreational wellbeing game, **not** a medical device, fall detector or rehabilitation assessment.

## Run locally

Use Node.js **20.19+ or 22.12+** and a current browser. From this repository:

```bash
npm ci
npm run dev
```

Open `http://127.0.0.1:5173/` for the camera-only kiosk or `http://127.0.0.1:5173/?mode=manual` for the classic menu. Allow camera permission when prompted. Browser camera access requires a secure context; localhost/loopback works for local testing, while a remote site should use HTTPS.

```bash
npm test          # unit tests
npm run build     # static production files in dist/
npm run preview   # locally serve the production build
```

The `?preview=...` routes used to make the screenshots above are development-only and do not start a real camera session.

## Deploy on a Raspberry Pi

**Pi 5 is preferred**, particularly for two-player play. A Pi 4 may struggle with sustained tracking. The camera and kiosk startup have been tested on a Pi 5 with a Logitech C920; sustained solo and PvP frame rates still need a full-session check on the target board.

1. Install **Raspberry Pi OS 64-bit with Desktop**, a suitable power supply, Chromium, and a UVC-compatible webcam. Use a current Node.js version meeting the requirement above if building on the Pi.
2. Clone this branch on the Pi and build it, or build on another computer and copy the resulting `dist/` directory to the Pi:

   ```bash
   git clone --branch v9-final-debugging-edits https://github.com/AlbieTan/tech4good-gentlecatch.git
   cd tech4good-gentlecatch
   npm ci
   npm run build
   python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
   ```

3. Allow camera access for the localhost game through Chromium policy. On the tested Pi 5, Chromium's PipeWire camera path hung while listing devices even though the C920 worked with `v4l2-ctl`. Launching Chromium with `--disable-features=WebRtcPipeWireCamera` made the browser detect the C920 and play 640 × 360 video. The included [`pi/start-kiosk.sh`](pi/start-kiosk.sh) applies that device-specific setting.
4. Configure the included user service to start the static server before Chromium and restart it on failure. Launch Chromium in kiosk mode at the same loopback URL. Follow the [official Raspberry Pi kiosk tutorial](https://www.raspberrypi.com/tutorials/how-to-use-a-raspberry-pi-in-kiosk-mode/) for the installed desktop's autostart method. The [Pi-specific guide](docs/raspberry-pi-kiosk.md) has the terminal commands, camera policy and recovery checks.
5. Cold-reboot the Pi and verify that the browser opens, camera permission persists, the menu works without a mouse, both players remain tracked, and results return to the menu.

Do not use a browser flag that silently grants camera access to every site. Keep a staff-accessible way to exit kiosk mode or stop the Pi; the game UI is not an emergency stop.

### Before a real session

| Check | Why it matters |
| --- | --- |
| Even light on faces and hands; camera near display height | Low light, blur and backlighting reduce detections. |
| Both players fully in view, on separate sides, with space between them | Crossed arms, overlapping faces and hands, or a third person can make ownership ambiguous. |
| Hands visible beside (not covering) faces during setup | The menu and registration deliberately reject uncertain face–hand pairings. |
| Watch actual palm FPS and responsiveness for a full 60-second PvP round | A successful startup alone does not establish Pi performance. |
| Test loss of camera, player leaving frame, round end and reboot recovery | Kiosk operation must recover safely without a mouse. |
| Offer seated play and a staff-assisted alternative | Players should stop if movement is uncomfortable or tracking becomes frustrating. |

## Known limitations and troubleshooting

- **Selection bar not filling:** lower all hands briefly after the previous choice, then show only one hand beside a visible face. Keep the hand in one zone. Two-player mode selection tolerates a brief dropout, while difficulty and time choices reset on detection loss.
- **Tracking lags:** improve light, avoid backlighting, close other tabs and camera apps, and check the on-screen tracker FPS/inference time. The Pi 5 is the recommended starting point for PvP; Pi 4 PvP is unverified.
- **Two players swap or cannot register:** stand farther apart, keep hands on your own sides, avoid crossing the middle, and keep bystanders out of view. The app uses position, not biometric identity.
- **No camera:** confirm the browser has permission for the exact localhost origin, the webcam is connected and unused by another app, and Chromium is running on the Pi desktop. If a Pi 5 with a USB webcam stays at “Waiting for the camera”, try the direct V4L2 launch in the [Pi guide](docs/raspberry-pi-kiosk.md); a successful command-line webcam test alone does not prove Chromium can enumerate it.
- **Browser works on desktop but not Pi:** confirm a 64-bit OS, current Chromium, local model/WASM files in `dist/`, sufficient power and cooling, and that the static server is reachable before Chromium launches.

## Credits

Built on [Hakrrrm's initial Tech4Good prototype](https://github.com/Hakrrrm/tech4good). [AlbieTan](https://github.com/AlbieTan) developed the later UI, kiosk and two-player versions. Precious Active Ageing Centre and NTU branding appears in the game. See [third-party notices](THIRD_PARTY_NOTICES.md) for model and library attribution.
