# Tutor Agent - Complete Setup & Testing Guide

A step-by-step guide to get the Tutor Agent project running and test all endpoints with curl commands.

---

## 🚀 Step 1: Setup Backend Environment

### 1.1 Navigate to backend directory
```bash
cd /mnt/Storage/Projects/tutor_agent/backend
```

### 1.2 Create virtual environment
```bash
python3 -m venv venv
```

### 1.3 Activate virtual environment
```bash
source venv/bin/activate
```

### 1.4 Install dependencies
```bash
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

### 1.5 Create uploads directory
```bash
mkdir -p uploads
```

---

## 🐳 Step 2: Start Qdrant (Vector Database)

### 2.1 Start Qdrant in a separate terminal
```bash
docker run -p 6333:6333 qdrant/qdrant
```

**Expected output:** Qdrant will start listening on port 6333

---

## ⚙️ Step 3: Start Backend Server

### 3.1 In your backend terminal (with venv activated), run:
```bash
uvicorn main:app --reload
```

**Expected output:**
```
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Application startup complete
```

---

## ✅ Step 4: Verify Setup is Working

### 4.1 Health check
```bash
curl http://localhost:8000/health
```

**Expected response:**
```json
{"status":"healthy"}
```

### 4.2 Root endpoint
```bash
curl http://localhost:8000/
```

**Expected response:**
```json
{"message":"🎓 Agentic AI Tutor API","version":"1.0.0","docs":"/docs"}
```

---

## 📄 Step 5: Test Document Upload

### 5.1 Create a test document
```bash
echo "Python Programming Guide

Chapter 1: Introduction
- What is Python
- Why use Python
- Installation

Chapter 2: Variables and Data Types
- Variables
- Strings
- Numbers
- Lists" > sample.txt
```

### 5.2 Upload the document
```bash
curl -X POST -F "file=@sample.txt" http://localhost:8000/api/documents/upload
```

**Expected response:**
```json
{
  "document_id": "some-uuid",
  "filename": "sample.txt",
  "chunks_created": 5,
  "message": "Document processed successfully. 5 chunks created."
}
```

### 5.3 List uploaded documents
```bash
curl http://localhost:8000/api/documents/list
```

---

## 📚 Step 6: Parse and Manage Syllabus

### 6.1 Parse syllabus text
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "course_name": "Python 101",
    "syllabus_text": "Unit 1: Basics\n- Introduction\n- Variables\n- Data Types\n\nUnit 2: Functions\n- Definition\n- Parameters\n- Return Values"
  }' \
  http://localhost:8000/api/syllabus/parse
```

**Expected response:**
```json
{
  "syllabus_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "units": [
    {
      "unit": "Basics",
      "topics": ["Introduction", "Variables", "Data Types"]
    },
    {
      "unit": "Functions",
      "topics": ["Definition", "Parameters", "Return Values"]
    }
  ],
  "total_topics": 6
}
```

**Save the syllabus_id for next steps**

### 6.2 Get topics for a syllabus
```bash
# Replace SYLLABUS_ID with the ID from step 6.1
curl http://localhost:8000/api/syllabus/SYLLABUS_ID/topics
```

**Expected response:**
```json
{
  "topics": [
    {
      "id": "topic-id-1",
      "name": "Introduction",
      "unit": "Basics",
      "has_sufficient_content": false
    },
    ...
  ]
}
```

### 6.3 List all syllabi
```bash
curl http://localhost:8000/api/syllabus/list
```

---

## 📊 Step 7: Check Progress

### 7.1 Get progress statistics
```bash
curl http://localhost:8000/api/progress/stats
```

**Expected response:**
```json
{
  "user_id": "1",
  "topics_completed": 0,
  "total_topics": 0,
  "average_score": 0.0,
  "weak_areas": [],
  "strong_areas": [],
  "last_activity": null
}
```

---

## 📖 Step 8: Create Lesson Plan

### 8.1 Create lesson plan for syllabus
```bash
# Replace SYLLABUS_ID with your syllabus ID
curl -X POST http://localhost:8000/api/lessons/plan/SYLLABUS_ID
```

**Expected response:**
```json
{
  "plan_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "lessons": [...],
  "total_lessons": 6
}
```

---

