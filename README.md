# PlaceMate AI

PlaceMate AI is an AI-powered career preparation platform designed to help students prepare for placements, internships, and technical interviews through personalized insights, interview practice, resume optimization, and project analysis.

## Overview

PlaceMate AI brings together multiple career preparation tools into a single platform, helping students improve their resumes, prepare for interviews, analyze projects, and gain AI-driven career insights.

## Features

### AI Mock Interviews
- AI-powered interview simulations
- Personalized feedback and evaluation
- Technical and behavioral interview preparation
- Company-specific interview practice

### ATS Resume Analyzer
- Resume upload and analysis
- Job description matching
- ATS compatibility scoring
- Resume improvement recommendations

### Resume Generator
- Generate resumes tailored to job descriptions
- Professional formatting
- GitHub project integration
- PDF export support

### GitHub Repository Analysis
- Repository analysis using GitIngest
- Project summarization
- Technology extraction
- Developer profile insights

### LinkedIn Insights
- LinkedIn profile analysis
- Career-focused recommendations
- Content evaluation and insights

### Company Preparation
- Company-specific interview resources
- Interview preparation guidance
- Placement-focused learning material

### Internship Discovery
- Internship exploration tools
- Skill-based opportunity recommendations

---

## Technology Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- GSAP

### Backend
- Node.js
- Express.js
- FastAPI

### AI & Integrations
- Groq API
- Google Gemini
- GitIngest
- PyPDF2

### Additional Tools
- Tectonic PDF Engine
- Git
- GitHub

---

## Architecture

The platform consists of three major components:

1. React-based frontend application
2. Node.js API layer for AI interactions
3. FastAPI backend for document processing and repository analysis

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/sakshamkumarsingh11/Placemate-AI.git
cd Placemate-AI
```

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

### Node.js Server Setup

```bash
cd server
npm install
npm start
```

### FastAPI Backend Setup

```bash
cd backend

python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt

uvicorn main:app --reload
```

---

## Environment Variables

Create a `.env` file and configure the required API keys:

```env
GROQ_API_KEY=your_key
GEMINI_API_KEY=your_key
```

---

## Project Structure

```text
Placemate-AI/
├── client/
├── server/
├── backend/
└── README.md
```

---

## Future Enhancements

- Real-time voice-based interviews
- Authentication and user profiles
- Interview history and analytics
- Advanced ATS scoring
- Personalized learning recommendations
- Job and internship recommendation system

---

## Team

- Saksham Kumar Singh
- Yash Mittal
- Vivek Nath Tiwari
- Om Negi
- Pratyush Dev

---

## License

This project is intended for educational and research purposes.

---

## Repository

https://github.com/sakshamkumarsingh11/Placemate-AI
