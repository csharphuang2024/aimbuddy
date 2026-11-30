# Latency notes (fork)

This fork trades some heat and box stability for a faster picture on a non-rooted phone.
Measured `frame age` (capture timestamp to detection result) is logged once every five seconds:

```
Pipeline: 48.2 detections/s, inference 9.4 ms, frame age 38.1 ms, 3 frames replaced, vulkan
```

## What changed and why

| Change | Where | Effect |
| --- | --- | --- |
| Detection rate cap while warm: 30 → 60, while hot: 15 → 30 | `ThermalGovernor.kt` | At 30 detections/s the waiting time alone averages ~17 ms; lifting it removes most of that while the phone is only warm. The phone gets hotter faster. |
| Capture long edge 1600 → 1280 | `CaptureSession.kt` | Fewer pixels composed and copied per frame, less GPU work and heat; the detector still reads its 256–448 px square from the middle. |
| Camera look interval 30 → 16 ms | `detection_pipeline.cpp` | The camera's own motion is measured on every second frame at 60 Hz, so the aim correction uses a fresher reading. |
| New target drawn after 3 sightings → 2 | `tracker.h` | A new box appears one detection earlier. |
| Tentative box shown at score `birth + 0.40` → `birth + 0.20` | `tracker.cpp` | With the default 50 % confidence, a first-frame detection at 70 % is drawn immediately instead of after confirmation. |

## What was deliberately not done

- **INT8 weights.** The app runs the network through NCNN Vulkan with FP16 storage and arithmetic on the GPU (`ncnn_detector.cpp`). An INT8 model is a CPU path: on a Dimensity 1100 it is not faster than the GPU, and a real INT8 export needs a calibration table built from representative frames. There is no such table in the repository, and a quantised model would have to be redistributed with its own model-store entry. Not worth the risk for no measured gain.
- **Full zero-copy capture.** The capture buffer is already handed to native code as an `AHardwareBuffer`; only the detector's region (at most 448×448, ~0.8 MB) is locked and copied, under a millisecond. Removing that copy entirely means importing the buffer as a Vulkan external image (or GL texture) and writing the preprocessing as a shader — a large, device-driver-dependent change.
- **Frame queue.** The pipeline already has a single-slot latest-frame mailbox (`frame_mailbox.h`): a slow detector drops old frames instead of queueing them, so there is no queue latency to remove.

## The floor on a non-rooted phone

MediaProjection mirrors the display through SurfaceFlinger into an `ImageReader`. A frame exists only after it is composed, so the capture path alone is one to two display frames (16–33 ms at 60 Hz, 8–22 ms at 90/120 Hz), before inference. On a 60 Hz panel, ~35–45 ms frame age is the expected floor; raising the phone's refresh rate and keeping the phone cool are the two things that move it most.

## How to check on the phone

1. Settings → Overlay → **Performance** on: the overlay shows detections/s, inference ms and frame age.
2. Settings → Aim: **Strength 100 %**, **After landing: one correction**, **Switching: quick** give the shortest aim response.
3. Turn on 90/120 Hz for the game in the system display settings if available.
