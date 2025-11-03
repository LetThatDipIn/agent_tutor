# 🧪 Complete Testing Guide for Tutor Agent

This guide provides comprehensive testing procedures to verify all features of the Tutor Agent system.

---

## 🚀 Pre-Testing Checklist

Before running tests, ensure:

- [x] **Qdrant is running**: `docker run -p 6333:6333 qdrant/qdrant`
- [x] **Backend is running**: `cd backend && source venv/bin/activate && uvicorn main:app --reload`
- [x] **Port 8000 is accessible**: `curl http://localhost:8000/health`
- [x] **Port 6333 is accessible**: `curl http://localhost:6333/health`

---

## 🧪 Test Suite 1: Health & Status Checks

### Test 1.1: API Health Check
```bash
curl http://localhost:8000/health
```
**Expected Response**: `{"status": "healthy"}`
**Status**: ✅ Pass / ❌ Fail

### Test 1.2: API Info
```bash
curl http://localhost:8000/
```
**Expected Response**: JSON with API version and info
**Status**: ✅ Pass / ❌ Fail

### Test 1.3: Qdrant Health
```bash
curl http://localhost:6333/health
```
**Expected Response**: JSON with Qdrant status
**Status**: ✅ Pass / ❌ Fail

---

## 🧪 Test Suite 2: Document Management

### Test 2.1: Upload Text Document
```bash
echo "Python is a high-level programming language.
Variables are containers for storing data values.
Data types include integers, floats, and strings." > test_doc.txt

curl -X POST \
  -F "file=@test_doc.txt" \
  http://localhost:8000/api/documents/upload
```
**Expected**: Document ID, number of chunks created (should be 1-2)
**Success Criteria**: 
- ✅ Returns 200 status
- ✅ Contains `document_id`
- ✅ Contains `chunks_created` > 0

### Test 2.2: List Documents
```bash
curl http://localhost:8000/api/documents/list
```
**Expected**: Array of documents including the one just uploaded
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Array contains at least 1 document
- ✅ Document has `id`, `filename`, `upload_date`

### Test 2.3: Upload PDF Document
```bash
# Note: You need an actual PDF file for this
curl -X POST \
  -F "file=@sample.pdf" \
  http://localhost:8000/api/documents/upload
```
**Expected**: Document processed with multiple chunks
**Success Criteria**:
- ✅ Returns 200 status
- ✅ `chunks_created` > 1

---

## 🧪 Test Suite 3: Syllabus Management

### Test 3.1: Parse Syllabus
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "course_name": "Introduction to Python",
    "syllabus_text": "Unit 1: Fundamentals\n- Introduction to Python\n- Variables and Data Types\n- Operators and Expressions\n\nUnit 2: Control Flow\n- If Statements\n- Loops\n- Functions"
  }' \
  http://localhost:8000/api/syllabus/parse
```
**Expected**: Syllabus ID and parsed topics
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains `syllabus_id`
- ✅ Contains `units` array
- ✅ Contains `topics` array with extracted topics

**Sample Response:**
```json
{
  "syllabus_id": "abc-123-def-456",
  "units": [
    {
      "unit_name": "Unit 1: Fundamentals",
      "topics": ["Introduction to Python", "Variables and Data Types", ...]
    }
  ],
  "total_topics": 6
}
```

### Test 3.2: List Syllabi
```bash
curl http://localhost:8000/api/syllabus/list
```
**Expected**: Array of syllabi
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Array contains the syllabus created in Test 3.1
- ✅ Each entry has `id`, `course_name`, `created_date`

### Test 3.3: Get Topics for Syllabus
```bash
# Replace {syllabus_id} with the ID from Test 3.1
curl http://localhost:8000/api/syllabus/abc-123-def-456/topics
```
**Expected**: List of topics for the syllabus
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Returns array of topics
- ✅ Each topic has `id`, `name`, `unit`

### Test 3.4: Map Topics to Content
```bash
curl -X POST \
  http://localhost:8000/api/syllabus/abc-123-def-456/map
```
**Expected**: Mapping results showing which topics have content
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Shows mapping of topics to documents
- ✅ Indicates found/not found for each topic

---

## 🧪 Test Suite 4: Lesson Planning

### Test 4.1: Generate Lesson Plan
```bash
curl -X POST \
  http://localhost:8000/api/lessons/plan/abc-123-def-456
