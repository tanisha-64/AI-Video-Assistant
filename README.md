# 🎬 AI Video Intelligence Platform

An end-to-end AI-powered platform that transforms YouTube videos, meetings, lectures, podcasts, and local media files into structured knowledge using Speech Recognition, Large Language Models, and Retrieval-Augmented Generation (RAG).

The platform automatically downloads or processes media, generates transcripts, creates intelligent summaries, extracts action items and key decisions, and enables conversational question answering over the content.

---

# 🚀 Features

## 📥 Multi-Source Input

- YouTube Videos
- YouTube Shorts
- Podcasts
- Local Video Files
  - MP4
  - MKV
  - MOV
  - AVI
  - WEBM
- Local Audio Files
  - MP3
  - WAV
  - M4A
  - FLAC
  - OGG

---

## 🎙 Speech Recognition

- Whisper-based transcription
- Automatic language detection
- English & Hinglish support
- Long audio chunking
- Timestamp-aware transcription

---

## 📝 Intelligent Summarization

Generate:

- Executive Summary
- Detailed Summary
- Bullet Summary
- Key Insights
- Meeting Minutes
- Action Items
- Key Decisions
- Open Questions

---

## 🧠 Retrieval-Augmented Generation (RAG)

- ChromaDB Vector Store
- Semantic Search
- Context-aware Question Answering
- Conversational Memory
- Intelligent Retrieval Pipeline

Example Questions:

- What were the main decisions?
- Who is responsible for each task?
- Summarize the discussion.
- What deadlines were mentioned?

---

## 📤 Export

- Transcript
- Summary
- Action Items
- Meeting Notes

---

## 🎨 Modern Interface

- Streamlit Dashboard
- Live Processing Status
- Interactive Chat
- Professional UI
- Responsive Layout

---

# 🏗 Project Architecture

```
                User Input
                     │
      ┌──────────────┼──────────────┐
      │              │              │
  YouTube URL    Video File     Audio File
      │              │              │
      └──────────────┼──────────────┘
                     │
            Audio Extraction
                     │
              Audio Processing
                     │
             Whisper Transcription
                     │
                Text Chunking
                     │
              Vector Embeddings
                     │
               ChromaDB Storage
                     │
        ┌────────────┴────────────┐
        │                         │
   AI Summarization         RAG Question Answering
        │                         │
        └────────────┬────────────┘
                     │
                Final Results
```

---

# 📂 Project Structure

```
AI-Video-Assistant
│
├── app.py
├── requirements.txt
├── README.md
│
├── core
│   ├── extractor.py
│   ├── transcriber.py
│   ├── summarizer.py
│   ├── rag_engine.py
│   └── vector_store.py
│
├── utils
│   └── audio_processor.py
│
├── downloads
├── transcripts
├── summaries
├── vectorstore
└── assets
```

---

# ⚙ Tech Stack

### Frontend

- Streamlit

### Backend

- Python

### Speech Recognition

- OpenAI Whisper

### Large Language Model

- Mistral AI

### Retrieval

- LangChain

### Vector Database

- ChromaDB

### Embeddings

- Sentence Transformers

### Media Processing

- yt-dlp
- FFmpeg
- PyDub

---

# 🧩 Pipeline

```
Input

↓

Download / Upload

↓

Audio Extraction

↓

Whisper

↓

Transcript

↓

Chunking

↓

Embeddings

↓

Vector Database

↓

Summary

↓

Action Items

↓

Question Answering
```

---

# 🛠 Installation

Clone Repository

```bash
git clone https://github.com/<username>/AI-Video-Assistant.git
```

Move into project

```bash
cd AI-Video-Assistant
```

Create Virtual Environment

```bash
python -m venv .venv
```

Activate

Linux/macOS

```bash
source .venv/bin/activate
```

Windows

```bash
.venv\Scripts\activate
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Run

```bash
streamlit run app.py
```

---

# 🔑 Environment Variables

Create a `.env` file

```
MISTRAL_API_KEY=YOUR_API_KEY
```

---

# 💡 Future Improvements

- Speaker Diarization
- Real-time Meeting Processing
- Live YouTube Streaming
- PDF Report Generation
- DOCX Export
- Multi-language Translation
- OCR from Slides
- Playlist Processing
- Hybrid Search
- Docker Deployment
- Cloud Storage Support

---

# 🎯 Applications

- Meeting Intelligence
- Lecture Summarization
- Podcast Analysis
- Interview Review
- Research Videos
- Educational Content
- Team Collaboration
- Knowledge Management

---

# 📈 Skills Demonstrated

- Artificial Intelligence
- Large Language Models
- Retrieval-Augmented Generation
- Natural Language Processing
- Speech Recognition
- Semantic Search
- Vector Databases
- Prompt Engineering
- Full Stack AI Development
- Streamlit
- Python

---

# 📄 License

This project is licensed under the MIT License.

---

# 👩‍💻 Author

**Tanisha Gupta**

AI & Machine Learning Engineer

GitHub: https://github.com/tanisha-64

LinkedIn: https://linkedin.com/in/tanishagupta71
