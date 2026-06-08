<div align="center">

<h1> PlaceMate AI</h1>

<p><strong>Your all-in-one AI-powered career preparation platform</strong></p>

<p>
  <a href="https://placemate-ai-two.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-Visit%20Now-brightgreen?style=for-the-badge&logo=vercel" alt="Live Demo"/></a>
  <a href="https://github.com/sakshamkumarsingh11/Placemate-AI"><img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/License-Educational-blue?style=for-the-badge" alt="License"/>
</p>

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi"/>
  <img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/Groq-FF6C37?style=flat-square"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
</p>

</div>

---

##  Overview

Placement preparation is fragmented — students juggle separate tools for resumes, ATS checks, interview practice, project analysis, and career guidance.

**PlaceMate AI** brings everything under one roof. It's an intelligent career prep platform built for students targeting placements and internships, offering personalized AI feedback, mock interviews, resume tools, and company-specific preparation — all in one place.

---

##  Features

###  AI Mock Interviews
Simulate real interview scenarios with an AI interviewer. Practice technical and behavioral rounds, get company-specific preparation, and receive detailed performance feedback after each session.

### 📄 ATS Resume Analyzer
Upload your resume and get instant ATS compatibility scoring, keyword gap analysis, and tailored improvement suggestions matched against a specific job description.

### 🛠️ AI Resume Generator
Generate polished, job-ready resumes from your project details and experience. Customize for specific roles, export to PDF, and align content with job descriptions automatically.

### 🔍 GitHub Repository Analysis
Paste a GitHub repo URL and get an instant breakdown — tech stack, codebase summary, project highlights, and developer profile insights powered by GitIngest.

### 💼 LinkedIn Insights
Analyze your LinkedIn profile for career-fit recommendations, content quality evaluation, and actionable improvement suggestions.

### 🏢 Company Preparation Hub
Access curated, company-specific interview resources including technical topics, preparation roadmaps, and placement guides tailored to top hiring companies.

### 🔎 Internship Discovery
Explore internship opportunities with skill-based recommendations and industry-specific career growth guidance.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Frontend Layer                       │
│         React.js · Vite · Tailwind CSS · GSAP           │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                      API Layer                           │
│         Node.js · Express.js · AI Integrations          │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                  Processing Layer                        │
│      FastAPI · Resume Processing · GitHub Analysis      │
│          PyPDF2 · Groq API · Google Gemini API          │
└─────────────────────────────────────────────────────────┘
```

---

##  Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React.js, Vite, Tailwind CSS, GSAP |
| **Backend** | Node.js, Express.js, FastAPI |
| **AI & APIs** | Google Gemini, Groq API, GitIngest |
| **Document Processing** | PyPDF2, Tectonic PDF Engine |
| **Deployment** | Vercel |

---

##  Project Structure

```
Placemate-AI/
│
├── client/          # React frontend (Vite + Tailwind)
├── server/          # Node.js + Express.js backend
├── backend/         # FastAPI services (resume, GitHub analysis)
│
├── .env             # Environment variables (not committed)
└── README.md
```

---

##  Getting Started

### Prerequisites

- Node.js (v18+)
- Python 3.9+
- npm or yarn

### 1. Clone the Repository

```bash
git clone https://github.com/sakshamkumarsingh11/Placemate-AI.git
cd Placemate-AI
```

### 2. Frontend Setup

```bash
cd client
npm install
npm run dev
```

### 3. Node.js Backend Setup

```bash
cd server
npm install
npm start
```

### 4. FastAPI Backend Setup

```bash
cd backend

# Create and activate virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

# Install dependencies and start server
pip install -r requirements.txt
uvicorn main:app --reload
```

---

## Environment Variables

Create a `.env` file inside both the `server/` and `backend/` directories and add the following:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

> Get your API keys from [Groq Console](https://console.groq.com/) and [Google AI Studio](https://aistudio.google.com/).

---

## 🗺️ Roadmap

- [ ] Real-time voice interview mode
- [ ] User authentication & profiles
- [ ] Interview history tracking
- [ ] Advanced ATS scoring engine
- [ ] Personalized learning path recommendations
- [ ] Job & internship recommendation system
- [ ] Performance analytics dashboard
- [ ] AI career mentor

---


## Acknowledgements

Built with the help of amazing open-source tools and AI platforms:

[Groq](https://groq.com) · [Google Gemini](https://deepmind.google/technologies/gemini/) · [GitIngest](https://gitingest.com) · [React](https://react.dev) · [FastAPI](https://fastapi.tiangolo.com) · [Express.js](https://expressjs.com)

---

##  License

This project is intended for **educational, research, and learning purposes** only.

---

<div align="center">
  <a href="https://placemate-ai-two.vercel.app/">🌐 Live Demo</a> · <a href="https://github.com/sakshamkumarsingh11/Placemate-AI/issues">🐛 Report Bug</a> · <a href="https://github.com/sakshamkumarsingh11/Placemate-AI/issues">✨ Request Feature</a>
</div>
