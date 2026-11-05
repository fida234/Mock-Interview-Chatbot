# 🎯 AI Mock Interview Chatbot

An AI interview coach that reads your resume and runs a realistic mock interview for your target role. Answer by typing or speaking, get instant feedback on every answer, and receive a detailed performance report with a 4-week improvement roadmap at the end.

![Demo](assets/demo.png)
<!-- Add a screenshot or GIF of the app in assets/demo.png -->

**Live demo:** [ADD LINK IF DEPLOYED]

## Features

- **Resume-based questions:** upload your resume (PDF) and the interviewer asks about the skills, tools and projects listed in it
- **Role and level aware:** choose a target role and experience level (Fresher, 1-3 years, 3+ years); question difficulty adjusts to match
- **Structured 4-phase interview:** introduction, technical questions, project deep dive, then HR and behavioural questions
- **Instant answer feedback:** praises correct answers, gives a short correct answer when you are wrong or unsure, and asks a follow-up when your answer is incomplete
- **Adaptive difficulty:** gets harder if you answer well and simpler if you struggle
- **Voice or text answers:** type in the chat box or record your answer with the mic button (speech-to-text)
- **Final report:** click **End Interview & Get Report** to get an overall score, per-skill scores, communication ratings, strengths, areas to improve and a personalised 4-week roadmap

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Interface | Streamlit |
| LLM | Llama 3.3 70B (`llama-3.3-70b-versatile`) through the Groq API |
| LLM framework | LangChain (`langchain-groq`) |
| Resume parsing | pdfplumber |
| Voice input | streamlit-mic-recorder, SpeechRecognition, pydub |
| Config | python-dotenv |

## How It Works

1. Upload your resume, enter your target role and pick your experience level in the sidebar.
2. The app extracts the text from your PDF and builds a custom system prompt from your resume, role and level.
3. The interviewer greets you and asks one question at a time, following the 4 interview phases.
4. Each answer is evaluated and the next question adapts to how you are doing.
5. When you end the interview, the full conversation is analysed to produce your report.

## Getting Started

### Prerequisites

- Python 3.9 or newer
- A free [Groq API key](https://console.groq.com)
- [FFmpeg](https://ffmpeg.org/download.html) installed and on your PATH (needed by `pydub` to convert voice recordings)
- Internet connection (voice-to-text uses Google's speech recognition service)

### Installation

```bash
git clone https://github.com/fida234/Mock-Interview-Chatbot.git
cd Mock-Interview-Chatbot
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Add your API key

Create a `.env` file in the project folder (see `.env.example`):

```
GROQ_API_KEY=your_key_here
```

Never commit your `.env` file.

### Run

```bash
streamlit run app.py
```
<!-- Change app.py to the real name of your main file -->

Then open the link Streamlit prints (usually http://localhost:8501).

## Project Structure

```
Mock-Interview-Chatbot/
├── app.py              # Streamlit app  [CHECK FILE NAME]
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Privacy Note

Your resume text and answers are sent to the Groq API to generate questions and feedback, and voice recordings are sent to Google's speech recognition service. Do not upload documents with information you are not comfortable sharing.

## Known Limitations

- Voice recognition needs a clear microphone and an internet connection
- Scores in the report are AI-generated estimates, not a real hiring assessment
- Scanned (image-only) PDFs may not be read correctly; use a text-based PDF

## Future Improvements

- Save past sessions and track score progress over time
- Interview question banks for specific roles
- Text-to-speech so the interviewer can speak the questions
- Download the final report as a PDF

## UX Redesign

I redesigned this product's interface after observing users: one question per screen with progress, short feedback cards and a retry option. See the case study in my [portfolio](https://fidafathimak.netlify.app).

## Author

**Fida Fathima K** · [Portfolio](https://fidafathimak.netlify.app) · [LinkedIn](ADD LINK) · fk106078@gmail.com
