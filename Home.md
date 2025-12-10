# **Welcome to the VINIMI Wiki!**

## **Project Overview**

VINIMI is an AI-powered workplace safety monitoring system that automates compliance checks in construction and industrial environments. It combines computer vision, face recognition, and Vision Language Models (VLM) to identify personnel, verify PPE compliance, answer safety questions, and send real-time alerts.

**Key Capabilities:**

- **Live Monitoring**: Real-time camera feed analysis with instant helmet detection and worker identification
- **Worker Management**: Multi-pose face registration (7+ samples) with embedding aggregation for accurate recognition
- **Vision-Language Q&A**: Upload images or videos and ask safety questions powered by Qwen VLM (e.g., "Who is this?" or "Is everyone wearing helmets?")
- **Violation Tracking**: Automated logging of safety violations with snapshots and SMS alerts
- **Dashboard Analytics**: View worker profiles, violation history, and recent alerts

---

## **System Modules**

| Module | Goal | Technologies |
|--------|------|---------------|
| **Live Detection** | Real-time frame analysis, helmet detection, worker identification | YOLO v8, DeepFace, OpenCV |
| **Worker Registration** | Multi-sample face enrollment with embedding aggregation | DeepFace (VGG-Face), Session Management, MySQL |
| **Face Recognition** | Identify individuals from live feeds or uploaded images | DeepFace Embeddings, Cosine Similarity, Gallery Search |
| **Helmet Detection** | Detect PPE (helmets) and classify safety compliance | YOLOv8 (Pre-trained) |
| **Vision-Language Interface** | Query images/videos with natural language questions | Qwen/Qwen2.5-VL-7B via HuggingFace API |
| **Video Analysis** | Frame sampling, multi-frame voting, annotated output | OpenCV, DeepFace, Majority Voting |
| **Alert System** | Send SMS notifications for safety violations | Twilio SMS Gateway |
| **Backend API** | RESTful service with 25+ endpoints | FastAPI, Python 3.10+ |
| **Frontend Dashboard** | User interface for monitoring, management, and Q&A | React + Vite, TypeScript, Tailwind CSS |
| **Database** | Store workers, embeddings, violations, logs | MySQL 8.x |

---

## **Key Features (v2.0+)**

✅ **Multi-Sample Worker Registration**: Collect 7+ face samples at different poses, automatically aggregate embeddings
✅ **Real-Time Live Monitoring**: 500ms frame capture cycle with YOLO + DeepFace detection
✅ **VLM-Powered Q&A**: Ask questions about images/videos using Qwen Vision Language Model
✅ **Video Analysis**: Intelligent frame sampling with majority voting for accurate person identification
✅ **SMS Alerts**: Instant notifications for helmet violations with cooldown throttling
✅ **Session Management**: Timeout-based registration sessions with auto-cleanup
✅ **Dual Data Persistence**: MySQL database + CSV embedding storage
✅ **Comprehensive Dashboard**: View workers, violations, recent alerts, and analytics
✅ **Mobile-Friendly UI**: Responsive design with real-time updates

---

## **Quick Start**

👉 **[LOCAL_SETUP.md](https://github.com/vinimifall2025-ops/VINIMI/blob/main/LOCAL_SETUP.md)** - Complete setup guide for macOS, Windows, and Linux

👉 **[ARCHITECTURE.md](https://github.com/vinimifall2025-ops/VINIMI/blob/main/ARCHITECTURE.md)** - Detailed system architecture and workflows

👉 **[ARCHITECTURE_DIAGRAMS.md](https://github.com/vinimifall2025-ops/VINIMI/blob/main/ARCHITECTURE_DIAGRAMS.md)** - 25+ Mermaid diagrams (flows, sequences, API endpoints)

---

## **Technology Stack**

**Frontend**: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui
**Backend**: FastAPI, Python 3.10+, Uvicorn
## **Technology Stack**

**Frontend**: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui
**Backend**: FastAPI, Python 3.10+, Uvicorn
**AI/ML**: YOLO v8, DeepFace, Qwen VLM (HuggingFace), OpenCV
**Database**: MySQL 8.x
**External**: Twilio (SMS), HuggingFace API (VLM)

---

## **Deep Dive Documentation**

📖 **[The VINIMI: Purpose and Implementation](./The-VINIMI-:-Purpose-and-Implementation.md)** - Comprehensive guide covering project purpose, technical architecture, core components, feature implementations, database schema, API endpoints, real-world workflows, security, and future roadmap