```
**Expected**: Structured lesson plan for all topics
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains lesson structure
- ✅ Each lesson has objectives and content

---

## 🧪 Test Suite 5: Teaching Sessions

### Test 5.1: Start Teaching Session
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Variables and Data Types",
    "user_message": "What is a variable?"
  }' \
  http://localhost:8000/api/lessons/teach
```
**Expected**: Teaching response with explanation
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains `response` field with explanation
- ✅ Response is relevant to the topic
- ✅ Response is not "No content found"

**Sample Response:**
```json
{
  "session_id": "session-123",
  "topic": "Variables and Data Types",
  "response": "A variable is a named container that stores a data value...",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Test 5.2: Follow-up Question in Session
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Variables and Data Types",
    "user_message": "Can a variable change its type?"
  }' \
  http://localhost:8000/api/lessons/teach
```
**Expected**: Response explaining type flexibility
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Provides relevant answer
- ✅ Adapts to follow-up question

---

## 🧪 Test Suite 6: Quiz Generation

### Test 6.1: Generate Quiz
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Variables and Data Types",
    "num_questions": 3,
    "difficulty": "easy"
  }' \
  http://localhost:8000/api/quiz/generate
```
**Expected**: Quiz with specified number of questions
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains `quiz_id`
- ✅ Contains array of questions
- ✅ Each question has `id`, `text`, `options`, `difficulty`
- ✅ Number of questions matches requested (3)

**Sample Response:**
```json
{
  "quiz_id": "quiz-123",
  "topic": "Variables and Data Types",
  "difficulty": "easy",
  "questions": [
    {
      "id": "q1",
      "text": "What is a variable?",
      "options": ["A", "B", "C", "D"],
      "difficulty": "easy"
    }
  ]
}
```

### Test 6.2: Generate Medium Difficulty Quiz
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "topic": "Operators and Expressions",
    "num_questions": 5,
    "difficulty": "medium"
  }' \
  http://localhost:8000/api/quiz/generate
```
**Expected**: 5 questions at medium difficulty
**Success Criteria**:
- ✅ Returns 200 status
- ✅ 5 questions generated
- ✅ Questions are appropriate difficulty

### Test 6.3: Submit Quiz Answers
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "quiz_id": "quiz-123",
    "answers": {
      "q1": "A",
      "q2": "B",
      "q3": "C"
    }
  }' \
  http://localhost:8000/api/quiz/submit
```
**Expected**: Evaluation results with score
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains `score` (0-100)
- ✅ Contains feedback for each question
- ✅ Shows correct vs. submitted answers

### Test 6.4: Quiz History
```bash
curl http://localhost:8000/api/quiz/history
```
**Expected**: List of past quizzes
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains quiz from Test 6.3
- ✅ Each entry shows topic, score, date

---

## 🧪 Test Suite 7: Progress Tracking

### Test 7.1: Get Progress Statistics
```bash
curl http://localhost:8000/api/progress/stats
```
**Expected**: Overall learning statistics
**Success Criteria**:
- ✅ Returns 200 status
- ✅ Contains total sessions count
- ✅ Contains overall progress percentage
- ✅ Contains topic mastery breakdown

**Sample Response:**
```json
{
  "total_topics": 6,
  "topics_started": 2,
  "average_quiz_score": 85.5,
  "total_sessions": 5,
  "learning_time_minutes": 120,
  "topic_mastery": {
    "Variables and Data Types": 0.85,
    "Operators and Expressions": 0.70
  }
}
```

---

## 🧪 Test Suite 8: Error Handling

### Test 8.1: Invalid Request Format
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{"invalid": "json"}' \
  http://localhost:8000/api/quiz/generate
```
**Expected**: 422 Unprocessable Entity
**Success Criteria**:
- ✅ Returns 422 status
- ✅ Contains error message

### Test 8.2: Non-existent Resource
```bash
curl http://localhost:8000/api/syllabus/non-existent-id/topics
```
**Expected**: 404 Not Found
**Success Criteria**:
- ✅ Returns 404 status
- ✅ Contains appropriate error message

### Test 8.3: Missing Required Field
```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{"num_questions": 5}' \
  http://localhost:8000/api/quiz/generate
```
**Expected**: 422 Unprocessable Entity (missing topic)
**Success Criteria**:
- ✅ Returns 422 status
- ✅ Error indicates missing field

