# 💡 SocraticAI — Autonomous Multimodal Socratic Tutor for STEM Aspirants

> **Transforming STEM Education from Passive Solution Copying into Active Socratic Thinking.**  
> *Powered by Google Gemini 3.5 Flash Vision, OpenCV, FastAPI, React 18, and Supabase.*

---

## 🎯 Overview

Every year, over 2.5 million students in India prepare for highly competitive national entrance examinations (**JEE Main, JEE Advanced, and NEET UG**). When stuck on complex multi-concept physics problems or calculus proofs, traditional solution apps deliver instant, spoon-fed answers.

Reading complete final solutions gives students a false sense of understanding. On exam day, when presented with unseen problem variations, they freeze because they never developed the underlying problem-solving intuition.

**SocraticAI** bridges this critical gap. Inspired by the classical **Socratic Method**, SocraticAI reads handwritten notebook photos, evaluates the student's handwritten partial working steps, pinpoints exact conceptual blindspots, and guides them through **3 progressive micro-hints** without ever spoiling the final answer.

---

## 🌟 Key Features

* **📷 Multimodal Vision OCR & LaTeX Transcription:** Converts raw handwritten math and physics notebook photos into standardized LaTeX notation ($\vec{p} = \sum q_i \vec{r}_i$) using OpenCV adaptive thresholding and Google Gemini 3.5 Flash Vision.
* **🔍 Attempt-Aware Error Diagnosis:** Evaluates handwritten partial work to distinguish between *Conceptual Blindspots*, *Formula Misapplications*, *Calculation Slips*, and *Speed Bottlenecks*.
* **💡 3-Step Progressive Socratic Micro-Hints:**
  * **Hint 1:** Validates correct initial steps and prompts the next immediate step right where the student's handwritten work stopped.
  * **Hint 2:** Guides the student through vector decomposition or algebraic system setup.
  * **Hint 3:** Prompts dimensional unit checks or boundary-case verification ($n = 1$).
* **🔓 Gamified XP Reward System (+145 XP):** Enforces active effort by awarding **+145 XP** and climbing the All-India Leaderboard only when students complete **>50% of the Socratic hint steps**.
* **🎯 Exam Goal Isolation (JEE vs NEET):**
  * **JEE Main & Advanced:** Physics, Chemistry, Mathematics (PCM)
  * **NEET UG:** Physics, Chemistry, Biology (PCB)
* **📚 Archive PYQ Recommendation Engine:** Automatically matches 1–2 similar archive Previous Year Questions (PYQs) from JEE Advanced or NEET for conceptual reinforcement.

---

## 🏗️ Architecture & Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | **React 18, Vite, Framer Motion** | Single-page responsive app with dark-mode glassmorphism and 3D card tilt effects |
| **Styling** | **Vanilla CSS Tokens** | Fast, zero-runtime CSS tokens for dark-mode components and responsive layouts |
| **API Gateway** | **FastAPI (Python 3.13), Uvicorn** | High-performance asynchronous REST API with CORS middleware and Pydantic validation |
| **AI Engine** | **Google Gemini 3.5 Flash Vision** | Multimodal reasoning, handwritten OCR parsing, and structured JSON output schemas |
| **Image Preprocessing** | **OpenCV (`cv2`), PIL** | Adaptive thresholding, contrast adjustment, and image byte conversion |
| **Database** | **Supabase PostgreSQL** | Diagnostic ticket persistence, user streaks, and leaderboard rank tracking |
| **Deployment** | **Vercel (Frontend), Render (Backend)** | Serverless production deployment with 45-second timeout resilience |

---

## 📂 Repository Directory Structure

