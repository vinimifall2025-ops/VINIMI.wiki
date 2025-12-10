# **VINIMI: Purpose and Implementation**

## **Executive Summary**

**VINIMI** (Visual Intelligence for Occupational Safety) is an AI-powered workplace safety monitoring system designed to automate safety compliance checks in construction, industrial, and manufacturing environments. By combining computer vision, deep learning, and Vision Language Models (VLM), VINIMI enables real-time detection of safety violations, automatic worker identification, and intelligent incident response.

The system eliminates manual safety inspections, reduces compliance violations, and provides data-driven insights for workplace safety management.

---

## **Project Purpose**

### **Problem Statement**

Construction and industrial sites face critical safety challenges:
- **Manual Inspection Overhead**: Safety officers must conduct time-consuming manual inspections, increasing labor costs
- **Human Error**: Inconsistent monitoring leads to missed violations and compliance failures
- **Delayed Response**: Without real-time monitoring, safety violations go unnoticed until injuries occur
- **Limited Accountability**: Difficult to track recurring violators or identify systemic safety issues
- **Compliance Audits**: Regulatory requirements demand detailed violation records and incident documentation

### **Solution: VINIMI**

VINIMI provides:
- ✅ **Real-Time Monitoring**: Continuous camera-based surveillance with instant violation detection
- ✅ **Automatic Worker Identification**: Facial recognition to identify personnel without manual input
- ✅ **PPE Compliance**: Real-time helmet detection and safety gear validation
- ✅ **Intelligent Alerting**: SMS notifications to supervisors and workers upon violations
- ✅ **Data Analytics**: Historical violation tracking, worker profiles, and compliance dashboards
- ✅ **Vision-Language Q&A**: Ask questions about safety in images/videos (e.g., "Who is this worker?" "Are all workers wearing helmets?")
- ✅ **Regulatory Compliance**: Automated logging for audits and incident investigations

### **Target Users**

- **Safety Managers**: Monitor site compliance, investigate violations, manage worker safety records
- **Construction Supervisors**: Real-time alerts for immediate corrective action
- **Compliance Officers**: Generate audit reports and violation histories
- **Workers**: Receive SMS alerts for self-correction and safety reminders
- **Executives**: Dashboard analytics for site-wide safety metrics and trend analysis

---

## **Technical Architecture**

### **System Overview (5 Layers)**

```
┌─────────────────────────────────────────────────────┐
│         Frontend Layer (React + TypeScript)         │
│  Dashboard | Live Monitoring | Ask VLM | Alerts    │
├─────────────────────────────────────────────────────┤
│          Backend API Layer (FastAPI)                │
│  25+ RESTful Endpoints | Session Management        │
├─────────────────────────────────────────────────────┤
│        AI/ML Services Layer                         │
│ YOLO v8 | DeepFace | Qwen VLM | OpenCV | Video    │
├─────────────────────────────────────────────────────┤
│         Data Layer (MySQL + CSV)                    │
│  Workers | Embeddings | Violations | Logs          │
├─────────────────────────────────────────────────────┤
│    Storage & External Services                      │
│  File System | Twilio SMS | HuggingFace API        │
└─────────────────────────────────────────────────────┘
```

### **Core Components**

#### **1. Live Detection Engine**
- **Technology**: YOLO v8 (helmet detection) + DeepFace (face recognition)
- **Purpose**: Analyze camera frames in real-time (500ms cycles)
- **Workflow**:
  1. Capture video frame from camera/stream
  2. Run YOLO inference to detect helmets
  3. Extract face regions using Haar Cascade
  4. Compute face embeddings (DeepFace/VGG-Face)
  5. Search embedding gallery (cosine similarity)
  6. Match worker or mark as "unknown"
  7. Log violation if no helmet detected
  8. Send SMS alert to supervisor

#### **2. Worker Registration System**
- **Technology**: Session management, DeepFace embeddings, MySQL + CSV persistence
- **Purpose**: Enroll new workers with multi-pose face samples
- **Workflow**:
  1. Supervisor initiates registration session (UUID-based, 120s timeout)
  2. System prompts for 7+ face samples at different poses (front, left, right, up, down)
  3. Per-sample: detect face → extract embedding → store in session
  4. On completion: aggregate embeddings (mean) → save to MySQL → export to CSV
  5. Reload embedding gallery in memory for live detection

