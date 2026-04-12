#  Qunatix – AI-Powered Career Platform

Qunatix is a student-focused platform designed to help users prepare, improve, and get hired using AI-driven tools.

---

##  Features

### ATS Resume Checker
- Upload resume
- Match with job description
- Get ATS score
- AI-based suggestions

---

###  AI Interview Preparation
- Practice interview questions
- AI-generated responses
- Improve communication skills

---

### Resume Generator
- Generate resume from LinkedIn / GitHub
- Clean and professional format

---

### Internship Finder *(Coming Soon)*
- Find internships based on skills

---

### Company Preparation *(Coming Soon)*
- Company-specific preparation content
- Interview resources

---

## Tech Stack

**Frontend**
- React.js
- Vite
- Tailwind CSS

**Backend / AI**
- Python (Streamlit)
- Google Gemini API
- LangChain

**Other Tools**
- FAISS (Vector DB)
- Git & GitHub

---

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/mittalyash616/Qunatix.git
cd Qunatix
```

---

### 2. Install dependencies (Frontend)
```bash
cd client
npm install
npm run dev
```

---

### 3. Setup Backend
```bash
cd server
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

---

### 4. Add Environment Variables
Create a `.env` file:

```env
GOOGLE_API_KEY=your_api_key
```

---

### 5. Run Backend
```bash
streamlit run app.py
```

---

## 📁 Project Structure

```
Qunatix/
├── client/
├── server/
├── README.md
```

---

---

## 🚧 Future Improvements
- Advanced ATS scoring
- Resume optimization suggestions
- Job recommendations
- Authentication system

---

## 🤝 Contributing
1. Fork the repo
2. Create a new branch
3. Make changes
4. Submit a Pull Request

---

## ⭐ Support
Give this repo a star if you like it!
