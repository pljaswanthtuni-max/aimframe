# AIMFRAME — free Android camera coach

AIMFRAME is a lightweight installable web app (PWA). It uses the phone camera and TensorFlow.js COCO-SSD object detection to find common objects and give simple live framing suggestions.

## Run it on Android

Camera access requires a secure website (HTTPS). The easiest free route is GitHub Pages:

1. Extract this ZIP.
2. Create a free GitHub account if you do not have one.
3. Create a new public repository named `aimframe`.
4. Upload **all five files** from this folder to the repository root.
5. In the repository, open **Settings → Pages**.
6. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site. Open the published `https://...github.io/aimframe/` address in Chrome on your Android phone.
8. Tap **Start camera** and allow camera permission.
9. In Chrome, tap ⋮ → **Add to Home screen** (or **Install app**) to add AIMFRAME like an app.

## What works

- Live camera preview and front/rear camera switching.
- Rule-of-thirds, center-cross and clean-view overlays.
- On-device detection of common COCO objects (for example people, cats, dogs, cars, chairs and bottles).
- Basic live guidance based on subject position and apparent size.
- No account, subscription, API key or photo upload is required by this app.

## Important limitations

- The first AI model load needs an internet connection. The browser may cache the app shell, but AI model files are hosted by the TensorFlow.js CDN.
- Object detection is limited to the model's known categories. It does not truly understand every plant, building, landscape or scene. When it detects no known object, it gives general composition advice.
- Suggestions are approximate; they are not professional photographer judgement.
- This is a PWA source project, not a signed APK. Installing it from Chrome adds it to your Android home screen. A native APK would require a separate Android build/signing process.
- Camera access works on HTTPS or localhost, not by opening `index.html` directly from Downloads.

## Privacy

Camera frames are processed in the browser by the AI model. The app code does not send or save photos. The external model libraries are downloaded from jsDelivr when needed.