#### **3. Vision-Language Interface (Qwen VLM)**
- **Technology**: Qwen/Qwen2.5-VL-7B-Instruct via HuggingFace API
- **Purpose**: Answer natural language questions about images/videos
- **Workflow**:
  1. User uploads image or video + asks question (e.g., "Is this person wearing a helmet?")
  2. Resize image to 512px max for optimization
  3. Run YOLO + DeepFace for detector facts (workers detected, helmets found, unknown faces)
  4. Encode image to base64 + serialize detector facts as JSON
  5. Call Qwen VLM API with structured prompt including detector facts
  6. VLM analyzes image with detector context + answers question
  7. Return worker info, helmet status, VLM reasoning, and snapshot

#### **4. Video Analysis Module**
- **Technology**: Frame sampling, majority voting, OpenCV
- **Purpose**: Analyze video files for worker identification and compliance
- **Workflow**:
  1. Load video file, sample N frames at regular intervals (default: 10 frames)
  2. Per-frame: detect faces → extract embeddings → search gallery → detect helmet
  3. Compile segments array with per-frame results
  4. Perform majority voting on worker names to identify primary worker
  5. Extract representative frame (first confident match)
  6. Generate annotated video output with worker name + helmet status
  7. Return: {segments, majority_worker, representative_frame, video_url}

#### **5. Alert & Notification System**
- **Technology**: Twilio SMS, Cooldown throttling, Event logging
- **Purpose**: Send real-time notifications for safety violations
- **Workflow**:
  1. Violation detected (no helmet, unknown worker)
  2. Check cooldown timer (prevent SMS spam to same worker)
  3. Send SMS to supervisor: "Violation alert: [Worker] at [Time] - No helmet detected"
  4. Log violation to MySQL with snapshot + timestamp
  5. Update worker violation count in dashboard
  6. Send follow-up reminder SMS to worker if enabled

---

## **Technology Stack**

| Layer | Component | Technology |
|-------|-----------|------------|
| **Frontend** | UI Framework | React 18, TypeScript, Vite |
| **Frontend** | Styling | Tailwind CSS, shadcn/ui |
| **Frontend** | State Management | React Hooks, Context API |
| **Backend** | API Framework | FastAPI, Uvicorn, Python 3.10+ |
| **Backend** | Validation | Pydantic |
| **AI/ML** | Helmet Detection | YOLO v8 (YOLOv8n.pt) |
| **AI/ML** | Face Detection | Haar Cascade Classifier |
| **AI/ML** | Face Recognition | DeepFace (VGG-Face embeddings) |
| **AI/ML** | Vision-Language Model | Qwen/Qwen2.5-VL-7B-Instruct (HuggingFace) |
| **AI/ML** | Image Processing | OpenCV (cv2) |
| **AI/ML** | Video Processing | OpenCV, frame sampling, majority voting |
| **Database** | Primary DB | MySQL 8.x |
| **Database** | Embeddings Cache | CSV (pandas) |
| **Storage** | Media Files | File system (images, videos, logs) |
| **External** | SMS Gateway | Twilio API |
| **External** | ML Model Hosting | HuggingFace (Qwen VLM router) |
| **DevOps** | Version Control | Git, GitHub |
| **DevOps** | Logging | JSON rolling logs |

---

## **Key Features & Implementation**

### **Feature 1: Real-Time Live Monitoring**

**Implementation Details:**
```
Frame Input (Camera/Stream)
        ↓
   YOLO Inference (Helmet Detection)
        ↓
   Haar Cascade (Face Detection)
        ↓
   DeepFace Embedding Extraction
        ↓
   Cosine Similarity Gallery Search
        ↓
   Worker Identification
        ↓
   Violation Check (Helmet Present?)
        ↓
   SMS Alert (if violation) + Logging
```

**Configuration:**
- Frame capture cycle: 500ms
- YOLO confidence threshold: 0.5
- Face embedding similarity threshold: 0.6
- Helmet detection model: YOLOv8n (nano for speed)
- Gallery search method: Cosine similarity (normalized)

---

### **Feature 2: Multi-Sample Worker Registration**

**Implementation Details:**
```
Register Start → Create Session (UUID)
        ↓
Capture Sample 1 → Face Detection → Embedding Extraction
        ↓
Capture Sample 2 → Face Detection → Embedding Extraction
        ...
Capture Sample 7 → Face Detection → Embedding Extraction
        ↓
Aggregate Embeddings (Mean)
        ↓
Save to MySQL (workers table) + CSV (embeddings_with_vectors.csv)
        ↓
Reload Gallery in Memory
        ↓
Registration Complete
```

**Session Management:**
- Session timeout: 120 seconds (auto-cleanup)
- Target samples: 7 (configurable)
- Embeddings aggregation: Mean pooling
- Persistence: Dual (MySQL + CSV)

---

### **Feature 3: Vision-Language Q&A (Qwen VLM)**