```text
geminix/
├── backend/                       # FastAPI Backend Gateway
│   ├── app/                       # Application Package
│   │   ├── main.py                # FastAPI app entry point & CORS configuration
│   │   ├── api/routes/
│   │   │   └── questions.py       # POST /questions/ endpoint (prompt & image payload)
│   │   ├── models/
│   │   │   └── question.py        # QuestionRequest Pydantic schema
│   │   └── services/
│   │       └── gemini_service.py  # Service connecting API routes to Gemini AI Engine
│   ├── .env                       # Backend Environment Variables
│   └── requirements.txt           # Python dependencies
│
├── frontend/                      # React 18 + Vite Frontend Application
│   ├── src/
│   │   ├── App.jsx                # Core application layout
│   │   ├── sections/
│   │   │   ├── HeroSection.jsx    # Glassmorphic Hero landing banner
│   │   │   └── DoubtPortalSection.jsx # Doubt Portal, photo uploader & Socratic hints
│   │   ├── components/
│   │   │   ├── MathText.jsx       # LaTeX parser & Unicode math renderer
│   │   │   └── TiltCard.jsx       # Framer Motion 3D card component
│   │   ├── services/
│   │   │   └── api.js             # Fetch API client (45s timeout & backend auto-ping)
│   │   └── context/
│   │       └── ExamContext.jsx    # Target Exam state management (JEE / NEET)
│   ├── index.css                  # Custom CSS Tokens & Glassmorphism styles
│   └── vite.config.js             # Vite build configuration
│
├── gemini_engine.py               # Core Gemini 3.5 Flash AI Engine & Pydantic JSON Schemas
├── image_processor.py              # OpenCV image preprocessor (auto-deskew & contrast boost)
└── guardrails.py                  # Quality & safety guardrails (blur detection)
```

---

## 🚀 Local Quickstart Guide

### Local setup on Windows

Use Python 3.13 and Node.js 22 with npm. Keep the root Python modules alongside `backend` because the API imports the image pipeline from the repository root.

```powershell
git clone https://github.com/nikunj-joshi-eth/SocraticAI.git
cd SocraticAI
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\.venv\Scripts\python.exe -m pip check
cd backend
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

In another PowerShell window from the repository root:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
cd frontend
npm ci
npm run build
npm run dev
```

Open http://localhost:3000. The frontend defaults to the local API. Use `VITE_API_URL` only for a public API address. Vite exposes these values to browsers.

### Configuration and limitations

The health route checks startup without sending a prompt. For live analysis, set `GEMINI_API_KEY` in the backend process environment before starting Uvicorn. The root engine reads environment variables directly. Confirm provider access and model availability before sending requests. Keep optional `SUPABASE_URL` and `SUPABASE_KEY` in the backend environment for persistence. Never commit credentials or upload identifiable student work.

A passing health check cannot verify provider responses, storage or the accuracy of generated hints. Live requests may incur charges. Review generated answers independently. The local API allows the localhost and 127.0.0.1 origins on port 3000.

## 📡 API Endpoint Reference

### `POST /questions/`
Analyzes text or image prompts and generates structured Socratic hints.

* **Request Body (JSON):**
  ```json
  {
    "question": "Two cars A and B move at 100 km/h and 80 km/h. Find relative speed.",
    "subject": "Physics",
    "target_exam": "JEE Main",
    "image_base64": "data:image/jpeg;base64,..."
  }
  ```
* **Response (JSON):**
  ```json
  {
    "status": "success",
    "analysis": {
      "subject": "Physics",
      "chapter": "Kinematics",
      "subtopic": "Relative Motion",
      "detected_problem_latex": "Two cars A and B move at 100 km/h...",
      "error_type": "Incomplete Step",
      "socratic_hints": [
        "Great start identifying given speeds! Now convert to m/s...",
        "Express relative velocity in vector form...",
        "Check dimensional consistency before calculating..."
      ],
      "xp_earned": 145,
      "student_rank": 6
    }
  }
  ```

---

## 📄 License & Acknowledgments

This project is submitted for the **Google Gemini AI Competition**.  
Built with ❤️ for STEM aspirants nationwide.
