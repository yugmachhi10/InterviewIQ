# InterviewIQ

Upload a recorded interview and find out how to do better next time. InterviewIQ turns the audio into text, reviews the answers and returns clear feedback.

Built by a team of 5 in a 24-hour hackathon. This is my fork of the [team repository](https://github.com/yugmachhi10/InterviewIQ).

## What it gives you

- An overall score and a short summary
- Filler words, such as "um", and how often they were used
- Long pauses and drops in confidence
- Feedback on the questions and answers
- Weak points and an improvement plan

## How it works

```
Audio file  →  Whisper (speech to text)  →  Llama 3.3 (review)  →  Scores and feedback
```

Without an API key, the app uses simple rule-based scoring instead of the AI review.

## Built with

- **Backend:** Python, FastAPI
- **AI:** Whisper and Llama 3.3, through the Groq API
- **Frontend:** HTML

## How to run

```bash
git clone https://github.com/yadneshwagaskar5189/InterviewIQ.git
cd InterviewIQ/backend
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS or Linux
pip install -r requirements.txt
```

To use the AI review, add your own Groq key to `backend/.env` as `GROQ_API_KEY=your-key`. Keep the key on your computer and never commit it. Then start the server:

```bash
uvicorn main:app --reload --port 8000
```

Open `index.html` in your browser and upload a recording.

## Project structure

```
backend/
  main.py                    FastAPI app
  routes/analyze.py          POST /analyze
  services/transcriber.py    Audio to text
  services/analyzer.py       AI review
  services/scorer.py         Rule-based scoring
index.html                   Web page
```