**Implementation Details:**
```
User Uploads Image/Video + Question
        ↓
Image Preprocessing (Resize to 512px max)
        ↓
YOLO + DeepFace Analysis (Detector Facts)
        ↓
Structure Prompt with Detector Facts:
   "Image contains: 3 workers, 2 with helmets, 1 unknown face"
        ↓
Call Qwen VLM API via HuggingFace Router
        ↓
VLM Reasoning + Answer
        ↓
Return: {worker_info, helmet_status, vlm_reasoning, snapshot}
```

**Detector Facts Injection:**
- Number of workers detected
- Helmet/no-helmet breakdown
- Unknown faces count
- Confidence scores

---

### **Feature 4: Video Analysis with Majority Voting**

**Implementation Details:**
```
Load Video File
        ↓
Sample N Frames (Default: 10 frames at regular intervals)
        ↓
For Each Frame:
  - Haar Cascade Face Detection
  - DeepFace Embedding Extraction
  - Gallery Search (Cosine Similarity)
  - YOLO Helmet Detection
  - Compile Segment Result
        ↓
Majority Voting on Worker Names
        ↓
Extract Representative Frame (First High-Confidence Match)
        ↓
Generate Annotated Video Output
        ↓
Return: {segments, majority_worker, representative_frame, video_url}
```

**Voting Logic:**
- Per-frame worker identification
- Count matches per worker name
- Winner = worker with most matches
- Prevents outliers from affecting identification

---

### **Feature 5: SMS Alerting System**

**Implementation Details:**
```
Violation Detected (No Helmet)
        ↓
Extract Worker Info + Timestamp
        ↓
Check Cooldown Timer (e.g., 5 min between SMS to same worker)
        ↓
If Cooldown Expired:
  - Format SMS: "⚠️ Safety Alert: [Worker Name] no helmet detected at [Time]"
  - Send via Twilio
  - Log Alert to MySQL
        ↓
Update Worker Violation Count + Last Alert Timestamp
        ↓
SMS Sent Successfully
```

**Cooldown Strategy:**
- Default: 5-minute cooldown between alerts to same worker
- Prevents SMS spam while maintaining awareness
- Configurable per deployment

---

## **Database Schema**

### **Key Tables:**

1. **`workers`** - Worker profiles, embeddings metadata
2. **`embeddings`** - Face embedding vectors (foreign key to workers)
3. **`violations`** - Logged safety violations with snapshots
4. **`alerts`** - SMS alerts sent (timestamp, recipient, status)
5. **`logs`** - System event logs (JSON format)
6. **`sessions`** - Registration session metadata (in-memory + MySQL backup)
7. **`manager_profiles`** - Manager/supervisor accounts
8. **`companies`** - Company/site information

### **Embedding Storage:**

```csv
worker_id,name,embedding_vector,created_at
1,John Doe,"[0.123, 0.456, ..., 0.789]",2025-12-10
2,Jane Smith,"[0.234, 0.567, ..., 0.890]",2025-12-10
```

---

## **API Endpoints Overview (25+ Routes)**

### **Authentication (4 routes)**
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/manager/signup` - Manager registration
- `POST /api/manager/login` - Manager login

### **Worker Management (5 routes)**
- `GET /api/workers` - List all workers
- `GET /api/workers/{id}` - Get worker details
- `GET /api/workers/{id}/media` - Get worker photos
- `GET /api/workers/{id}/violations` - Get worker violation history
- `GET /api/manager/profile/{id}` - Get manager profile

### **Multi-Sample Registration (3 routes) [NEW v2.0+]**
- `POST /api/workers/register/start` - Create registration session
- `POST /api/workers/register/capture` - Add face sample
- `POST /api/workers/register/complete` - Finalize worker enrollment

### **Live Detection (2 routes)**
- `POST /api/detect/frame` - Analyze single frame
- `POST /api/detect/live` - Live stream frame analysis

### **Vision-Language Q&A (1 route) [NEW v2.0+]**
- `POST /api/ask-vlm` - Ask question about image/video

### **Alerts (2 routes)**
- `GET /api/alerts/recent` - Get recent alerts
- `POST /api/alerts/test` - Send test SMS alert

### **Violations (1 route)**
- `GET /api/violations` - List violations with filters

### **Logs (5 routes)**
- `GET /api/logs` - List system logs
- `GET /api/logs/tail` - Tail logs (last N lines)
- `GET /api/logs/today` - Get today's logs
- `GET /api/logs/pdf` - Generate PDF report
- `GET /api/logs/download` - Download log file

### **Health Check (1 route)**
- `GET /health` - API health status

---

## **Implementation Workflow: Complete Example**

### **Scenario: Morning Safety Check**

1. **Worker Arrives at Site**
   - Camera captures frame of worker walking through entrance
   - YOLO detects helmet: ✅ (present)
   - Haar Cascade detects face
   - DeepFace extracts embedding (512-dim vector)
   - Gallery search finds match: "John Doe" (similarity: 0.92)
   - Result logged to `violations` table with "OK" status

2. **Mid-Day Violation**
   - Worker removes helmet in danger zone
   - Camera captures frame
   - YOLO detects helmet: ❌ (not present)
   - DeepFace identifies: "Jane Smith"
   - Violation detected!
   - SMS alert sent: "⚠️ Jane Smith - No helmet detected at 11:45 AM"
   - Violation logged with snapshot
   - Dashboard updated in real-time

3. **Supervisor Reviews**
   - Checks dashboard → Violations tab
   - Clicks Jane Smith's violation
   - Views snapshot + timestamp
   - Navigates to worker profile → violation history
   - Generates PDF report for compliance audit

4. **Manager Q&A Analysis**
   - Manager uploads video from entrance camera
   - Asks VLM: "How many workers are in this video? Are they all wearing helmets?"
   - System analyzes 10 frames, detects 3 workers, 2 with helmets
   - Qwen VLM returns: "3 workers detected. 2 are wearing helmets, 1 is not compliant."
   - Manager can drill down per-frame for details

---

## **Configuration & Environment Variables**

```bash
# API Configuration
API_HOST=0.0.0.0
API_PORT=8001
API_RELOAD=true

