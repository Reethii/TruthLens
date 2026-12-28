# TruthLens

### A Multimodal and Multilingual Framework for Broadcast Media Veracity and Bias Auditing

![Python](https://img.shields.io/badge/Python-Backend-blue)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-PyTorch-orange)
![Languages](https://img.shields.io/badge/Languages-English%20%26%20Kannada-purple)
![Project](https://img.shields.io/badge/VTU-Major%20Project-green)

## Overview

TruthLens is an AI-powered, multimodal and multilingual news intelligence framework designed to address misinformation, media bias and sensationalism in broadcast media.

Unlike conventional fact-checking systems that primarily analyse textual information, TruthLens integrates text, audio, video and visual information to provide evidence-based news verification.

The platform supports both English and Kannada and combines Natural Language Processing, Machine Learning, Computer Vision, Speech Recognition and information provenance analysis to promote media transparency and informed news consumption.

TruthLens follows an evidence-first approach and avoids generating definitive verdicts when sufficient supporting or contradicting evidence is unavailable.

![TruthLens Platform Overview](frontend/public/media/truthlens-platform-overview-poster.png)

---

## Problem Statement

The increasing spread of misinformation and biased reporting across television and digital news platforms makes it difficult for viewers to assess the reliability of information.

Existing fact-checking systems face several limitations:

- Dependence on text-based analysis.
- Limited support for regional Indian languages.
- Inadequate analysis of audio and visual information.
- Limited transparency in verification decisions.
- Difficulty in identifying source dependencies and differences in media narratives.

TruthLens addresses these challenges through an integrated, evidence-based, multimodal and multilingual verification framework.

---

## Project Objectives

- Develop a multilingual news analysis framework supporting English and Kannada.
- Integrate text, audio, image and video processing.
- Perform evidence-based claim verification.
- Analyse media framing and reporting patterns.
- Trace news provenance and independent reporting paths.
- Provide explainable verification results.
- Promote transparent and responsible news consumption.

---

## Key Features

| Module | Description |
|---|---|
| Dashboard | Provides an overview of news intelligence, investigations and system activity. |
| Live News | Collects English and Kannada news articles from configured RSS feeds with real-time updates. |
| Multimodal Verification | Verifies claims submitted as text, images, screenshots, videos or article URLs against stored published news. |
| Emotion Intelligence | Analyses textual emotion, vocal characteristics and visible facial-expression signals independently of truth verification. |
| Evidence Explorer | Allows users to search and inspect published news evidence, reference records and provenance information. |
| Information DNA | Traces story origins, source relationships, syndication and independent reporting paths. |
| Community Signals | Supports anonymous reporting of potential news leads with privacy and moderation safeguards. |
| Investigation History | Stores investigation results and provides access to previous verification reports. |
| System Health | Monitors database connectivity, RSS feeds, model availability and operational readiness. |
| Settings | Provides access to system configuration, privacy controls and capability information. |

---

## System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Multimodal Preprocessing]

    A1[Text] --> A
    A2[Images and Screenshots] --> A
    A3[Videos] --> A
    A4[Article URLs] --> A

    B --> C[OCR - EasyOCR]
    B --> D[Speech Recognition - Whisper]
    B --> E[Video Processing - OpenCV]

    C --> F[Extracted Claims]
    D --> F
    E --> F

    G[English and Kannada RSS Sources] --> H[Live News Ingestion]
    H --> I[(SQLite Published News Database)]

    F --> J[FastAPI Verification Engine]
    I --> J

    J --> K[Evidence-Based Verification Results]
    K --> L[React User Interface]

    I --> M[Information DNA]
    M --> L

    A --> N[Independent Emotion Analysis]
    N --> L

    K --> O[Investigation History]
```

### System Workflow

1. The user submits a text claim, image, video or article URL.
2. Relevant textual, audio and visual information is extracted.
3. The verification engine compares extracted claims with eligible published news stored in the database.
4. Duplicate reports, source dependencies and insufficient evidence are considered.
5. Verification results are presented along with relevant evidence and limitations.
6. Investigation results are stored for future reference.

Information DNA and Emotion Intelligence provide additional analysis separately from factual verification.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Languages | Python, JavaScript |
| Frontend | React 19, Vite, CSS |
| UI Libraries | Framer Motion, Recharts, Three.js, Lucide React |
| Backend | FastAPI, Uvicorn |
| Database | SQLite |
| Database Management | SQLAlchemy, Alembic |
| Machine Learning | PyTorch, Scikit-learn |
| Natural Language Processing | Multilingual MiniLM, Sentence Transformers |
| Speech Recognition | OpenAI Whisper |
| Optical Character Recognition | EasyOCR |
| Computer Vision | OpenCV, perceptual image hashing |
| Audio Processing | Librosa, FFmpeg |
| Graph Analysis | NetworkX, Node2Vec |
| Real-Time Communication | Server-Sent Events (SSE) |
| Testing | Pytest, Vitest |
| Version Control | Git, GitHub |

Some neural model components require optional dependencies and separately available model checkpoints.

---

## Research Methodology

The original research pipeline consists of the following stages:

### 1. Data Collection

Broadcast news segments were collected from English and Kannada television channels covering multiple real-world events.

### 2. Multimodal Preprocessing

- Audio extraction from broadcast videos.
- Speech-to-text transcription using Whisper.
- Keyframe extraction using OpenCV.
- News ticker and headline extraction using EasyOCR.

### 3. Multilingual Semantic Analysis

Multilingual MiniLM is used to represent English and Kannada content within a shared semantic space, enabling cross-lingual comparison and retrieval.

### 4. Claim Verification

Extracted claims are evaluated using evidence-based verification techniques. The research pipeline includes a Siamese multilingual claim verification model and an abstention mechanism.

The current application verifies claims against eligible published news stored in its database.

### 5. Media Bias and Framing Analysis

The research framework analyses reporting patterns using Entman's framing theory, claim contradiction rates and graph-based channel analysis.

### 6. Information Provenance

Information DNA analyses source relationships, story origins, syndication and independent reporting paths.

Provenance information provides context but does not independently establish whether a claim is true.

---

## Dataset

The original research corpus consists of:

| Dataset Attribute | Description |
|---|---:|
| Total Broadcast Segments | 72 |
| English Broadcast Segments | 40 |
| Kannada Broadcast Segments | 32 |
| News Channels | 8 |
| Events Covered | 10 |
| Extracted Keyframes | 2,256 |
| Extracted News Tickers | 2,256 |
| Total Broadcast Duration | Approximately 6.41 hours |

The repository includes dataset manifests, annotations, transcripts, research metadata and reference evidence.

For additional details, refer to the [Dataset Card and Reproducibility Documentation](DATA_CARD_AND_REPRODUCIBILITY.md).

---

## Research Results

The following results are reported in the original project research:

| Evaluation Metric | Reported Result |
|---|---:|
| Selective Claim Verification Accuracy | 92.42% |
| Claim Verification Coverage | 78.32% |
| Cross-Lingual Retrieval Recall@1 | 94.2% |
| Spearman Rank Correlation with MBFC Ratings | +0.8944 |

These results correspond to the original research corpus and evaluation methodology. They should not be interpreted as guaranteed accuracy for every real-world news claim or the latest application.

The expanded retrieval evaluation is documented separately in the dataset card.

---

## Project Structure

```text
TruthLens/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── services/
│   │   └── routers/
│   ├── alembic/
│   ├── tests/
│   ├── requirements.txt
│   ├── .env.example
│   └── run_server.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── data/
│   ├── annotations/
│   ├── benchmarks/
│   ├── labeled/
│   ├── factcheck_ground_truth/
│   └── dataset_manifest.csv
│
├── src/
│   ├── preprocessing/
│   ├── annotation/
│   ├── training/
│   ├── inference/
│   ├── clustering/
│   ├── graph/
│   └── validation/
│
├── docs/
├── experiments/
├── scripts/
├── deploy/
├── DATA_CARD_AND_REPRODUCIBILITY.md
└── README.md
```

---

## Installation and Local Setup

### Prerequisites

- Python 3.11 recommended
- Node.js and npm
- Git
- Internet connectivity for live RSS feeds
- Optional AI model dependencies and checkpoints for advanced analysis

Docker is not required for local execution.

### Step 1: Clone the Repository

```powershell
git clone https://github.com/Reethii/TruthLens.git
cd TruthLens
```

### Step 2: Set Up the Backend

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
```

### Step 3: Configure Environment Variables

```powershell
Copy-Item backend\.env.example backend\.env
```

Generate a secure secret key:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Open `backend/.env` and replace the placeholder `SECRET_KEY` with the generated value.

Optional API keys and model settings can also be configured in this file.

Do not upload the `.env` file or credentials to GitHub.

### Step 4: Initialize the Database

```powershell
cd backend
python -m alembic upgrade head
cd ..
```

### Step 5: Start the Backend Server

```powershell
python backend/run_server.py
```

Backend: http://127.0.0.1:8000

Swagger API Documentation: http://127.0.0.1:8000/docs

### Step 6: Start the Frontend

Open a second terminal from the project root:

```powershell
cd frontend
npm install
npx vite --host 127.0.0.1 --port 5173 --strictPort
```

Open the following URL in your browser:

**http://127.0.0.1:5173**

Keep both the frontend and backend servers running while using TruthLens.

A fresh installation starts with a local database. Allow the live news ingestion service to populate it before expecting database-backed verification results.

---

## Optional AI Model Setup

Install the additional libraries required for neural model, OCR and speech recognition capabilities:

```powershell
python -m pip install torch transformers sentence-transformers easyocr openai-whisper
```

Some capabilities require separately downloaded model weights.

For detailed configuration instructions, refer to:

[ClamAV and Model Setup Guide](docs/CLAMAV_AND_MODEL_SETUP_GUIDE.md)

The System Health page displays the availability of optional models and external services.

---

## API Endpoints

The backend exposes REST APIs using FastAPI.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Backend health and dependency status |
| GET | `/api/v1/news` | Retrieve live and cached news articles |
| GET | `/api/v1/live/events` | Real-time news event stream |
| POST | `/api/v1/multimodal/verify/text` | Verify textual claims |
| POST | `/api/v1/multimodal/verify/image` | Verify image and screenshot claims |
| POST | `/api/v1/multimodal/verify/video` | Analyse video claims |
| POST | `/api/v1/multimodal/verify/url` | Verify article or media URLs |
| POST | `/api/v1/emotion/text` | Analyse textual emotion |
| POST | `/api/v1/emotion/audio` | Analyse vocal signals |
| POST | `/api/v1/emotion/video` | Perform multimodal emotion analysis |
| GET | `/api/v1/evidence/explorer` | Explore evidence records |
| POST | `/api/v1/dna/trace` | Trace news provenance |
| GET | `/api/v1/system/status` | Retrieve system status |

Interactive API documentation is available through Swagger UI when the backend is running.

---

## Verification Outcomes

TruthLens uses an evidence-based verdict classification system:

- Supported by Database Reports
- Contradicted by Database Reports
- Mixed Database Evidence
- Insufficient Database Evidence
- Opinion / Not Objectively Verifiable
- Outdated or Missing Context

When sufficient relevant evidence is unavailable, the application returns an insufficient-evidence outcome rather than generating an unsupported verdict.

---

## Testing

### Backend Testing

```powershell
python -m pytest backend/tests/ -q
```

### Frontend Testing

```powershell
cd frontend
npm test -- --run
```

### Frontend Production Build

```powershell
npm run build
```

### Reliability Evaluation

From the project root:

```powershell
python experiments/evaluate_truthlens_28_reliability.py
```

The documented TruthLens 2.8 internal audit reports 66 successful backend tests, 8 successful frontend tests and a successful frontend production build.

Refer to the [Internal Audit Report](docs/TRUTHLENS_28_FINAL_DEVILS_ADVOCATE_REPORT.md) for evaluation details and limitations.

---

## Security and Privacy

- Secure environment variable configuration.
- File type and upload size validation.
- Protection against Server-Side Request Forgery (SSRF).
- Rate limiting and explicit CORS configuration.
- Privacy-aware community reporting.
- Quarantine-first handling of community attachments.
- Optional malware scanning using ClamAV.
- Transparent handling of unavailable evidence and model capabilities.

---

## Limitations

- Verification depends on the availability and quality of stored published news.
- Published reports may themselves contain errors or bias.
- Kannada speech recognition and OCR accuracy may vary depending on input quality.
- Advanced neural deepfake classification requires separately validated model weights.
- Emotion analysis does not determine factual accuracy or a person's psychological state.
- Large-scale independent bilingual human validation remains future work.
- Multi-worker production deployment requires additional infrastructure and validation.

TruthLens is an internally tested academic application intended to support evidence-based news analysis, not replace professional fact-checking or human judgement.

---

## Future Scope

- Extend support to additional Indian regional languages.
- Improve Kannada speech recognition and news ticker OCR.
- Integrate additional authentic evidence sources.
- Introduce multi-speaker diarization.
- Enhance neural deepfake detection and facial-landmark forensics.
- Optimize machine learning model performance using ONNX.
- Improve scalability and real-time processing capabilities.
- Conduct large-scale bilingual human-annotated evaluations.

---

## Conclusion

TruthLens provides an integrated approach to broadcast media veracity and bias auditing through multimodal and multilingual news analysis.

By combining text, audio and video processing with evidence-based verification and information provenance, the framework promotes transparent news analysis and responsible media consumption.

The project demonstrates the potential of Artificial Intelligence, Machine Learning and Natural Language Processing in addressing misinformation while recognizing the importance of evidence quality, uncertainty and human oversight.

---

## Project Team

| Team Member | Institution |
|---|---|
| Deepak MV | CMR Institute of Technology |
| Harini S | CMR Institute of Technology |
| R Pragna | CMR Institute of Technology |
| Reethi B Shetty | CMR Institute of Technology |

### Project Guide

**Dr. Senthil Velan S**  
Professor  
Department of Information Science and Engineering  
CMR Institute of Technology, Bengaluru

### Academic Information

- **Institution:** CMR Institute of Technology, Bengaluru
- **Department:** Information Science and Engineering
- **University:** Visvesvaraya Technological University (VTU), Belagavi
- **Project:** Major Project Phase-II

---

## References

1. Entman, R. M. (1993). Framing: Toward Clarification of a Fractured Paradigm.
2. Reimers, N., and Gurevych, I. (2020). Making Monolingual Sentence Embeddings Multilingual Using Knowledge Distillation.
3. Thorne, J., et al. (2018). FEVER: A Large-scale Dataset for Fact Extraction and VERification.
4. Radford, A., et al. (2023). Robust Speech Recognition via Large-Scale Weak Supervision.
5. Grover, A., and Leskovec, J. (2016). node2vec: Scalable Feature Learning for Networks.

---

## Repository

[TruthLens — GitHub Repository](https://github.com/Reethii/TruthLens)

Developed as an academic major project by the Department of Information Science and Engineering, CMR Institute of Technology, Bengaluru.

**TruthLens — Towards transparent, evidence-driven and informed news consumption.**