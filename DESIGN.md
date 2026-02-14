# System Design Document
**AI Soft Skills Interview Coach** | Competition Edition

---

## Architecture Overview

```
┌──────────────┐
│   Frontend   │  React + TypeScript + Vite
│  (Port 5173) │
└──────┬───────┘
       │ HTTP/JSON
       ▼
┌──────────────┐
│   Backend    │  FastAPI + Python 3.10
│  (Port 8000) │
└──────┬───────┘
       │
       ├──► Audio Processing (Whisper + Librosa)
       ├──► NLP Analysis (Spacy + Transformers)
       ├──► Scoring Engine (CS + TCS)
       └──► LLM Service (Local/AWS Bedrock)
```

---

## Complete System Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        USER JOURNEY                                 │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐
│     User     │
│  Opens App   │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────┐
│  Step 1: Configure Interview    │
│  • Select Role                  │
│  • Choose Experience Level      │
│  • Pick Interview Type          │
└──────────────┬──────────────────┘
               │
               ▼  POST /generate-questions
       ┌───────────────┐
       │  Backend API  │
       └───────┬───────┘
               │
               ▼
       ┌───────────────┐
       │  LLM Service  │
       │ Generate 5-10 │
       │   Questions   │
       └───────┬───────┘
               │
               ▼
┌──────────────────────────────────┐
│  Step 2: Answer Questions        │
│  • View Question                 │
│  • Record Audio (MediaRecorder)  │
│  • Submit Response               │
└──────────────┬───────────────────┘
               │
               ▼  POST /evaluate (multipart)
       ┌────────────────┐
       │  Audio Upload  │
       │   +Questions   │
       └────────┬───────┘
                │
                ▼
┌───────────────────────────────────────────────┐
│          BACKEND PROCESSING PIPELINE          │
├───────────────────────────────────────────────┤
│                                               │
│  ┌─────────────┐                             │
│  │ Temp Save   │                             │
│  │ Audio File  │                             │
│  └──────┬──────┘                             │
│         │                                     │
│         ▼                                     │
│  ┌──────────────────┐                        │
│  │ Audio Processing │                        │
│  │ • Convert 16kHz  │                        │
│  │ • Extract MFCC   │                        │
│  └────────┬─────────┘                        │
│           │                                   │
│           ▼                                   │
│  ┌─────────────────────────────────────┐     │
│  │   PARALLEL PROCESSING (async)       │     │
│  │                                     │     │
│  │  ┌──────────────┐  ┌─────────────┐ │     │
│  │  │   Whisper    │  │   Librosa   │ │     │
│  │  │ Transcribe   │  │ Pitch/Energy│ │     │
│  │  └──────┬───────┘  └──────┬──────┘ │     │
│  │         │                 │        │     │
│  │         └────────┬────────┘        │     │
│  │                  ▼                 │     │
│  │         ┌────────────────┐         │     │
│  │         │   Transcript   │         │     │
│  │         └────────┬───────┘         │     │
│  │                  │                 │     │
│  └──────────────────┼─────────────────┘     │
│                     │                       │
│        ┌────────────┼────────────┐          │
│        │            │            │          │
│        ▼            ▼            ▼          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │   NLP   │  │  Audio  │  │   LLM   │    │
│  │Analysis │  │Analysis │  │Evaluate │    │
│  │         │  │         │  │         │    │
│  │• Fillers│  │• Pitch  │  │• TCS    │    │
│  │• Hedges │  │• Energy │  │• Verdict│    │
│  │• Pace   │  │• MFCC   │  │• Issues │    │
│  └────┬────┘  └────┬────┘  └────┬────┘    │
│       │            │            │          │
│       └────────────┼────────────┘          │
│                    │                       │
│                    ▼                       │
│          ┌──────────────────┐              │
│          │  Scoring Engine  │              │
│          │                  │              │
│          │  CS = Σ weights  │              │
│          │  TCS = LLM score │              │
│          │  Final = blend   │              │
│          └─────────┬────────┘              │
│                    │                       │
│                    ▼                       │
│          ┌──────────────────┐              │
│          │  Aggregation     │              │
│          │  Service         │              │
│          │  • Combine all   │              │
│          │  • Placement tip │              │
│          └─────────┬────────┘              │
│                    │                       │
└────────────────────┼───────────────────────┘
                     │
                     ▼
           ┌──────────────────┐
           │   JSON Response  │
           │  • Transcript    │
           │  • CS Score      │
           │  • TCS Score     │
           │  • Final Score   │
           │  • Feedback      │
           └─────────┬────────┘
                     │
                     ▼
