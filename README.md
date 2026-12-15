# Browser demo

A version of Emotion Voice Assist that runs entirely in the visitor's browser: their webcam, face detection, the three smaller models (custom ResNet, smaller custom ResNet, MobileNetV2) and the browser's own voice. Nothing is installed and no video leaves their computer. ResNet50V2 is left out to keep the download small (about 32 MB in all); this version scores 62.9% on the balanced test sample, against 64.9% for the full four-model app.

## Try it on your computer

Browsers only allow the camera on `https://` pages or `localhost`, so open it through a small local server rather than by double-clicking `index.html`:

```bat
cd web
..\.venv\Scripts\python -m http.server 8000
```

Then open http://localhost:8000 in Chrome or Edge.

## Put it online with GitHub Pages (free)

1. Make a new **public** repository on your GitHub account, for example `emotion-voice-assist-demo`.
2. Upload everything in this `web` folder (`index.html`, `lib/`, `models/`) to the repository's top level. On github.com: **Add file → Upload files**, drag the files and folders in, then **Commit changes**.
3. In the repository: **Settings → Pages → Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`, then **Save**.
4. After a minute or two the page is live at `https://<your-username>.github.io/emotion-voice-assist-demo/`. Put that link on your resume as "Live demo".

## Files

| File | What it is |
|---|---|
| `index.html` | the whole page: layout, camera, face box, models, voice |
| `models/*.onnx` | the three emotion models (same as in `../models/`) |
| `models/tiny_face_detector_*` | the face detector |
| `lib/ort.wasm.min.js`, `lib/ort-wasm-simd-threaded.*` | ONNX Runtime Web 1.31.1 (MIT licence, Microsoft) |
| `lib/face-api.js` | @vladmandic/face-api 1.7.15, with TensorFlow.js (MIT licence, see `lib/LICENSE-face-api.txt`) |

## Notes

- The face box is adjusted (`BOX_SCALE`, `BOX_SHIFT` in `index.html`) so the face crop matches the one the Python app gets from OpenCV; on test photos the boxes match to within a few pixels and the predictions agree.
- The ensemble weights (0.6, 0.1, 0.3) were tuned on the same held-out images as `ensemble.py` uses.
- The models were trained on FER-2013, RAF-DB and CK+, which allow non-commercial research use only: fine for a portfolio demo, not for a product.
