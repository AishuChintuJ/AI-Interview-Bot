# 🤖 AI Interview Bot

An **AI-powered mock interview platform** designed to help students and job seekers practice interviews in a realistic environment and receive automated feedback on their performance.

The application combines a **React frontend**, **Flask backend**, **Google Gemini AI**, **NLP/ML libraries**, webcam support, and audio recording to create an interactive interview preparation platform.

---

## 🌟 Project Overview

Preparing for technical and HR interviews can be challenging, especially for students who do not have access to regular mock interview sessions.

**AI Interview Bot** provides a virtual interview environment where users can:

* Create an account and log in
* Select different interview types
* Answer interview questions
* Use webcam and microphone during interviews
* Record and process responses
* Submit answers for AI evaluation
* Receive an overall interview score
* View strengths and weaknesses
* Get recommended job roles based on performance

The goal is to provide students with an accessible and interactive way to **practice interviews anytime and anywhere**.

---

## ✨ Features

### 👤 Authentication

* User registration
* User login
* Authentication handling
* Protected application pages

### 🎯 Multiple Interview Modes

The application supports different interview experiences:

* 💼 HR Interview
* 💻 Technical Interview
* 👨‍💼 Managerial Interview
* 🎤 Mock Interview
* 📝 Aptitude-related assessment

### 🤖 AI-Powered Evaluation

The backend uses **Google Gemini** to analyze candidate responses.

The AI generates:

* Overall interview score
* Candidate strengths
* Areas for improvement
* Recommended job roles
* Job-role matching scores

Example response:

```json
{
  "overall_score": 80,
  "strengths": [
    "Good communication",
    "Clear explanation"
  ],
  "weaknesses": [
    "Needs more examples"
  ],
  "recommended_jobs": [
    {
      "role": "Software Developer",
      "match_score": 85
    }
  ]
}
```

### 🎥 Webcam Support

The interview interface provides webcam functionality so users can practice interviews in a realistic face-to-face environment.

Implemented using:

* React Webcam

### 🎙️ Audio Recording

The application supports recording interview responses using the user's microphone.

The frontend uses:

* RecordRTC
* Browser Media APIs

The backend contains audio analysis utilities using:

* Librosa
* SoundFile
* NumPy

### 🧠 NLP / Machine Learning

The backend includes NLP/ML components for answer analysis.

Technologies include:

* Transformers
* Sentence Transformers
* Scikit-learn
* PyTorch
* NumPy

### 📊 Feedback System

After submitting an interview, users can receive:

* Overall performance score
* Strengths
* Weaknesses
* Recommended job roles
* Job-role match percentage

### 🌐 Full-Stack Architecture

The project follows a modern full-stack architecture:

```text
React Frontend
      ↓
REST API
      ↓
Flask Backend
      ↓
AI / NLP Processing
      ↓
Google Gemini
      ↓
Interview Feedback
      ↓
React Feedback Page
```

---

# 🛠️ Technologies Used

## Frontend

| Technology   | Purpose                         |
| ------------ | ------------------------------- |
| React        | User interface                  |
| Vite         | Frontend development/build tool |
| JavaScript   | Application logic               |
| Axios        | API communication               |
| React Router | Page navigation                 |
| React Webcam | Webcam integration              |
| RecordRTC    | Audio recording                 |
| CSS          | Styling                         |

## Backend

| Technology    | Purpose                    |
| ------------- | -------------------------- |
| Python        | Backend programming        |
| Flask         | REST API                   |
| Flask-CORS    | Cross-origin communication |
| SQLAlchemy    | Database interaction       |
| Python-dotenv | Environment configuration  |

## AI / ML

| Technology            | Purpose                    |
| --------------------- | -------------------------- |
| Google Gemini         | AI interview evaluation    |
| Transformers          | NLP processing             |
| Sentence Transformers | Semantic text processing   |
| PyTorch               | Machine learning framework |
| Scikit-learn          | ML utilities               |
| NumPy                 | Numerical processing       |

## Audio / Computer Vision

| Technology | Purpose                |
| ---------- | ---------------------- |
| OpenCV     | Image/video processing |
| Librosa    | Audio analysis         |
| SoundFile  | Audio file processing  |

---

# 📁 Project Structure

