# System Requirements

## AI Soft Skills Interview Coach

**Version:** 1.0 | **Date:** February 14, 2026 | **Status:** Active

---

## 1. Functional Requirements

### 1.1 Interview Generation
- **Role-Based Questions**: Frontend, Backend, Full Stack, Data Analyst, ML Engineer, Communication
- **Experience Levels**: Fresher, 1-3 years, 3+ years with adaptive difficulty
- **Round Types**: HR/Behavioral, Technical, DSA, Coding, Communication
- **Language Support**: Python, JavaScript, Java, C++ (coding rounds)

### 1.2 Audio Processing
- **Upload**: WebM, MP3, WAV, M4A (max 50 MB)
- **Transcription**: Faster Whisper with >90% accuracy for clear speech
- **Analysis**: Pitch variance, speaking pace (WPM), pause detection, energy levels

### 1.3 Natural Language Processing
- **Linguistic Patterns**: Filler words, hedge phrases, passive/active voice, ownership language
- **Sentiment Analysis**: DistilBERT model for emotional tone
- **Pause Classification**: Short (<1s), medium (1-2s), long (>2s)

### 1.4 Evaluation Scoring

**Communication Score (CS)** - Range: 0-100
- Confidence (30%): Hedging, ownership language
- Delivery (25%): Fillers, pace, pauses
- Engagement (20%): Sentiment, energy
- Clarity (25%): Structure, articulation

**Technical Correctness Score (TCS)** - Range: 0-100
- Relevance (30%), Accuracy (35%), Depth (20%), Communication (15%)
- Bands: Excellent (90+), Good (75-89), Fair (60-74), Needs Improvement (<60)

**Final Score**: (CS × 0.4) + (TCS × 0.6)

**Feedback**: Strengths, improvements, specific suggestions, placement coaching

### 1.5 Resume Analysis (Optional Module)
- **Parsing**: PDF, DOC, DOCX, TXT - extract skills, experience, education, projects
- **Keyword Extraction**: AI-powered topic identification
- **Question Generation**: 10-15 targeted questions based on resume

### 1.6 Session Management
- **UUID-based Sessions**: Track configuration, questions, answers, evaluations
- **Storage**: In-memory with optional Firestore backup
- **State Tracking**: Progress, status (active/ended), timestamps

### 1.7 User Interface
- **Configuration**: Role, experience, round type, language selection
- **Recording**: MediaRecorder API with start/stop controls
- **Results Dashboard**: Score cards, metrics breakdown, feedback lists, visual indicators
- **Themes**: Light/dark mode with system preference detection
- **Responsive**: Desktop, tablet, mobile support

### 1.8 Code Editor
- **Monaco Editor**: Syntax highlighting, auto-completion, multi-language support
- **Code Execution**: Future feature with sandboxed execution (30s timeout)

---

## 2. Non-Functional Requirements

### 2.1 Performance
- **API Response**: <3s for endpoints, <5s transcription (1-min audio), <10s full evaluation
- **Concurrency**: 50 simultaneous sessions
- **Processing Speed**: Real-time factor <0.5 for transcription

### 2.2 Scalability & Reliability
- **Horizontal Scaling**: Stateless API with external session storage
- **Availability**: 99% uptime during business hours
- **Error Handling**: Graceful failures, auto-retry, comprehensive logging
- **Data Persistence**: Real-time Firestore backup

### 2.3 Security
- **CORS**: Configurable allowed origins
- **File Upload**: Type validation, size limits (50 MB), malware scanning (future)
- **Data Privacy**: Temporary file cleanup, optional permanent storage, encryption (future)
- **Authentication**: Supabase integration (optional)

### 2.4 Usability & Compatibility
- **Interface**: Intuitive for technical and non-technical users
- **Accessibility**: WCAG 2.1 Level AA (keyboard navigation, screen readers, contrast)
- **Browsers**: Chrome 90+, Firefox 88+, Edge 90+, Safari 14+
- **OS**: Linux, macOS, Windows (backend); Any OS with modern browser (frontend)

### 2.5 Maintainability
- **Code Standards**: Python PEP 8, TypeScript ESLint, strict type safety
- **Documentation**: Inline comments, API docs (Swagger/OpenAPI), module READMEs
- **Architecture**: Modular design with separation of concerns, loose coupling

---

## 3. Technical Stack

### 3.1 Backend
**Framework**: FastAPI, Uvicorn, Pydantic  
**AI/ML**: PyTorch, Transformers, Faster-Whisper, Spacy (en_core_web_sm)  
**Audio**: Librosa, SoundFile, NumPy, FFmpeg  
**Optional**: Boto3 (AWS Bedrock), Firebase Admin

### 3.2 Frontend
**Core**: React 18, TypeScript, Vite  
**UI**: Shadcn/ui, Radix UI, Tailwind CSS, Framer Motion  
**State**: TanStack Query, React Router  
**Features**: Monaco Editor, Supabase, React Hook Form, Zod

### 3.3 External Services
- **AWS Bedrock**: Resume parsing (Claude 3.5 Sonnet)
- **Firebase Firestore**: Question/session storage
- **Supabase**: Authentication (optional)

### 3.4 System Requirements
**Development**: 8GB RAM, 10GB storage, Python 3.9+, Node.js 16+  
**Production**: 16GB RAM, 20GB storage, 4+ CPU cores, stable internet

---

## 4. Data Specifications

### 4.1 Input
- **Audio**: WebM/MP3/WAV/M4A, 16kHz mono, 30s-10min
- **Resume**: PDF/DOC/DOCX/TXT, <10MB
- **Config**: JSON (role, experience, interview_round, language)

### 4.2 Output
```json
{
  "transcript": "string",
  "cs_score": 85.5,
  "cs_metrics": {},
  "cs_feedback": [],
  "tcs_score": 78.0,
  "tcs_band": "Good",
  "tcs_verdict": "string",
  "tcs_issues": [],
  "tcs_improvements": [],
  "final_score": 82.3,
  "placement_feedback": {}
}
```

### 4.3 Storage
- **Sessions**: ~100KB each, 24hr retention
- **Audio**: Temporary (auto-deleted after processing)

---

## 5. Integration & Testing

### 5.1 API Integration
- **Protocol**: HTTP/HTTPS with JSON
- **CORS**: Configurable origins
- **Versioning**: /api/v1 (future)

### 5.2 Testing Strategy
- **Unit**: pytest (>70% backend), Vitest (>60% frontend)
- **Integration**: FastAPI TestClient
- **E2E**: Playwright/Cypress (future)
- **Performance**: Load testing with Locust/k6

---

## 6. Deployment

### 6.1 Development
- **Backend**: Uvicorn dev server (port 8000, hot reload)
- **Frontend**: Vite dev server (port 5173, HMR)

### 6.2 Production
- **Backend**: Docker, Gunicorn + Uvicorn workers, Nginx reverse proxy
- **Frontend**: Static hosting (Vercel, Netlify, AWS S3 + CloudFront)
- **Cloud**: AWS, GCP, Azure support

---

## 7. Future Enhancements

### Features
- Video analysis (body language, eye contact, facial expressions)
- Multi-language support (Spanish, Hindi, etc.)
- Real-time streaming evaluation
- Performance tracking dashboard
- Mobile applications (iOS, Android)
- Team interview simulation

### Technical
- GPU acceleration
- Advanced caching
- ATS system integration
- Enhanced analytics

---

## Document Control

**Version**: 1.0 | **Date**: 2026-02-14 | **Status**: Active | **Next Review**: 2026-03-14