┌────────────────────────────────────┐
│  Step 3: View Results Dashboard   │
│  • Score Breakdown                 │
│  • Detailed Feedback               │
│  • Improvement Suggestions         │
│  • Placement Readiness Insights    │
└────────────────────────────────────┘
```

---

## Component Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                    FRONTEND LAYER                             │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐        │
│  │   Landing   │  │  Interview  │  │   Results    │        │
│  │    Page     │→ │    Page     │→ │   Dashboard  │        │
│  └─────────────┘  └─────────────┘  └──────────────┘        │
│         │               │                   │                │
│         └───────────────┼───────────────────┘                │
│                         │                                    │
│                    Axios Client                              │
└─────────────────────────┼────────────────────────────────────┘
                          │ HTTP/JSON
                          │
┌─────────────────────────┼────────────────────────────────────┐
│                    API LAYER (FastAPI)                        │
├─────────────────────────┼────────────────────────────────────┤
│                         │                                    │
│  ┌─────────────────────────────────────────────────┐        │
│  │            main.py (App Entry)                  │        │
│  └────────┬────────────────────────┬────────────────┘        │
│           │                        │                         │
│  ┌────────▼────────┐      ┌────────▼──────────┐            │
│  │ /generate-      │      │ /evaluate         │            │
│  │  questions      │      │                   │            │
│  └────────┬────────┘      └────────┬──────────┘            │
└───────────┼──────────────────────────┼─────────────────────┘
            │                          │
            │                          │
┌───────────┼──────────────────────────┼─────────────────────┐
│      SERVICE LAYER                   │                      │
├───────────┼──────────────────────────┼─────────────────────┤
│           │                          │                      │
│  ┌────────▼────────┐        ┌────────▼─────────────┐       │
│  │ Question Service│        │Interview Evaluator   │       │
│  │  • Build prompt │        │  • Orchestrate flow  │       │
│  │  • Call LLM     │        │  • Coordinate modules│       │
│  │  • Parse JSON   │        │  • Aggregate results │       │
│  └─────────────────┘        └──┬─────┬─────┬───────┘       │
│                                 │     │     │               │
│                    ┌────────────┘     │     └──────────┐    │
│                    │                  │                │    │
│           ┌────────▼────────┐  ┌──────▼──────┐  ┌─────▼────┐
│           │  CS Engine      │  │ TCS Service │  │Placement │
│           │  • NLP signals  │  │ • LLM eval  │  │ Service  │
│           │  • Audio feat.  │  │ • Scoring   │  │          │
│           │  • Compute CS   │  │             │  │          │
│           └─────────────────┘  └─────────────┘  └──────────┘
└────────────────────────────────────────────────────────────┘
            │                          │
            │                          │
┌───────────┼──────────────────────────┼─────────────────────┐
│      CORE MODULES                    │                      │
├───────────┼──────────────────────────┼─────────────────────┤
│           │                          │                      │
│  ┌────────▼──────┐  ┌────────▼──────┐  ┌──────────────┐   │
│  │ LLM Runner    │  │Transcriber    │  │  NLP Utils   │   │
│  │• Model loader │  │• Whisper API  │  │• Spacy       │   │
│  │• Prompt build │  │• Audio preproc│  │• Pattern det │   │
│  │• Inference    │  │               │  │              │   │
│  └───────────────┘  └───────────────┘  └──────────────┘   │
│                                                            │
│  ┌────────────────┐  ┌────────────────┐  ┌─────────────┐ │
│  │ Audio Utils    │  │ Pitch Analysis │  │ Linguistics │ │
│  │• Load/convert  │  │• Librosa MFCC  │  │• Signals    │ │
│  │• Feature ext.  │  │• Energy calc   │  │• Detection  │ │
│  └────────────────┘  └────────────────┘  └─────────────┘ │
└────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

```
┌──────────┐
│  INPUT   │
└────┬─────┘
     │
     ▼
