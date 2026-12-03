<!-- Header artwork: charcoal-inspired eye illustration -->
<p align="center">
  <img src="assets/nigahen-eyes.svg" alt="Nigahen — a pair of watchful eyes" width="100%" />
</p>

<h1 align="center">Nigahen</h1>

<p align="center">
  <strong>AI-powered public safety and intelligent surveillance</strong><br/>
  <em>Har Nazar Mein Hifazat, Har Safar Mein Sukoon.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Computer%20Vision-Pose%20%26%20Tracking-202124?style=flat-square" alt="Computer Vision" />
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=flat-square" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square" alt="React" />
  <img src="https://img.shields.io/badge/Focus-Public%20Safety-6D597A?style=flat-square" alt="Public Safety" />
</p>

**Nigahen** is a public-safety platform concept that adds an intelligent analysis layer to conventional CCTV infrastructure. It combines computer vision, human-pose estimation, multi-person tracking, interaction analysis, and Google Gemini to help security teams notice potentially unsafe situations and review them sooner.

Designed for busy environments such as metro and railway stations, airports, bus terminals, shopping malls, educational institutions, and other shared public spaces.

> *जहाँ निगाहें सजग हों, वहाँ हादसों की गुंजाइश कम हो।*

---

## 👁️ The idea

Traditional CCTV systems record what happens. Operators must watch multiple feeds and identify important events manually, which can make timely detection difficult in crowded environments.

Nigahen explores a more proactive approach: analyze movement and interactions over time, surface patterns that may need attention, and give security personnel useful context for human review.

## 🚨 The problem

Public spaces involve constant movement and interaction. Potentially unsafe situations—including harassment, pickpocketing, physical altercations, overcrowding, and unusual interactions—can be difficult to identify through manual monitoring alone.

A useful safety system should be able to:

- Analyze human movement across video frames.
- Identify interaction patterns that may warrant attention.
- Reduce noise through temporal analysis.
- Surface clear, reviewable alerts to authorized personnel.
- Preserve human judgment and individual privacy.

## 💡 What Nigahen aims to do

- **Detect people** in live or recorded video.
- **Estimate pose** using skeletal keypoints rather than facial identity.
- **Track movement** across consecutive frames with temporary IDs.
- **Analyze interactions** using proximity, orientation, movement, and duration.
- **Assess risk patterns** and classify events for review.
- **Explain events** with Gemini-generated summaries and suggested review steps.
- **Support operators** through a centralized dashboard for alerts and incident history.

**An alert is not a verdict.** Nigahen does not identify individuals or automatically accuse anyone of wrongdoing. Every alert is an indicator that requires human verification.

---

## ✨ Core capabilities

| Capability | What it contributes |
|---|---|
| 🦴 **Pose estimation** | Extracts body keypoints for movement analysis. |
| 👥 **Multi-person tracking** | Follows detected people across frames using temporary tracking IDs. |
| 📍 **Interaction analysis** | Evaluates proximity, orientation, and interaction duration. |
| 🔎 **Pattern detection** | Flags configurable movement or interaction patterns for review. |
| ⚠️ **Risk classification** | Organizes events into Watch, Review, and Urgent Review levels. |
| 🧠 **Gemini summaries** | Turns structured detection data into readable incident context. |
| 📊 **Operator dashboard** | Brings camera feeds, alerts, and incident history together. |
| 🔐 **Privacy-conscious design** | Avoids facial recognition and favors skeleton-based processing where feasible. |

## ⚙️ How the pipeline works

```mermaid
flowchart TD
    A["CCTV / Video Input"] --> B["Human Detection"]
    B --> C["Pose Estimation"]
    C --> D["Multi-Person Tracking"]
    D --> E["Interaction Analysis"]
    E --> F["Temporal Filtering"]
    F --> G["Risk Assessment"]
    G --> H["Gemini Context"]
    H --> I["Incident Summary"]
    I --> J["Operator Dashboard"]
    J --> K["Human Verification"]
```

### Detection stages

1. **Video input** — receives a live camera feed or uploaded recording.
2. **Human detection** — detects people in the frame.
3. **Pose estimation** — extracts skeletal keypoints using YOLOv8-Pose or MediaPipe.
4. **Person tracking** — assigns temporary tracking IDs using ByteTrack.
5. **Interaction analysis** — examines interpersonal distance, hand-to-hip proximity, body orientation, and movement patterns.
6. **Temporal filtering** — evaluates patterns across multiple frames to help reduce false positives.
7. **Risk assessment** — applies configurable rules to categorize events for review.
8. **Gemini analysis** — generates a contextual explanation and possible review actions.
9. **Alert generation** — presents structured alerts to the operator.
10. **Human intervention** — authorized personnel inspect the relevant footage and decide what to do.

