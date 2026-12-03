# 👁️ Nigahen
### AI-Powered Public Safety & Intelligent Surveillance

**Har Nazar Mein Hifazat, Har Safar Mein Sukoon.**

*जहाँ निगाहें सजग हों, वहाँ हादसों की गुंजाइश कम हो।*

Nigahen AI is an AI-powered public safety platform that transforms conventional CCTV infrastructure into intelligent, proactive monitoring systems. Using Computer Vision, human pose estimation, multi-person tracking, and Google Gemini, Nigahen identifies potentially unsafe interactions and unusual movement patterns to help security personnel respond more efficiently.

Designed for railway stations, metro stations, airports, bus terminals, shopping malls, educational institutions, and other crowded public spaces.

---

## 🌟 The Vision

Traditional CCTV systems record incidents. Human operators monitor multiple screens and attempt to identify problems manually.

But what if surveillance systems could do more than just watch?

**What if they could understand movement, recognize unusual interactions, and notify security personnel before a situation escalates?**

That's the vision behind Nigahen.

We aim to build an intelligent safety layer that works alongside existing surveillance infrastructure, helping create safer public spaces through proactive monitoring and contextual AI intelligence.

## 🚨 Problem Statement

Public spaces experience continuous human movement and interactions. Identifying potentially unsafe situations such as pickpocketing, harassment, physical altercations, overcrowding, and unusual interactions remains challenging.

Traditional CCTV systems primarily depend on manual monitoring and recorded footage, which can delay the identification of important incidents.

There is a need for an intelligent, scalable, and privacy-conscious system capable of analyzing human movement in real time, identifying potentially concerning patterns, and generating timely alerts for human intervention.

## 💡 Our Solution

Nigahen AI combines Computer Vision with Google Gemini to transform conventional surveillance into intelligent public safety assistance.

The system:

- Detects multiple people in video streams.
- Extracts skeletal body keypoints without facial recognition.
- Tracks individuals across consecutive frames using temporary tracking IDs.
- Analyzes proximity, movement, orientation, and interaction duration.
- Identifies potentially unsafe interaction patterns.
- Generates risk-based alerts.
- Uses Google Gemini to explain detected events and generate incident summaries.
- Provides a centralized dashboard for security personnel.

**Nigahen does not identify individuals or automatically accuse anyone of wrongdoing. Every alert is an indicator that requires human verification.**

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🦴 Skeletal Pose Detection | Extracts human body keypoints for movement analysis. |
| 👥 Multi-Person Tracking | Tracks detected people across video frames. |
| 📍 Interaction Analysis | Evaluates proximity, orientation, and interaction duration. |
| 🕵️ Suspicious Pattern Detection | Flags potentially concerning interaction patterns. |
| ⚠️ Risk Classification | Categorizes events into Watch, Review, and Urgent Review. |
| 🧠 Gemini Intelligence | Generates contextual incident summaries and recommendations. |
| 📊 Operator Dashboard | Displays alerts, camera feeds, and incident history. |
| 🔐 Privacy-First Monitoring | Avoids facial recognition and supports skeleton-only data processing. |

## ⚙️ How It Works

```mermaid
flowchart TD
    A[CCTV / Video Input] --> B[Human Detection]
    B --> C[Pose Estimation]
    C --> D[Multi-Person Tracking]
    D --> E[Interaction Analysis]
    E --> F[Temporal Filtering]
    F --> G[Risk Assessment]
    G --> H[Google Gemini]
    H --> I[Incident Summary]
    I --> J[Operator Dashboard]
    J --> K[Human Verification]
```

### Detection Pipeline

1. **Video Input:** Receives live CCTV feeds or uploaded recordings.
2. **Human Detection:** Detects people using Computer Vision.
3. **Pose Estimation:** Extracts skeletal keypoints using YOLOv8-Pose or MediaPipe.
4. **Person Tracking:** Assigns temporary tracking IDs using ByteTrack.
5. **Interaction Analysis:** Calculates hand-to-hip proximity, interpersonal distance, body orientation, and movement patterns.
6. **Temporal Filtering:** Analyzes interactions across multiple frames to reduce false positives.
7. **Risk Assessment:** Applies configurable rules to classify potentially unsafe situations.
8. **Gemini Analysis:** Generates contextual explanations and suggested review actions.
9. **Alert Generation:** Displays structured alerts on the operator dashboard.
10. **Human Intervention:** Authorized personnel verify alerts and decide appropriate actions.

---

## 🧠 Google Gemini Integration

Google Gemini acts as the contextual intelligence layer of Nigahen AI.

Instead of displaying only technical detection outputs, Gemini converts structured event information into understandable incident reports.

### What Gemini Does

- Generates natural-language incident summaries.
- Explains why an interaction was flagged.
- Interprets structured movement and proximity data.
- Suggests appropriate human-review actions.
- Answers operator questions about detected incidents.
- Converts technical detection results into actionable information.

### Example

**Computer Vision Detection:**

