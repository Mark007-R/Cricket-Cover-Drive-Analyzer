# Cricket-Cover-Drive-Analyzer

## What this does (Base)
- Processes a full cricket video frame-by-frame using MediaPipe pose.
- Annotates each frame with skeleton and live biomechanical metrics:
  - Front elbow angle (shoulder-elbow-wrist)
  - Spine lean (mid-shoulder vs vertical)
  - Head-over-front-knee vertical projection (normalized)
  - Front foot direction (heel -> foot_index angle)
- Shows short feedback cues on frame when thresholds are breached.
- Outputs:
  - `output/annotated_video.mp4`
  - `output/evaluation.json` (final 1–10 scores + comments per category)

## Requirements
- Python 3.9 - 3.12 (mediapipe 0.10.x has no wheels for newer versions)
- Dependencies are listed in `Cricket_CD_Analysis/requirements.txt`. mediapipe is pinned below 0.10.30 because later versions removed the `mp.solutions` API used here.
- `pytubefix` is only needed when you pass a YouTube URL.

```bash
git clone https://github.com/Mark007-R/Cricket-Cover-Drive-Analyzer.git
cd Cricket-Cover-Drive-Analyzer/Cricket_CD_Analysis
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Run
Run from inside `Cricket_CD_Analysis/` (outputs are written to `./output`).

Local file:
```bash
python cover_drive_analysis_realtime.py --input path/to/video.mp4
```

YouTube:
```bash
python cover_drive_analysis_realtime.py --input "https://youtube.com/shorts/..."
```

Quick test (first 500 frames):
```bash
python cover_drive_analysis_realtime.py -i input.mp4 --max-frames 500
```

Optional flags:
- `--show` : display annotated frames live (press `q` to quit)
- `--fps 15` : set target output FPS

## Output
- `output/annotated_video.mp4` — annotated with skeleton and metrics
- `output/evaluation.json` — JSON containing scores and comments for:
  - Footwork, Head Position, Swing Control, Balance, Follow-through

## Notes & Assumptions
- Uses MediaPipe Pose landmarks. Missing/occluded landmarks are handled gracefully.
- Heuristics are simple and rule-based (not ML). Thresholds can be tuned in code.
- Front side detection is heuristic-based (head vs knee vertical distance). May be wrong in some frames.
- No bat tracking or contact detection in base. See BONUS ideas for enhancements.
- Performance: real-time depends on hardware and video size. Lower resolution -> faster processing.

## Limitations
- Scoring is heuristic and coarse; for production replace with domain-calibrated thresholds or labeled data.
- Foot direction uses heel->foot_index — accuracy depends on visible foot landmarks.
- MediaPipe may fail for extreme occlusion / motion blur frames.

## Extending (suggestions)
- Implement phase segmentation using velocities (bonus).
- Add wrist-velocity detection for contact moment auto-detection.
- Export plots (angle vs time) as PNGs and embed in `output/`.

## Webcam helper scripts
The repository root also holds small MediaPipe demos that read from a webcam (stop them with Ctrl+C in the terminal). They use the same dependencies.

| Script | What it does |
|---|---|
| `PoseEstimator.py` | Full-body pose landmarks |
| `HandTracker.py` | Hand landmarks |
| `FaceDetection.py` | Face bounding boxes |
| `FaceWithHandTracker.py` | Face mesh and hands together |

Some scripts open camera index `1`; change `cv2.VideoCapture(1)` to `0` if you only have one camera.

## Repository layout
```
Cricket_CD_Analysis/
  cover_drive_analysis_realtime.py   # main analyzer
  requirements.txt
  output/evaluation.json             # sample evaluation output
PoseEstimator.py, HandTracker.py, FaceDetection.py, FaceWithHandTracker.py
```
