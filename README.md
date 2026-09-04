# Liveness Detection in Video Call

A browser-based video conferencing app that adds **face liveness detection** and **continuous identity verification** on top of a standard video call, to help prevent spoofing (photos, pre-recorded video, deepfakes) and impersonation during a call. Built as a single self-contained `index.html` file using [ZegoCloud UIKit](https://www.zegocloud.com/) for the video call layer, TensorFlow.js/BlazeFace for liveness checks, and face-api.js for face recognition.

## ✨ Features

- **Video calling** – Multi-user video conference rooms powered by ZegoCloud's `ZegoUIKitPrebuilt`, with camera/mic toggle, screen sharing, in-call chat, and shareable room links.
- **Face capture on login** – Before joining a call, the user's face is captured via webcam and stored as a reference embedding.
- **Liveness detection** – While in the call, an `EnhancedLivenessDetector` periodically analyzes the video feed using multiple heuristic checks:
  - Motion (head movement over time)
  - Brightness variance
  - Texture/edge analysis
  - Eye blinking (via darkness variance in the eye region)
  - Depth consistency (bounding-box variance)
  - Head pose (yaw/pitch drift)
  
  Each check is weighted into an overall confidence score shown live to the user. Repeated failures trigger a "kick" from the call.
- **Continuous identity verification** – A `FaceVerificationManager` re-compares the live face against the reference face descriptor (using face-api.js and Euclidean distance) every few seconds, with a grace period after joining, smoothing/averaging of scores, and configurable match/warning/mismatch thresholds. Repeated mismatches trigger a kick for "identity mismatch."
- **Device fingerprinting & violation tracking** – A `DeviceFingerprint` utility generates a semi-unique device ID (canvas, WebGL, audio context, screen, timezone, etc.) via SHA-256 hashing. A `ViolationTracker` records violations per device in `localStorage` and automatically applies a permanent ban after repeated offenses (default: 3).
- **Kick / ban overlays** – Users who fail liveness or identity checks see a "Removed from Call" or "Permanently Banned" screen depending on their violation history.
- **Admin panel** – A hidden admin login (bottom-left icon) unlocks a control panel to:
  - View ban/violation statistics
  - See and manage banned/flagged devices
  - Unban users, reset violation counts, or convert a permanent ban to a 24-hour temporary ban
  - Inspect raw violation data and manually ban a device
  - Session-based admin auth (SHA-256 hashed password, stored in `sessionStorage`)

## 🛠️ Tech Stack

| Layer | Library / API |
|---|---|
| Video calling | [ZegoCloud UIKit Prebuilt](https://www.zegocloud.com/) |
| Liveness detection | [TensorFlow.js](https://www.tensorflow.org/js) + [BlazeFace](https://github.com/tensorflow/tfjs-models/tree/master/blazeface) |
| Face recognition / verification | [face-api.js](https://github.com/vladmandic/face-api) |
| Device fingerprinting | Canvas, WebGL, Web Audio, `crypto.subtle` (SHA-256) |
| Persistence | Browser `localStorage` / `sessionStorage` |
| Frontend | Plain HTML, CSS, and vanilla JavaScript (no build step) |

## 📁 Project Structure

```
liveness-detection-in-video-call/
└── video call/
    └── index.html   # The entire application (markup, styles, and logic)
```

## 🚀 Getting Started

### Prerequisites

- A modern browser with webcam access (Chrome/Edge recommended for full WebGL/media API support)
- A [ZegoCloud](https://www.zegocloud.com/) account with an App ID and Server Secret (for production use — see [Configuration](#-configuration))
- A local or remote HTTPS server (browsers block camera access on plain `http://` for non-localhost origins)

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/huzaifa1183/liveness-detection-in-video-call.git
   cd "liveness-detection-in-video-call/video call"
   ```
2. Serve the file with any static server, for example:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8000
   ```
3. Open the served URL (e.g. `http://localhost:8000`) in your browser.
4. Enter a name (or use "Continue with Google," which currently just generates a placeholder name), complete the face-capture step, and you'll be dropped into the video call.

### Usage flow

1. **Login** – Enter your name or click "Continue with Google."
2. **Face capture** – Grant camera permission; the app detects and stores your face as a reference.
3. **In-call monitoring** – Liveness and identity indicators appear in the top-right corner and update live.
4. **Violations** – If liveness confidence or identity match drops too low too many times, you're removed from the call. Repeated removals across sessions escalate to a permanent ban for that device.
5. **Admin** – Click the small link/icon to log in as admin and manage bans/violations from the control panel.

## ⚙️ Configuration

The ZegoCloud `appID` and `serverSecret` are currently hardcoded in `initializeVideoCall()` inside `index.html`, and `ZegoUIKitPrebuilt.generateKitTokenForTest(...)` is used, which is intended **only for testing/development**, not production.

To use this in production:

1. Sign up at [ZegoCloud](https://www.zegocloud.com/) and create a project to get your own `appID` / `serverSecret`.
2. Replace the test token generation with a server-side token generation flow, as recommended in the [ZegoCloud docs](https://www.zegocloud.com/docs), so the secret is never exposed client-side.
3. Move any other secrets (e.g. the admin password hash) out of client-side code and into a backend.

Key tunables in the code you may want to adjust:

- `EnhancedLivenessDetector`: `maxFailures`, `confidenceThreshold`, per-check weights
- `FaceVerificationManager`: `similarityThreshold`, `warningThreshold`, `strongMatchThreshold`, `maxMismatches`, `gracePeriod`
- `ViolationTracker`: `maxViolations` (violations before a permanent ban)

## ⚠️ Known Limitations / Security Notes

This project is a client-side proof of concept, so a few things are worth knowing before using it beyond a demo:

- **All security logic runs in the browser.** Liveness detection, identity verification, violation tracking, and ban enforcement all happen client-side and can be bypassed by a motivated user (e.g. via dev tools or `localStorage` edits).
- **Bans and violations are stored in `localStorage`,** so they're scoped to a single browser/device and are trivially cleared by the end user.
- **The admin password is a hardcoded SHA-256 hash in the client bundle,** which is not secure for real deployments — anyone can view source and brute-force or replace it.
- **The ZegoCloud test token generator is used**, which is meant for development only and should be replaced with server-side token issuance for production.
- Liveness checks are heuristic (motion/brightness/texture/blink/depth/pose) rather than based on a dedicated anti-spoofing model, so accuracy will vary by lighting, camera quality, and user behavior.

For a production-grade system, move violation tracking, banning, and admin authentication to a backend/database, and issue ZegoCloud tokens server-side.

## 🤝 Contributing

Issues and pull requests are welcome. If you plan a larger change (e.g. moving to a backend, swapping video providers, or replacing the liveness heuristics with a trained model), consider opening an issue first to discuss the approach.

## 📄 License

No license file is currently included in this repository. Add a `LICENSE` file (e.g. MIT) if you intend for others to reuse this code.