- Two tracked individuals.
- Repeated hand-to-waist proximity.
- Sustained interaction.
- Unusual movement pattern.

**Gemini-Generated Summary:**

> A prolonged interaction involving repeated hand proximity has been detected. This pattern may require verification by security personnel. Review the relevant camera footage before taking further action.

**Important:** Computer Vision and predefined rules perform detection and risk assessment. Gemini provides contextual explanations and recommendations. It does not independently determine criminal intent or make emergency decisions.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Human Detection | YOLO |
| Pose Estimation | YOLOv8-Pose / MediaPipe |
| Person Tracking | ByteTrack |
| Computer Vision | OpenCV |
| Geometry Analysis | Python, NumPy |
| AI Intelligence | Google Gemini API |
| Backend | Python, FastAPI |
| Frontend | React.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL / MongoDB |
| Deployment | Google Cloud Run |
| AI Development | Google AI Studio / Antigravity |

---

## 🏗️ Project Architecture

The platform follows a modular architecture:

```text
Nigahen-AI/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── services/
│
├── backend/
│   ├── api/
│   ├── services/
│   ├── detection/
│   ├── tracking/
│   ├── analysis/
│   └── main.py
│
├── ai-engine/
│   ├── pose-estimation/
│   ├── interaction-analysis/
│   ├── risk-assessment/
│   └── gemini-integration/
│
├── docs/
│
├── .env.example
├── .gitignore
└── README.md
```

*Note: This represents the proposed logical organization. Actual directories may vary depending on implementation.*

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.10+
- Node.js 18+
- npm
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Nigahen-AI.git

cd Nigahen-AI
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

The frontend will typically be available at:

```text
http://localhost:5173
```

Backend API:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

*Setup commands and environment variables should be adjusted to match the final implementation.*

---

## 🌍 Potential Applications

Nigahen is designed to be adaptable across multiple public environments.

| Environment | Potential Use Cases |
|---|---|
| 🚇 Metro Stations | Passenger safety and unusual interactions. |
| 🚆 Railway Stations | Crowd monitoring and incident alerts. |
| ✈️ Airports | Passenger movement and safety monitoring. |
| 🚌 Bus Terminals | Crowd congestion and interaction analysis. |
| 🏬 Shopping Malls | Public safety and physical altercation alerts. |
| 🎓 Educational Institutions | Campus safety monitoring. |
| 🏛️ Public Buildings | Restricted-area and safety monitoring. |
| 🎪 Public Events | Crowd movement and congestion analysis. |

---

## 🔮 Future Scope

- Multi-camera real-time monitoring.
- Advanced crowd-density and congestion analysis.
- Fall detection and medical emergency indicators.
- Unattended object detection.
- Restricted-zone intrusion alerts.
- Multilingual incident reports.
- Operator feedback for improving detection accuracy.
- Edge AI deployment.
- Integration with authorized emergency response systems.

---

## 🔐 Privacy & Responsible AI

Public safety must not come at the cost of individual privacy.

Nigahen AI follows a human-in-the-loop approach:

- No facial recognition.
- No automated identification of individuals.
- Temporary tracking IDs instead of personal identities.
- Skeleton-based processing wherever feasible.
- Configurable video retention policies.
- Human verification before incident escalation.
- AI-generated alerts are indicators, not confirmed incidents.

All deployments must comply with applicable privacy laws, surveillance regulations, and institutional authorization requirements.

---

## 🎯 Expected Impact

Nigahen aims to:

- Improve awareness of potential safety incidents.
- Reduce dependence on continuous manual CCTV monitoring.
- Help security teams prioritize important alerts.
- Support faster human intervention.
- Improve monitoring across crowded public environments.
- Encourage responsible and privacy-conscious AI surveillance.

---

## 🏆 Built For

**GDG Pune – Metro Hackathon 2026**

An AI-powered innovation challenge bringing together developers and builders to create meaningful solutions using Google AI technologies.

**Challenge Theme:** Urban Mobility / Civic and Community Tools

**Core Technologies:** Google Gemini, Google AI Studio, Computer Vision.

---

## 🔗 Project Links

| Resource | Link |
|---|---|
| Live Application | Coming Soon |
| GitHub Repository | Coming Soon |
| Demo Video | Coming Soon |

---

## 👥 Team

**Team Name:** Nigahen

**Team Members:**
https://github.com/mdmahbubreza
https://github.com/kasimlohar
https://github.com/krakos-afk

---

## ❤️ Our Philosophy

*हर राह सुरक्षित हो, हर सफर आसान हो,*

*हर चेहरे पर सुकून हो, हर दिल में विश्वास हो।*

*निगाहें सिर्फ देखने के लिए नहीं,*

*बल्कि अनदेखे खतरों को पहचानने के लिए हों।*

---

<div align="center">

# 👁️ NIGAHEN AI

**We don't just watch the world. We help make it safer.**

*Har Nazar Mein Hifazat, Har Safar Mein Sukoon.*

</div>
