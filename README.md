# Task 4: Object Detection and Tracking

Real-time object detection using **YOLOv8** and multi-object tracking using **SORT** (Simple Online and Realtime Tracking).

---

## Files

| File | Description |
|------|-------------|
| `main.py` | Main script — runs detection + tracking |
| `sort.py` | SORT tracker (Kalman filter + Hungarian algorithm) |
| `requirements.txt` | Python dependencies |

---

## Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. (Optional) GPU support — install PyTorch with CUDA first
#    https://pytorch.org/get-started/locally/
```

YOLOv8 weights (`yolov8n.pt`) are downloaded automatically on first run.

---

## Usage

### Webcam (default)
```bash
python main.py
```

### Video file
```bash
python main.py --source path/to/video.mp4
```

### Save output video
```bash
python main.py --source path/to/video.mp4 --save output.mp4
```

### All options
```bash
python main.py --source 0 --model yolov8n.pt --conf 0.4 --iou 0.5 --save output.mp4
```

| Argument | Default | Description |
|----------|---------|-------------|
| `--source` | `0` | `0` = webcam, or path to video file |
| `--model` | `yolov8n.pt` | YOLOv8 model size: `n`, `s`, `m`, `l`, `x` |
| `--conf` | `0.4` | Detection confidence threshold |
| `--iou` | `0.5` | NMS IoU threshold |
| `--save` | `None` | Path to save output video |

Press **q** to quit the live window.

---

## How It Works

1. **Video input** — OpenCV reads frames from webcam or file
2. **Detection** — YOLOv8 detects objects in each frame and returns bounding boxes + class labels
3. **Tracking** — SORT matches detections across frames using a Kalman filter (motion prediction) and the Hungarian algorithm (optimal assignment by IoU)
4. **Visualization** — Bounding boxes are drawn with unique colors and persistent track IDs per object

---

## Model Options

| Model | Speed | Accuracy |
|-------|-------|----------|
| `yolov8n.pt` | Fastest | Lower |
| `yolov8s.pt` | Fast | Medium |
| `yolov8m.pt` | Medium | Good |
| `yolov8l.pt` | Slow | High |
| `yolov8x.pt` | Slowest | Highest |

Start with `yolov8n.pt` for real-time webcam performance.

