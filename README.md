## 🔌 API Endpoints

**Base URL:**
`http://localhost:5000`

### 1️⃣ Ingest Audio

`POST /api/ingest/audio`

Accepts:

```
{
  "transcript": "string"
}
```

or

```
{
  "audioBase64": "base64-encoded-audio"
}
```

Note: STT is not configured in demo mode.

---

### 2️⃣ Ingest Screen Data

`POST /api/ingest/screen`

Accepts:

```
{
  "ocrText": "string"
}
```

or

```
{
  "imageBase64": "base64-encoded-image"
}
```

Note: OCR is not configured in demo mode.

---

### 3️⃣ Generate AI Questions

`POST /api/ai/questions`

Input:

```
{
  "screenText": "string",
  "speechText": "string",
  "notes": "string"
}
```

---

### 4️⃣ Score Student Responses

`POST /api/score`

Input:

```
{
  "screenText": "string",
  "speechText": "string",
  "notes": "string",
  "responses": []
}
```

---

### 5️⃣ Run Full AI Pipeline

`POST /api/pipeline`

Input:

```
{
  "ocrText": "string",
  "transcript": "string",
  "uiNotes": "string",
  "codeNotes": "string",
  "diagramNotes": "string",
  "responses": []
}
```

This endpoint performs:

* OCR processing (demo input)
* Speech analysis
* Question generation
* Interview scoring

---

### 6️⃣ Fetch Interview Session

`GET /api/session/:id`

Returns stored interview session data.

---

# 🧰 Tech Stack

## Frontend

* React + Vite
* Custom CSS UI
* Demo-friendly UX for hackathon presentations

## Backend

* Node.js
* Express.js
* In-memory session storage
* RESTful JSON APIs

## AI Logic (Hackathon-Ready Heuristic Layer)

* Keyword-based question generation
* Scoring logic for evaluation categories
* Follow-up question logic based on response depth

---

# 🚀 Getting Started

## Backend Setup

Run the following commands:

```bash
cd backend
node server.js
```

Server will start at:

```
http://localhost:5000
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend will run at:

```
http://localhost:5173
```

---

# 📊 Evaluation Categories

The system evaluates project presentations based on:

* Technical Depth
* Clarity of Explanation
* Originality
* Implementation Understanding

Each category receives a score and feedback.

---

# 🎯 Hackathon Demo Flow

1. Student presents project.
2. System ingests OCR text and speech transcript.
3. AI generates technical interview questions.
4. Student responds.
5. System evaluates answers and generates a score.

---

# 👩‍💻 Author

**Priya Anavekar**

AI Hackathon Project 🚀
