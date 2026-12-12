# Xenia Edge Windows (Webcam & Phone Kinect Support)

A Windows-focused fork of [dcwestra/xenia-edge](https://github.com/dcwestra/xenia-edge) (based on [has207/xenia-edge](https://github.com/has207/xenia-edge)) that enables **native Windows webcam and smartphone-as-Kinect support** by loading `onnxruntime.dll` via Win32 (`LoadLibraryW` / `GetProcAddress`) alongside SDL3's Windows Media Foundation camera backend.

Play Xbox 360 Kinect games like **Kinect Adventures!** and **Kinect Sports** natively on Windows 10/11 at full speed using a regular webcam or your phone camera — no physical Kinect sensor, USB adapter, or Linux dual-boot required.

---

## Download

Grab the ready-to-run Windows package from **[Releases](https://github.com/makszablinkov/xenia-edge-windows/releases/latest)**:

- **`xenia-edge-windows-kinect-x86_64.zip`** includes:
  - `xenia_edge.exe` (Windows x64 Release build)
  - `portable.txt` (keeps config, saves, and models inside the folder)
  - `kinect/onnxruntime.dll` (ONNX Runtime 1.22.0 win-x64, MIT)
  - `kinect/pose_detector.onnx` & `kinect/pose_landmarks_detector.onnx` (MediaPipe Pose Landmarker Full, Apache 2.0)

---

## Quick Start (Windows 10 / 11)

1. **Extract** `xenia-edge-windows-kinect-x86_64.zip` to any folder.
2. **Connect a camera** (must be visible to Windows Media Foundation):
   - **Standard USB webcam:** plug it in and you're ready.
   - **Android / iOS phone (recommended — DroidCam):**
     1. Install **DroidCam** (by Dev47Apps) on your phone and **DroidCam Client** on Windows from [droidcam.app](https://droidcam.app).
     2. Connect over Wi-Fi or USB, then enable **Start Virtual Camera** in DroidCam Client (*View → Docks → Controls* or assign a hotkey in *File → Settings → Hotkeys*).
   - **Android phone (built-in Windows 11):** *Settings → Bluetooth & devices → Mobile devices → Use as a connected camera*.
   - *(Note: OBS Virtual Camera registers as DirectShow-only on some setups and may not appear under SDL3's Media Foundation driver.)*
3. **Launch `xenia_edge.exe`** once to generate `xenia-edge.config.toml`, then set the following options in `xenia-edge.config.toml`:
   ```toml
   [GPU]
   gpu = "vulkan"

   [Console]
   allow_nui_initialization = true

   [Kernel]
   allow_avatar_initialization = true
   ```
4. **Test your camera:** Press **`F9`** (*View → Kinect View*) — you should see live video on the right and your tracked silhouette on the left.
5. **Play:** Open your Xbox 360 Kinect game (`Ctrl + O`) and stand ~2–2.5 m back in good lighting so your full body is visible.

---

## Useful Camera Config Options (`xenia-edge.config.toml`)

| Option | Default | Description |
|---|---|---|
| `kinect_webcam` | `""` | Substring of the webcam name if you have multiple cameras (e.g. `"DroidCam"`). |
| `kinect_webcam_fov` | `70` | Camera horizontal FOV in degrees. Increase to `95`–`105` if using an ultrawide (`0.6x`) phone lens. |
| `kinect_webcam_rotation` | `0` | Rotate portrait/sideways cameras (`90`, `180`, `270`) to fit a standing player in smaller rooms. |
| `kinect_mirror` | `false` | Flip left/right if movements feel mirrored. |
| `kinect_webcam_player_height` | `1.7` | Player height in meters for skeleton scaling. |

---

## Tested Games on Windows 11

- **Kinect Adventures!** — 30 FPS (Vulkan), full body tracking, jumping & leaning working.
- **Kinect Sports** — 30 FPS (Vulkan), playable solo and turn-based multiplayer.

*(Currently tracks 1 active skeleton at a time via MediaPipe BlazePose.)*

---

## Credits & License

- Upstream emulator: [has207/xenia-edge](https://github.com/has207/xenia-edge) & [xenia-project/xenia](https://github.com/xenia-project/xenia)
- Kinect & webcam pose-tracking implementation: [dcwestra/xenia-edge](https://github.com/dcwestra/xenia-edge)
- Windows ONNX Runtime loader patch (`src/xenia/kernel/nui/onnx_model.cc`): this fork.
- Released under the BSD license — see [LICENSE](LICENSE).
