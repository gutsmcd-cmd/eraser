# けしゴム / Eraser

**Offline AI: 208 MB one-time download / オフラインAI：初回のみ 208 MB ダウンロード**

写真の中のいらない物を、なぞって消す。Brush over things in your photos to erase them.

**For your own photos** (or photos you have the right to edit). Please don't use it to remove other people's watermarks or credits.

- Paint over an object, tap 消す / Erase, and it's filled in by AI inpainting that runs on your device.
- AI: LaMa (big-lama, ONNX export by Carve: `Carve/LaMa-ONNX` `lama_fp32.onnx`, 208 MB, 512×512) via onnxruntime-web (WASM). Downloaded once from this site (pinned copy of the Hugging Face file, checked part by part), then works offline. Your photos never leave the device.
- Undo/redo, hold-to-compare with the original, save as JPG or share.
- Japanese by default, 日本語/English toggle. Free, no ads, no login, no analytics.

Model licence: LaMa (advimman/lama) and the Carve ONNX export are Apache-2.0.
App code: MIT.

## Offline AI download / オフラインAIのダウンロード

Tap **Download offline AI** once (Wi-Fi recommended). The model files come from this same site, in small parts that are each checked (SHA-256). If the connection drops it retries by itself and continues where it left off, even after closing the app. When the card says **Ready**, the AI works with no internet, in the browser, the installed app (PWA) and the Android app alike.

「オフラインAIをダウンロード」を一度押すだけ（Wi-Fi推奨）。モデルはこのサイトから小分けで届き、1つずつ検査（SHA-256）します。途中で切れても自動で再試行し、アプリを閉じても続きから再開。「準備完了」と出たら、ブラウザ・ホーム画面アプリ・Androidアプリのどれでもネットなしで使えます。
