# Hi, I'm Bryan Kim

CS & Economics @ **University of Toronto** · Building computer vision pipelines, predictive ML systems, and practical tools for sports.

Most of my work sits at the intersection of **computer vision, sequence modeling, and data tooling** — especially for **badminton**, where I build end-to-end pipelines from raw broadcast video to shot prediction and match analysis tools.

---

### What I Like Building
- **End-to-end ML & CV pipelines** — solving the data bottleneck, not just training models (tracking, pose estimation, homography, and fast human-in-the-loop annotation).
- **Sequence & predictive modeling** — modeling rally dynamics and next-shot prediction with PyTorch.
- **Lightweight tools people actually use** — clean web apps for logging rallies and analyzing matches.

---

### Projects

#### End-to-End Badminton Analytics System
- **[BadmintonEncoder](https://github.com/bryanmkim/BadmintonEncoder)** — 7-stage Python CV/ML pipeline (OpenCV, TrackNetV3, YOLO11 pose, drag-model hit detection, GBT shot suggestions) + keyboard-driven React 19 annotator (~1,100 shots/hr) that turns BWF broadcast YouTube video into structured rally data (98.1% hitter ID, 92% top-3 shot suggestions).
- **[BadmintonShotPredictor](https://github.com/bryanmkim/BadmintonShotPredictor)** — PyTorch transformer-style sequence model that predicts the next badminton shot (type, player, landing coordinates) from rally history, trained directly on data from `BadmintonEncoder`.

#### Applied Tools & Fundamentals
- **[BadmintonPredictionTool](https://github.com/bryanmkim/BadmintonPredictionTool)** — FastAPI + vanilla JS web app (with optional Supabase/PostgreSQL) for logging doubles rallies, tracking serve/receive heatmaps, and reviewing sessions.
- **[Neural-Network-From-Scratch](https://github.com/bryanmkim/Neural-Network-From-Scratch)** — 2-layer neural network for digit classification built from scratch in pure NumPy (ReLU, softmax, cross-entropy, backprop, batch GD).

---

### Core Stack
`Python` · `PyTorch` · `OpenCV` · `scikit-learn` · `YOLO11` · `FastAPI` · `React` · `JavaScript` · `PostgreSQL`

---

### Links
- X: [@im_bryan_kim](https://x.com/im_bryan_kim)