## 🧠 Context with Google Gemini

Computer vision and configured rules handle detection and risk assessment. Gemini is intended to make the resulting information easier for an operator to understand.

It can be used to:

- Summarize a detected event in natural language.
- Explain which observed signals contributed to an alert.
- Interpret structured movement and proximity data.
- Suggest appropriate human-review steps.
- Help operators query incident information.

**Example**

**Structured signals**
- Two tracked individuals.
- Repeated hand-to-waist proximity.
- Sustained interaction.

**Illustrative operator summary**

> A prolonged interaction involving repeated hand proximity has been detected. This pattern may require verification by security personnel. Review the relevant camera footage before taking further action.

Gemini does not independently determine criminal intent or make emergency decisions.

---

## 🧰 Technology

| Layer | Technologies |
|---|---|
| Human detection | YOLO |
| Pose estimation | YOLOv8-Pose / MediaPipe |
| Person tracking | ByteTrack |
| Computer vision | OpenCV |
| Geometry and analysis | Python, NumPy |
| Contextual AI | Google Gemini API |
| Backend | Python, FastAPI |
| Frontend | React.js, Tailwind CSS |
| Data storage | PostgreSQL / MongoDB |
| Deployment target | Google Cloud Run |
| Development tools | Google AI Studio / Antigravity |

## 🏗️ Architecture

The following is the **proposed logical organization** of the platform; implementation directories may differ.

```text
Nigahen/
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── services/
├── backend/
│   ├── api/
│   ├── services/
│   ├── detection/
│   ├── tracking/
│   ├── analysis/
│   └── main.py
├── ai-engine/
│   ├── pose-estimation/
│   ├── interaction-analysis/
│   ├── risk-assessment/
│   └── gemini-integration/
├── docs/
├── .env.example
├── .gitignore
└── README.md
```

---

## 🚀 Getting started

### Prerequisites

- Python 3.10+
- Node.js 18+
- npm
- Git
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/mdmahbubreza/Nigahen.git
cd Nigahen
```

### 2. Start the backend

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
```powershell
venv\Scripts\activate
```

Install dependencies and configure your environment:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the backend directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Run the API:

```bash
uvicorn main:app --reload
```

### 3. Start the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Typical local endpoints:

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 |
| API documentation | http://localhost:8000/docs |

> **Setup note:** These commands reflect the documented project layout. Adjust paths, scripts, dependencies, and environment variables to match the current implementation.

---

## 🌍 Potential use cases

| Environment | Example application |
|---|---|
| 🚇 Metro stations | Passenger safety and unusual-interaction review. |
| 🚆 Railway stations | Crowd movement and incident alerts. |
| ✈️ Airports | Passenger movement and safety monitoring. |
| 🚌 Bus terminals | Congestion and interaction analysis. |
| 🏬 Shopping malls | Public-space safety and altercation alerts. |
| 🎓 Educational institutions | Campus safety monitoring. |
| 🏛️ Public buildings | Restricted-area and safety monitoring. |
| 🎪 Public events | Crowd movement and congestion analysis. |

## 🔭 Future scope

- Multi-camera monitoring.
- Crowd-density and congestion analysis.
- Fall detection and medical-emergency indicators.
- Unattended-object detection.
- Restricted-zone intrusion alerts.
- Multilingual incident summaries.
- Operator feedback to improve detection quality.
- Edge-AI deployment.
- Integration with authorized emergency-response systems.

## 🔐 Privacy and responsible AI

Public safety should not come at the cost of individual privacy. Nigahen is designed around a human-in-the-loop approach:

- No facial recognition.
- No automated identification of individuals.
- Temporary tracking IDs instead of personal identities.
- Skeleton-based processing wherever feasible.
- Configurable video-retention policies.
- Human verification before escalation.
- AI-generated alerts treated as indicators, not confirmed incidents.

Any real-world deployment must comply with applicable privacy laws, surveillance regulations, and institutional authorization requirements.

## 🎯 Intended impact

Nigahen aims to help public-space security teams:

- Notice potentially important safety events sooner.
- Reduce reliance on continuous manual CCTV observation.
- Prioritize alerts that need attention.
- Make incident context easier to understand.
- Support timely, human-led intervention.
- Adopt a more privacy-conscious approach to intelligent monitoring.

---

## 👥 Team

**Team Nigahen**

- [MD Mahbub Reza](https://github.com/mdmahbubreza)
- [Kasim Lohar](https://github.com/kasimlohar)
- [Krakos](https://github.com/krakos-afk)

---

<p align="center">
  <strong>We don't just watch the world. We help make it safer.</strong><br/>
  <em>Har Nazar Mein Hifazat, Har Safar Mein Sukoon.</em>
</p>