┌────────────────────┐
│ Audio File Upload  │
│ + Questions Array  │
└─────────┬──────────┘
          │
          ▼
    ┏━━━━━━━━━━━━━━━━━━━┓
    ┃  TRANSFORMATION   ┃
    ┗━━━━━━━━┬━━━━━━━━━━┛
             │
    ┌────────▼────────┐
    │ Audio → WAV     │
    │ 16kHz, Mono     │
    └────────┬────────┘
             │
             ├─────────────────────────┐
             │                         │
    ┌────────▼────────┐       ┌────────▼────────┐
    │   Transcription │       │ Feature Extract │
    │   (Text Output) │       │ (MFCC, Pitch)   │
    └────────┬────────┘       └────────┬────────┘
             │                         │
             └───────────┬─────────────┘
                         │
                ┌────────▼────────┐
                │  Text + Audio   │
                │    Features     │
                └────────┬────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
    ┌─────▼─────┐  ┌─────▼─────┐  ┌────▼────┐
    │    NLP    │  │   Audio   │  │   LLM   │
    │  Analysis │  │  Analysis │  │  Eval   │
    └─────┬─────┘  └─────┬─────┘  └────┬────┘
          │              │              │
          └──────────────┼──────────────┘
                         │
                ┌────────▼────────┐
                │   AGGREGATION   │
                │                 │
                │  CS × 0.4 +     │
                │  TCS × 0.6      │
                └────────┬────────┘
                         │
                         ▼
                  ┌─────────────┐
                  │   OUTPUT    │
                  │  JSON with  │
                  │  Scores +   │
                  │  Feedback   │
                  └─────────────┘
```

**Communication Score (CS)** - 0-100
- Confidence: 30% (hedging, ownership)
- Delivery: 25% (fillers, pace 100-180 WPM)
- Engagement: 20% (sentiment, pitch)
- Clarity: 25% (structure, articulation)

**Technical Correctness (TCS)** - 0-100
- Relevance: 30%
- Accuracy: 35%
- Depth: 20%
- Communication: 15%

---

## API Endpoints

**POST /api/interview/generate-questions**
```json
Request: {"role": "Backend Dev", "experience": "1-3 Years"}
Response: {"questions": [{"text": "...", "difficulty": "medium"}]}
```

**POST /api/interview/evaluate**
```bash
Input: audio file + questions array
Output: {transcript, cs_score, tcs_score, final_score, feedback}
```

---

## Technology Stack

**Backend:** FastAPI, PyTorch, Faster-Whisper, Spacy, Librosa  
**Frontend:** React 18, TypeScript, Shadcn/ui, Tailwind  
**AI Models:** Whisper (transcription), DistilBERT (sentiment), Local LLM (evaluation)  
**Optional:** AWS Bedrock (Claude 3.5), Firebase Firestore

---

## Data Models

```python
class EvaluationResult(BaseModel):
    transcript: str
    cs_score: float         # Communication (0-100)
    cs_metrics: Dict        # {filler_count, wpm, pause_count}
    cs_feedback: List[str]
    tcs_score: float        # Technical (0-100)
    tcs_band: str           # Excellent/Good/Fair/Needs Improvement
    tcs_verdict: str
    tcs_issues: List[str]
    tcs_improvements: List[str]
    final_score: float      # Weighted average
    placement_feedback: Dict
```

---


**Scaling:** Stateless API + model caching + load balancing

---

## Security
- CORS policy, input validation (Pydantic)
- File size limits (50MB), temp storage cleanup
- Local LLM execution (no external API calls)

---


