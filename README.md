🧠 Multi-Modal Emotion & Mental State Analyzer

A next-generation AI platform for analyzing human emotion and mental state using video, speech, chat, and survey data.

Built using a modular microservices architecture, the platform integrates multiple AI models with a modern React frontend and an AI therapeutic companion (Emo-Buddy) to deliver real-time emotional insights and mental health support.

🚀 Key Features
🎥 Multi-Modal Emotion Analysis

| Module                         | Description                                                |
| ------------------------------ | ---------------------------------------------------------- |
| **Video Emotion Recognition**  | Real-time facial emotion detection using computer vision   |
| **Speech Emotion Analyzer**    | Speech-to-text transcription with emotion detection        |
| **Chat Mental State Analyzer** | Sentiment and mental state detection from text             |
| **Burnout Prediction Survey**  | ML-based burnout and stress prediction                     |
| **AI Companion (Emo-Buddy)**   | Conversational AI providing emotional support and guidance |

⚡ Advanced Capabilities

🔄 Unified Multi-Modal Analysis API

📊 Real-time Emotional Analytics Dashboard

🚨 Crisis Detection System

💾 Session Memory & Context Management

🔐 JWT Authentication + RBAC

📈 Performance Monitoring with Prometheus

🧩 Scalable Microservices Architecture

multi-model/
│
├── apps/
│   └── frontend/                 # React (Vite + MUI) frontend
│       ├── src/
│       │   ├── components/
│       │   ├── pages/
│       │   ├── services/
│       │   ├── hooks/
│       │   └── contexts/
│       └── public/
│
├── services/
│   ├── core/                     # Authentication & database service
│   ├── integrated/               # API gateway
│   ├── video/                    # Video emotion recognition
│   ├── stt/                      # Speech emotion analysis
│   ├── chat/                     # Chat mental state analysis
│   ├── survey/                   # Burnout prediction
│   └── emo_buddy/                # AI therapeutic companion
│
├── setup.sh                      # Automated project setup
├── start_all_backends.py         # Service orchestration
└── docker-compose.yml            # Container deployment

| Service        | Port | Purpose                             |
| -------------- | ---- | ----------------------------------- |
| Core Service   | 8000 | Authentication, users, database     |
| API Gateway    | 9000 | Unified backend routing             |
| Video Service  | 8001 | Emotion detection from images/video |
| Speech Service | 8002 | Speech transcription + emotion      |
| Chat Service   | 8003 | Mental state analysis               |
| Survey Service | 8004 | Burnout prediction                  |
| Emo-Buddy      | 8005 | AI therapeutic assistant            |
| Frontend       | 5173 | React UI                            |

🛠 Prerequisites

Before running the project install:

Python 3.9+

Node.js 18+

PostgreSQL

Redis

FFmpeg

Git

📊 Usage Guide
🎥 Video Emotion Detection

Open Video Analysis

Enable camera or upload image

Click Analyze

View emotion probabilities

🎤 Speech Emotion Analysis

Navigate to Speech Analysis

Record voice or upload audio

Receive:

transcription

sentiment

emotion insights

💬 Chat Mental State Analysis

Open Chat Analyzer

Input text or upload conversation

Analyze emotional trends

📊 Burnout Survey

Fill structured questionnaire

Get burnout prediction score

Receive recommendations

🤖 Emo-Buddy (AI Companion)

Therapeutic conversation support

Emotional wellbeing guidance

Crisis detection

Contextual memory

🔧 API Endpoints
Authentication
POST /auth/login
POST /auth/register
GET  /users/profile
Emotion Analysis
POST /analyze-video
POST /analyze-speech
POST /analyze-chat
POST /analyze-survey
Emo-Buddy
POST /emo-buddy/start
POST /emo-buddy/continue
POST /emo-buddy/end
Analytics
GET /analytics/overview
GET /analytics/trends
GET /health
🧪 Testing

Run service tests:

python test_api.py

Load testing:

python run_load_test.py
🐳 Docker Deployment

Run the full stack:

docker-compose up -d

Build containers manually:

docker build -t emotion-analyzer-frontend ./apps/frontend
docker build -t emotion-analyzer-backend ./services/integrated/backend
🔍 Monitoring

The system includes:

Prometheus metrics

health check endpoints

centralized logging

performance monitoring

Endpoints:

/health
/metrics
🛡 Security Features

JWT Authentication

Role Based Access Control

Rate Limiting

CORS Protection

Input Validation

Encrypted credentials

⚙ Environment Variables
DATABASE_URL=postgresql://user:password@localhost/emotion_db
REDIS_URL=redis://localhost:6379
JWT_SECRET_KEY=your_secret_key

GEMINI_API_KEY=your_key
GROQ_API_KEY=your_key

VITE_API_BASE_URL=http://localhost:9000
📈 Recent Improvements

✔ Fixed Emo-Buddy session management
✔ Added streaming responses
✔ Improved crisis detection
✔ Enhanced speech emotion analysis
✔ Optimized frontend performance

🤝 Contributing
git checkout -b feature/new-feature
git commit -m "Add new feature"
git push origin feature/new-feature

Open a Pull Request.

📄 License

MIT License

🎯 Roadmap

Upcoming features:

📱 Mobile application

🌍 Multi-language emotion models

📊 Advanced analytics dashboard

🤝 Collaboration tools

🧠 Improved ML accuracy

❤️ Mission

This project aims to leverage AI to improve emotional wellbeing and mental health awareness through intelligent multi-modal analysis.

✅ If you want, I can also help you add GitHub badges, architecture diagrams, and screenshots which will make this README look like a top-tier open-source project (much more impressive for resumes and portfolios).
