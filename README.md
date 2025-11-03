# 📚 Tutor Agent - AI-Powered Intelligent Tutoring System

An AI-driven autonomous learning platform that intelligently maps study materials to syllabus topics, generates personalized lessons, creates quizzes, and tracks your learning progress.

---

## 🎯 Quick Start (3 Steps)

### 1️⃣ Start Vector Database
```bash
docker run -p 6333:6333 qdrant/qdrant
```

### 2️⃣ Start API Server
```bash
cd backend
source venv/bin/activate
uvicorn main:app --reload
```

### 3️⃣ Test It Works
```bash
curl http://localhost:8000/health
```

✅ **Done!** Your API is running on `http://localhost:8000`

---

## � Complete Workflow

### Step 1: Upload Course Material
```bash
echo "Chapter 1: Python Basics
Variables, Data Types, Loops" > course.txt

curl -X POST -F "file=@course.txt" \
  http://localhost:8000/api/documents/upload
```

### Step 2: Parse Syllabus
```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{
    "course_name": "Python 101",
    "syllabus_text": "Unit 1: Basics\n- Variables\n- Data Types\n\nUnit 2: Advanced\n- Functions"
  }' \
  http://localhost:8000/api/syllabus/parse
```

### Step 3: Map Topics to Content
```bash
curl -X POST http://localhost:8000/api/syllabus/{id}/map
```

### Step 4: Generate Quiz
```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{
    "topic": "Python Variables",
    "num_questions": 5,
    "difficulty": "medium"
  }' \
  http://localhost:8000/api/quiz/generate
```

### Step 5: Start Teaching Session
```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{
    "topic": "Python Variables",
    "user_message": "What is a variable?"
  }' \
  http://localhost:8000/api/lessons/teach
```

### Step 6: Check Progress
```bash
curl http://localhost:8000/api/progress/stats
```

---

## 🌟 Key Features

✅ **Document Upload** - PDF, DOCX, TXT support  
✅ **Smart Parsing** - Automatic syllabus extraction  
✅ **Vector Search** - Semantic content matching  
✅ **AI Teaching** - Interactive lesson generation  
✅ **Quiz Generation** - Adaptive difficulty levels  
✅ **Progress Tracking** - Real-time learning analytics  
✅ **No API Quota Issues** - Uses local embeddings  
✅ **RESTful API** - Complete documentation at `/docs`

---

## �️ Technology Stack

| Layer | Technology | Details |
|-------|-----------|---------|
| **API** | FastAPI | ≥0.109.0 |
| **Server** | Uvicorn | ≥0.27.0 |
| **Database** | SQLite + SQLAlchemy | ≥2.0.25 |
| **Vector DB** | Qdrant | Running in Docker |
| **Embeddings** | SentenceTransformer | all-MiniLM-L6-v2 (384-dim) |
| **LLM** | Google Gemini | For teaching & quiz generation |
| **Document Processing** | PyMuPDF, pdfplumber | Multi-format support |

---

## 📁 Project Structure

```
tutor_agent/
├── backend/
│   ├── api/                    # REST API endpoints
│   │   ├── documents.py        # Upload & manage documents
│   │   ├── syllabus.py         # Parse & structure syllabi
│   │   ├── lessons.py          # Generate & teach lessons
│   │   ├── quiz.py             # Create & evaluate quizzes
│   │   └── progress.py         # Track learning progress
│   ├── agents/                 # AI Agents
│   │   └── agents.py           # Planner, Teacher, Quiz, Evaluator
│   ├── database/               # Data Layer
│   │   ├── db.py               # Database connection
│   │   └── models.py           # SQLAlchemy models
│   ├── ingestion/              # Document Processing
│   │   ├── document_processor.py
│   │   └── syllabus_parser.py
│   ├── vectorstore/            # Vector Operations
│   │   └── qdrant_client.py    # Semantic search
│   ├── main.py                 # FastAPI application
│   ├── config.py               # Configuration
│   └── requirements.txt         # Dependencies
├── frontend/                   # React UI (React + Vite)
├── docs/                       # Documentation
└── README.md
```

---

## � API Endpoints

### 📄 Documents
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/documents/upload` | Upload document |
| GET | `/api/documents/list` | List all documents |
| DELETE | `/api/documents/{id}` | Delete document |

### 📚 Syllabi
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/syllabus/parse` | Parse new syllabus |
| GET | `/api/syllabus/list` | List syllabi |
| GET | `/api/syllabus/{id}/topics` | Get topics |
| POST | `/api/syllabus/{id}/map` | Map to content |

### 🎓 Lessons
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/lessons/plan/{id}` | Generate lesson plan |
| POST | `/api/lessons/teach` | Interactive teaching |
| GET | `/api/lessons/session/{id}` | Session history |

### ❓ Quizzes
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/quiz/generate` | Create quiz |
| POST | `/api/quiz/submit` | Submit answers |
| GET | `/api/quiz/history` | Quiz history |