```text
AI-Interview-Bot/
│
├── backend/
│   │
│   ├── app.py
│   ├── database.py
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── .env.example
│   │
│   ├── models/
│   │   └── nlp_model.py
│   │
│   ├── utils/
│   │   ├── audio_analysis.py
│   │   └── face_analysis.py
│   │
│   └── uploads/
│       ├── audio/
│       └── images/
│
├── frontend/
│   │
│   ├── src/
│   │   │
│   │   ├── api/
│   │   │   └── api.jsx
│   │   │
│   │   ├── components/
│   │   │   ├── AudioRecorderWithTranscribe.jsx
│   │   │   └── WebcamViewer.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── AptitudeResultPage.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── FeedbackPage.jsx
│   │   │   ├── InterviewIntro.jsx
│   │   │   ├── InterviewPage.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Signup.jsx
│   │   │
│   │   ├── utils/
│   │   │   └── auth.js
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── index.css
│   │   └── style.css
│   │
│   ├── index.html
│   └── package.json
│
├── db/
│   └── schema.sql
│
├── .gitignore
└── README.md
```

---

# 🔄 Application Workflow

```text
                ┌─────────────────┐
                │      User       │
                └────────┬────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Register / Login    │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │     Dashboard       │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Select Interview    │
              │ HR / Technical /    │
              │ Managerial / Mock   │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Interview Session   │
              │                     │
              │ Webcam + Microphone │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Candidate Answers   │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Flask REST API      │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Google Gemini AI    │
              │ Evaluation          │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Feedback Generation │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Feedback Dashboard  │
              │                     │
              │ Score               │
              │ Strengths           │
              │ Weaknesses          │
              │ Job Recommendations│
              └─────────────────────┘
```

---

# ⚙️ Installation and Setup

## Prerequisites

Make sure you have the following installed:

* Python 3.10+
* Node.js
* npm
* Git
* A Google Gemini API key

Check your installations:

```bash
python --version
node --version
npm --version
git --version
```

---

# 📥 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Interview-Bot.git
```

Navigate into the project:

```bash
cd AI-Interview-Bot
```

---

# 🐍 2. Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### macOS / Linux

```bash
source venv/bin/activate
```

---

# 📦 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

The project uses packages including:

```text
flask
flask-cors
sqlalchemy
transformers
torch
sentence-transformers
opencv-python-headless
librosa
soundfile
numpy
scikit-learn
python-dotenv
```

---

# 🔑 4. Configure Gemini API

Create a `.env` file inside the `backend` directory.

```text
backend/
├── .env
├── .env.example
└── app.py
```

Add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Never upload your actual `.env` file to GitHub.

The repository should contain only:

```text
.env.example
```

Example:

```env
GEMINI_API_KEY=your_api_key_here
```

---

# ▶️ 5. Run the Backend

From the `backend` directory:

```bash
python app.py
```

The Flask server runs at:

```text
http://127.0.0.1:5000
```

You can test the backend using:

```text
http://127.0.0.1:5000/test123
```

Expected response:

```text
Backend Working ✔
```

---

# ⚛️ 6. Frontend Setup

Open a new terminal.

Navigate to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will display a local development URL such as:

```text
http://localhost:5173
```

Open that URL in your browser.

---

# 🔌 API Endpoints

## Submit Interview Answers

```http
POST /api/submit-answer
```

Used to submit candidate answers for AI evaluation.

### Request

The request contains:

```text
interview_type
answers
```

### Response

```json
{
  "session_id": "unique-session-id"
}
```

---

## Get Interview Feedback

```http
GET /api/feedback/<session_id>
```

Returns the generated feedback for a specific interview session.

Example:

```json
{
  "overall_score": 80,
  "strengths": [
    "Good clarity",
    "Confident speaker"
  ],
  "weaknesses": [
    "Needs more examples"
  ],
  "recommended_jobs": [
    {
      "role": "Software Developer",
      "match_score": 85
    }
  ]
}
```

---

## Backend Test

```http
GET /test123
```

Response:

```text
Backend Working ✔
```

---

# 🧠 AI Evaluation

The application sends the candidate's interview type and answers to the AI evaluation layer.

The evaluator analyzes the responses and generates structured feedback.

The expected output contains:

```text
Overall Score
      ↓
Strengths
      ↓
Weaknesses
      ↓
Recommended Job Roles
      ↓