# Database
DB_HOST=localhost
DB_USER=vinimi_user
DB_PASSWORD=secure_password
DB_NAME=vinimi_db

# AI/ML Models
YOLO_MODEL_PATH=./best.pt
YOLO_CONFIDENCE=0.5
FACE_SIMILARITY_THRESHOLD=0.6

# VLM Configuration (NEW v2.0+)
VLM_BASE=https://api-inference.huggingface.co/models/
VLM_MODEL=Qwen/Qwen2.5-VL-7B-Instruct
VLM_API_KEY=hf_xxxxxxxxxxxxx
VLM_TIMEOUT=120
VLM_ENABLED=true

# Registration Session Config (NEW v2.0+)
REG_TARGET_SAMPLES=7
REG_SESSION_TIMEOUT=120

# Twilio SMS
TWILIO_ACCOUNT_SID=xxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

# Alert Configuration
ALERT_COOLDOWN_SECONDS=300
ALERT_ENABLED=true

# Storage Paths
STORAGE_PATH=./worker_images
LOGS_PATH=./logs
EMBEDDINGS_CSV_PATH=./embeddings_with_vectors.csv
```

---

## **Performance & Scalability**

### **Current Performance**
- **Frame Processing**: ~200ms per frame (YOLO + DeepFace)
- **Live Monitoring Latency**: 500ms (2 FPS)
- **VLM Response Time**: 10-30 seconds (Qwen model)
- **Video Analysis**: 5-10 seconds per 100-frame video
- **Gallery Search**: <50ms (cosine similarity)

### **Scalability Roadmap**
1. **Phase 1**: Single camera, 25+ workers (Current)
2. **Phase 2**: Multi-camera support (10+ streams), 100+ workers
3. **Phase 3**: Edge deployment (GPU on-site), 1000+ workers
4. **Phase 4**: Federated learning for model updates

---

## **Security Considerations**

- ✅ **Face Data Privacy**: Embeddings stored (not original images unless violation logged)
- ✅ **Database Encryption**: MySQL over SSL/TLS
- ✅ **API Authentication**: JWT tokens for user sessions
- ✅ **SMS Secure**: Twilio handles encryption
- ✅ **GDPR Compliance**: Violation images auto-delete after retention period
- ✅ **Access Control**: Role-based (worker, supervisor, manager)

---

## **Future Enhancements**

1. **Multi-Camera Orchestration**: Coordinate alerts across multiple sites
2. **Advanced Analytics**: Predictive violation risk scoring
3. **Mobile App**: Worker notifications + compliance tracking
4. **Edge Deployment**: On-site GPU for real-time processing
5. **Custom VLM Fine-tuning**: Train Qwen on site-specific safety rules
6. **Behavior Pattern Recognition**: Detect unusual worker patterns
7. **Real-Time Dashboard**: WebSocket updates instead of polling
8. **Integration with HRIS**: Auto-sync worker roster from HR systems

---

## **Getting Started**

👉 **Setup Instructions**: [LOCAL_SETUP.md](./Instructions-for-Local-Setup.md)

👉 **Architecture Deep Dive**: See [ARCHITECTURE.md](../ARCHITECTURE.md)

👉 **Workflow Diagrams**: See [ARCHITECTURE_DIAGRAMS.md](../ARCHITECTURE_DIAGRAMS.md)
