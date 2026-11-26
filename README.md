# SafeSight

**Hybrid Edge AI Architecture for Autonomous Real-Time Threat Surveillance and Forensic Video Ledgering**

SafeSight is an open-source, self-hostable computer vision surveillance framework designed for resilient local-first threat detection, tamper-evident forensic video logging, and real-time alerting without relying on proprietary cloud pipelines.

## Key Features
- **Resilient Stream Capture (`ResilientCapture`):** Handles camera drops and frame buffering reliably for continuous edge operation.
- **Real-Time Threat & Face Detection:** Powered by YOLOv8 and OpenCV with configurable detection thresholds and frame quality (Laplacian sharpness) filtering.
- **Forensic Video Ledgering:** Logs detection metadata, timestamps, and evidence clips locally using SQLite for auditability.
- **Instant Alerting:** Sends real-time threat notifications and snapshots via Telegram bot integration.
- **Interactive Dashboard:** Built with Streamlit for live stream monitoring, configuration controls, and incident playback.

## Tech Stack
- **Language:** Python 3.10+
- **Computer Vision & AI:** YOLOv8 (`ultralytics`), OpenCV (`cv2`)
- **Frontend Dashboard:** Streamlit
- **Database & Logging:** SQLite
- **Alerting:** Telegram Bot API

## Quickstart

### 1. Clone the repository
```bash
git clone [https://github.com/ashishssv6/SafeSight.git](https://github.com/ashishssv6/SafeSight.git)
cd SafeSight