---

## 🧪 Test Suite 9: Integration Tests

### Test 9.1: Full Workflow
This tests the complete user journey:

```bash
# 1. Upload document
DOC_RESPONSE=$(curl -s -X POST -F "file=@test_doc.txt" \
  http://localhost:8000/api/documents/upload)
echo "Document uploaded: $DOC_RESPONSE"

# 2. Create syllabus
SYLLABUS_RESPONSE=$(curl -s -X POST \
  -H 'Content-Type: application/json' \
  -d '{"course_name":"Test Course","syllabus_text":"Unit 1\n- Topic 1\n- Topic 2"}' \
  http://localhost:8000/api/syllabus/parse)
SYLLABUS_ID=$(echo $SYLLABUS_RESPONSE | grep -o '"syllabus_id":"[^"]*' | cut -d'"' -f4)
echo "Syllabus created: $SYLLABUS_ID"

# 3. Map topics to content
curl -s -X POST \
  http://localhost:8000/api/syllabus/$SYLLABUS_ID/map

# 4. Generate quiz
curl -s -X POST \
  -H 'Content-Type: application/json' \
  -d '{"topic":"Topic 1","num_questions":3,"difficulty":"easy"}' \
  http://localhost:8000/api/quiz/generate

# 5. Check progress
curl -s http://localhost:8000/api/progress/stats
```

**Success Criteria**:
- ✅ All 5 operations succeed
- ✅ Quiz can be generated after uploading content
- ✅ Progress reflects completed operations

---

## 📊 Test Results Template

```
╔═══════════════════════════════════════════════════════════════╗
║                    TESTING RESULTS                            ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║ Suite 1: Health & Status          ✅ 3/3 Passed              ║
║ Suite 2: Documents                 ✅ 3/3 Passed              ║
║ Suite 3: Syllabi                   ✅ 4/4 Passed              ║
║ Suite 4: Lesson Planning           ✅ 1/1 Passed              ║
║ Suite 5: Teaching Sessions         ✅ 2/2 Passed              ║
║ Suite 6: Quiz Generation           ✅ 4/4 Passed              ║
║ Suite 7: Progress Tracking         ✅ 1/1 Passed              ║
║ Suite 8: Error Handling            ✅ 3/3 Passed              ║
║ Suite 9: Integration               ✅ 1/1 Passed              ║
║                                                               ║
║ TOTAL:                             ✅ 22/22 Passed            ║
║ OVERALL STATUS:                    ✅ READY FOR PRODUCTION    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## 🚀 Automated Testing

### Run Full Test Suite
```bash
cd /mnt/Storage/Projects/tutor_agent/backend
bash CURL_TESTING_GUIDE.sh
```

### Run with Verbose Output
```bash
bash CURL_TESTING_GUIDE.sh -v
```

---

## 📊 Performance Benchmarks

Record these metrics:

| Operation | Target | Actual | Status |
|-----------|--------|--------|--------|
| Health Check | < 50ms | | |
| Document Upload | < 500ms | | |
| Syllabus Parse | < 1s | | |
| Quiz Generate | < 2s | | |
| Teaching Response | < 3s | | |
| Progress Stats | < 200ms | | |

---

## 🐛 Common Test Failures

| Failure | Cause | Solution |
|---------|-------|----------|
| Connection refused | Service not running | Start Qdrant and backend |
| 404 Not Found | Wrong endpoint | Check API documentation |
| "No content found" | Empty vector DB | Upload documents first |
| 422 Validation Error | Missing fields | Check required parameters |
| Timeout | Slow response | Check Gemini API quota |

---

## ✅ Sign-Off

When all tests pass, sign off here:

```
System: Tutor Agent
Tested By: ___________________
Date: ___________________
All Tests: ✅ PASSED
Status: ✅ PRODUCTION READY
```

---

## 📞 Debugging

If tests fail:

1. **Check Backend Logs**: Look at terminal running backend
2. **Check Qdrant Logs**: Look at terminal running Qdrant
3. **Check Firewall**: Ensure ports 8000 and 6333 are open
4. **Test Connectivity**: `curl http://localhost:8000/health`
5. **Check Database**: Verify `tutor_agent.db` exists
6. **Review Config**: Check `backend/config.py` settings

---

**Happy Testing!** 🚀

Once all tests pass, your Tutor Agent is ready for production! 📚