Job Match Scores
```

This makes the system useful not only for interview practice but also for helping users understand which areas they need to improve.

---

# 🎤 Audio Analysis

The backend includes an audio analysis module:

```text
backend/utils/audio_analysis.py
```

The project uses:

* Librosa
* SoundFile
* NumPy

These libraries can be used to process audio characteristics and support future improvements such as:

* Speech rate analysis
* Pauses
* Audio quality
* Speaking patterns
* Voice-based interview metrics

---

# 👁️ Face Analysis

The project also includes:

```text
backend/utils/face_analysis.py
```

along with OpenCV support.

This provides a foundation for analyzing webcam-based interview sessions.

Possible future capabilities include:

* Face detection
* Candidate presence detection
* Attention estimation
* Interview posture analysis
* Non-verbal communication analysis

---

# 🧠 NLP Module

The project contains:

```text
backend/models/nlp_model.py
```

The NLP layer provides a foundation for analyzing candidate answers using natural language processing techniques.

The project can be extended with:

* BERT-based answer evaluation
* Semantic similarity
* Keyword matching
* Grammar analysis
* Context-aware scoring
* Domain-specific technical evaluation

---

# 🔐 Security

Sensitive information should never be committed to the repository.

Do **NOT** upload:

```text
.env
API keys
Passwords
Database credentials
node_modules/
venv/
__pycache__/
*.pyc
```

The `.gitignore` file should be used to prevent accidental commits.

---

# 🚀 GitHub Setup

After creating your GitHub repository, run:

```bash
git init
```

Add all project files:

```bash
git add .
```

Create the first commit:

```bash
git commit -m "Initial commit - AI Interview Bot"
```

Rename the branch:

```bash
git branch -M main
```

Connect your GitHub repository:

```bash
git remote add origin https://github.com/YOUR_USERNAME/AI-Interview-Bot.git
```

Push the project:

```bash
git push -u origin main
```

---

# 🖼️ Screenshots

You can add application screenshots here after uploading them to the repository.

Example:

```markdown
## Screenshots

### Login

![Login](screenshots/login.png)

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Interview

![Interview](screenshots/interview.png)

### Feedback

![Feedback](screenshots/feedback.png)
```

Recommended screenshots:

1. Login page
2. Signup page
3. Dashboard
4. Interview selection
5. Interview screen
6. Webcam/audio interface
7. Feedback page
8. Aptitude result page

---

# 📈 Future Enhancements

The project can be further improved with:

* [ ] Resume-based interview generation
* [ ] Personalized questions based on resume
* [ ] Advanced speech analysis
* [ ] Grammar and pronunciation evaluation
* [ ] Real-time AI interview conversation
* [ ] Voice-based AI interviewer
* [ ] Advanced facial-expression analysis
* [ ] Interview history
* [ ] Performance tracking dashboard
* [ ] Progress charts
* [ ] Personalized preparation roadmap
* [ ] Coding interview module
* [ ] Programming problem evaluation
* [ ] Multiple language support
* [ ] Cloud deployment
* [ ] Mobile-friendly interface

---

# ☁️ Deployment

The application can be deployed using cloud platforms.

### Frontend

Possible platforms:

* Vercel
* Netlify

### Backend

Possible platforms:

* Render
* Railway
* AWS
* Google Cloud

### Database

Possible options:

* MySQL
* PostgreSQL
* Cloud SQL

For production deployment, environment variables should be configured through the hosting platform rather than committing secrets to GitHub.

---

# 🎓 Use Cases

This project can be useful for:

* College students
* Freshers
* Job seekers
* Placement preparation
* Technical interview practice
* HR interview preparation
* Mock interview sessions
* Communication practice

---

# 💼 Resume Description

### AI Interview Bot

**Tech Stack:** Python, Flask, React, JavaScript, Google Gemini, NLP, AI/ML

* Developed a full-stack AI-powered mock interview platform supporting HR, technical, managerial, and mock interview modes.
* Integrated Google Gemini for automated interview evaluation, generating performance scores, strengths, weaknesses, and job-role recommendations.
* Implemented webcam and audio recording features using React Webcam and RecordRTC, with Flask-based REST APIs for backend processing.

---

# 🌟 Project Highlights

```text
🤖 AI-Powered Evaluation
🎤 Audio Recording
🎥 Webcam Integration
🧠 NLP / ML Processing
📊 Automated Feedback
💼 Job Recommendations
⚛️ React Frontend
🐍 Flask Backend
🔐 Authentication
🌐 REST API
```

---

# 👩‍💻 Author

**Aishwarya J**

Computer Science & Engineering Student

Interested in:

* Full-Stack Development
* Artificial Intelligence
* Machine Learning
* Data Science
* Web Development

---

# 📄 License

This project is developed for **educational, learning, and portfolio purposes**.

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

**Built with Python, Flask, React, and AI to make interview preparation smarter and more accessible.**