## 🎓 Step 9: Interactive Teaching Session

### 9.1 Start a teaching session
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Python Variables",
    "user_message": "What is a variable and how do I use it?"
  }' \
  http://localhost:8000/api/lessons/teach
```

**Expected response:**
```json
{
  "session_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "message": "A variable is a named storage location...",
  "follow_up_question": "Can you give me an example?"
}
```

**Save the session_id for next steps**

### 9.2 Get session history
```bash
# Replace SESSION_ID with the ID from step 9.1
curl http://localhost:8000/api/lessons/session/SESSION_ID
```

---

## ✅ Step 10: Generate and Submit Quiz

### 10.1 Generate a quiz
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Python Variables",
    "num_questions": 3,
    "difficulty": "easy"
  }' \
  http://localhost:8000/api/quiz/generate
```

**Expected response:**
```json
{
  "quiz_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "topic": "Python Variables",
  "questions": [
    {
      "id": "q1",
      "text": "What is a variable?",
      "options": ["A", "B", "C", "D"]
    },
    ...
  ]
}
```

**Save the quiz_id for next step**

### 10.2 Submit quiz answers
```bash
# Replace QUIZ_ID with the ID from step 10.1
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "quiz_id": "QUIZ_ID",
    "answers": {"q1": "A", "q2": "B", "q3": "C"}
  }' \
  http://localhost:8000/api/quiz/submit
```

**Expected response:**
```json
{
  "quiz_id": "QUIZ_ID",
  "score": 66.67,
  "total_questions": 3,
  "correct_answers": 2,
  "feedback": [...]
}
```

### 10.3 Get quiz history
```bash
curl http://localhost:8000/api/quiz/history
```

---

## 🎨 Step 11: Access Interactive Documentation

### 11.1 Open Swagger UI
```
http://localhost:8000/docs
```
Browse and test all endpoints interactively!

### 11.2 Open ReDoc
```
http://localhost:8000/redoc
```
View detailed API documentation

---

## 📋 Quick Reference - All Curl Commands

```bash
# Health & Status
curl http://localhost:8000/health
curl http://localhost:8000/

# Documents
curl http://localhost:8000/api/documents/list
curl -X POST -F "file=@sample.txt" http://localhost:8000/api/documents/upload

# Syllabus
curl http://localhost:8000/api/syllabus/list
curl -X POST -H 'Content-Type: application/json' -d '{"course_name":"Course","syllabus_text":"..."}' http://localhost:8000/api/syllabus/parse
curl http://localhost:8000/api/syllabus/SYLLABUS_ID/topics

# Progress
curl http://localhost:8000/api/progress/stats

# Lessons
curl -X POST http://localhost:8000/api/lessons/plan/SYLLABUS_ID
curl -X POST -H 'Content-Type: application/json' -d '{"topic":"...","user_message":"..."}' http://localhost:8000/api/lessons/teach

# Quiz
curl -X POST -H 'Content-Type: application/json' -d '{"topic":"...","num_questions":3,"difficulty":"easy"}' http://localhost:8000/api/quiz/generate
curl http://localhost:8000/api/quiz/history
```

---

## 🔧 Troubleshooting

### Port Already in Use
```bash
# Find what's using port 8000
lsof -i :8000
# Kill the process
kill -9 <PID>
```

### Qdrant Connection Error
Ensure Qdrant is running:
```bash
docker run -p 6333:6333 qdrant/qdrant
```

### Virtual Environment Not Activated
```bash
source venv/bin/activate
```

### Module Import Errors
Reinstall requirements:
```bash
pip install -r requirements.txt --force-reinstall
```

---

## ✨ Success Checklist

- ✅ Virtual environment created and activated
- ✅ Dependencies installed
- ✅ Qdrant running (port 6333)
- ✅ Backend running (port 8000)
- ✅ Health check passes
- ✅ Can upload documents
- ✅ Can parse syllabus
- ✅ Can generate quizzes
- ✅ API docs accessible

---

## 📚 Additional Resources

- **API Documentation:** http://localhost:8000/docs
- **Backend Code:** `/mnt/Storage/Projects/tutor_agent/backend/`
- **Detailed Testing Guide:** `API_TESTING.md`

**Everything working? Congratulations! 🎉**