### 📊 Progress & Health
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/progress/stats` | Learning statistics |
| GET | `/health` | Health check |
| GET | `/docs` | Interactive API docs (Swagger) |
| GET | `/redoc` | ReDoc documentation |

---

## ⚙️ Configuration

### Environment Variables (.env)
```bash
# Gemini API (for teaching & quizzes, not embeddings)
GEMINI_API_KEY=your-api-key-here

# Vector Database
QDRANT_URL=http://localhost:6333

# SQLite Database
DATABASE_URL=sqlite:///./tutor_agent.db

# Debug mode
DEBUG=True
HOST=0.0.0.0
PORT=8000
```

### Backend Settings (config.py)
```python
# Embedding Model (FREE, LOCAL - No API quotas!)
embedding_model = "all-MiniLM-L6-v2"
vector_size = 384

# Vector Search
collection_name = "documents"
similarity_threshold = 0.2

# Document Chunking
chunk_size = 400
chunk_overlap = 50
```

---

## 🧪 Testing

### Interactive Testing
Open in browser:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Curl Testing
```bash
# Health check
curl http://localhost:8000/health

# List documents
curl http://localhost:8000/api/documents/list

# List syllabi
curl http://localhost:8000/api/syllabus/list

# Progress stats
curl http://localhost:8000/api/progress/stats
```

### Full Test Suite
```bash
cd backend
bash CURL_TESTING_GUIDE.sh
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Qdrant not connecting** | `docker run -p 6333:6333 qdrant/qdrant` |
| **Port 8000 in use** | `lsof -i :8000` then `kill -9 <PID>` |
| **No content found in search** | See `DEBUG_CONTENT_SEARCH.md` |
| **API key errors** | Add GEMINI_API_KEY to `.env` |
| **Module not found errors** | Activate venv: `source backend/venv/bin/activate` |

---

## 📚 Important Documentation

| File | Purpose |
|------|---------|
| `SETUP_AND_TEST.md` | Complete setup guide with testing |
| `QUICK_START.md` | Quick reference |
| `GEMINI_QUOTA_SOLUTION.md` | How we eliminated API quota issues |
| `DEBUG_CONTENT_SEARCH.md` | Debugging vector search |
| `FIX_APPLIED.md` | Latest fixes and improvements |
| `backend/API_TESTING.md` | All curl commands |
| `backend/CURL_TESTING_GUIDE.sh` | Automated curl tests |

---

## 🚀 Common Tasks

### Upload and Process a Document
```bash
curl -X POST -F "file=@textbook.pdf" \
  http://localhost:8000/api/documents/upload
```

### Create a Course Syllabus
```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{
    "course_name": "Introduction to Python",
    "syllabus_text": "Unit 1: Basics..."
  }' \
  http://localhost:8000/api/syllabus/parse
```

### Generate a Quiz
```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{
    "topic": "Variables and Data Types",
    "num_questions": 5,
    "difficulty": "medium"
  }' \
  http://localhost:8000/api/quiz/generate
```

### Get Learning Statistics
```bash
curl http://localhost:8000/api/progress/stats
```

---

## 🔑 Why This Approach?

### ✨ No API Quota Issues
We use **local SentenceTransformer embeddings** instead of Gemini API. This means:
- Zero quota restrictions
- Faster processing
- 100% free
- Works offline

**See `GEMINI_QUOTA_SOLUTION.md` for full details.**

### 📊 Smart Vector Search
- Semantic understanding of content
- Automatic topic-to-content mapping
- Relevance scoring
- Optimized thresholds for local embeddings

### 🤖 Multi-Agent Architecture
- **Planner Agent**: Generates lesson structures
- **Teaching Agent**: Provides explanations
- **Quiz Agent**: Creates adaptive quizzes
- **Evaluator Agent**: Assesses performance

---

## 💡 Tips

1. **Always start Qdrant first** - Backend needs it to initialize
2. **Use `/docs` for API exploration** - Interactive testing without curl
3. **Check `DEBUG_CONTENT_SEARCH.md`** - If search returns no results
4. **Monitor terminal output** - Backend logs show what's happening
5. **Verify with `/health`** - Quick connection check

---

## 📞 Support

- **Full API Documentation**: http://localhost:8000/docs
- **Backend Location**: `/mnt/Storage/Projects/tutor_agent/backend/`
- **Database File**: `backend/tutor_agent.db`
- **Configuration**: `backend/config.py`
- **Vector DB Console**: http://localhost:6333/dashboard

---

## 🎉 You're Ready!

Everything is set up and ready to use. Start uploading documents and creating lessons!

**Happy Learning!** 🚀

### Next Steps:
1. ✅ Start Qdrant: `docker run -p 6333:6333 qdrant/qdrant`
2. ✅ Start Backend: `cd backend && source venv/bin/activate && uvicorn main:app --reload`
3. ✅ Visit http://localhost:8000/docs
4. ✅ Upload your first document!

---

## 📝 License

MIT License

## 🤝 Contributing

Contributions welcome! Please open an issue or pull request.
