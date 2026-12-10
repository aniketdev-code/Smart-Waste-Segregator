# Smart Waste Segregation System (AI & Edge-to-Cloud IoT)

An end-to-end AI waste classification and Edge-to-Cloud IoT monitoring system that classifies waste into 6 categories in real time via a webcam feed and streams virtual bin telemetry to a live dashboard.

## System Architecture
- **Edge Vision Node:** OpenCV + MobileNetV2 (Transfer Learning) for 6-class waste classification (`Organic`, `Plastic`, `Paper`, `Metal`, `Glass`, `E-Waste`) with frame-streak debouncing.
- **Backend & Telemetry Engine:** Python FastAPI with WebSockets for low-latency real-time updates and virtual smart bin fill-level tracking.
- **Frontend Dashboard:** React (Vite) + Tailwind CSS + Recharts.

## Build Roadmap
- [x] Phase 1: Repository architecture & Git workflow setup
- [ ] Phase 2: 6-class MobileNetV2 training & webcam inference pipeline
- [ ] Phase 3: FastAPI WebSocket backend & virtual bin state engine
- [ ] Phase 4: Custom React analytics dashboard & documentation
