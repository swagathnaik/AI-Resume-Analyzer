# AI Resume Analyzer

## Overview
An AI-powered Resume Analyzer built using Make.com AI Agents, Telegram Bot, Google Docs, and Gmail.

## Features
- Resume analysis
- ATS scoring
- Google Docs integration
- Telegram chatbot
- Email report generation

## Tech Stack
- Make.com
- GPT-4 Mini
- Telegram Bot
- Google Docs
- Gmail


# AI Resume Analyzer

An AI-powered Resume Analyzer built using **Make.com AI Agents**, **Telegram Bot**, **Google Docs**, and **Gmail**. The system automatically analyzes resumes, generates an ATS score, provides personalized feedback, and emails a professional evaluation report.

---

## Features

- AI-powered resume analysis
- ATS score generation (0–100)
- Skills and experience evaluation
- Project and education analysis
- Resume formatting and grammar review
- Personalized improvement suggestions
- Google Docs integration
- Telegram chatbot interface
- Automated email report generation

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Make.com | Workflow Automation |
| Make AI Agents | Resume Analysis |
| GPT-4 Mini | AI Model |
| Telegram Bot API | User Interaction |
| Google Docs | Resume Storage |
| Gmail | Email Reports |
| Text Parser (Regex) | Google Docs ID Extraction |

---

## Project Workflow

```text
User
   │
   ▼
Telegram Bot
   │
   ▼
Watch Updates
   │
   ▼
AI Resume Analyzer
   │
   ├────────► Google Docs (Fetch Resume)
   │
   ├────────► Resume Analysis
   │
   ├────────► Gmail (Send Report)
   │
   └────────► Telegram Reply
```

---

## System Architecture

```text
                        +----------------------+
                        |      Telegram User   |
                        +----------+-----------+
                                   |
                                   v
                    +------------------------------+
                    | Telegram Bot (Watch Updates) |
                    +--------------+---------------+
                                   |
                                   v
                    +------------------------------+
                    |      Make AI Agent           |
                    |      Resume Analyzer         |
                    +--------------+---------------+
                                   |
                 +-----------------+-----------------+
                 |                 |                 |
                 v                 v                 v
      +----------------+   +----------------+   +----------------+
      | Google Docs    |   | Gmail          |   | Telegram Tool  |
      | Get Resume     |   | Send Report    |   | Send Reply     |
      +--------+-------+   +--------+-------+   +--------+-------+
               |                    |                    |
               +---------+----------+--------------------+
                         |
                         v
               Resume Evaluation & ATS Score
```

---

## Repository Structure

```text
AI-Resume-Analyzer/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── Setup.md
│   ├── Workflow.md
│   ├── Architecture.md
│   └── Features.md
│
├── prompts/
│   └── system-prompt.md
│
└── screenshots/
    ├── main-scenario.png
    ├── ai-agent.png
    ├── telegram-tool.png
    ├── google-docs.png
    └── gmail-tool.png
```

---

## Setup

1. Clone this repository.

```bash
git clone https://github.com/your-username/AI-Resume-Analyzer.git
```

2. Create a Telegram Bot using **BotFather**.

3. Configure the following in Make.com:

- Telegram Bot
- Google Docs
- Gmail
- AI Agent

4. Create the required tool scenarios:

- Watch Telegram Updates
- Get Resume Content
- Send Email
- Send Telegram Message

5. Attach all tools to the AI Agent.

6. Turn on the **Watch Updates** scenario.

---

## How It Works

1. User sends a Google Docs resume link via Telegram.
2. The Telegram Bot receives the message.
3. The AI Agent fetches the resume from Google Docs.
4. The resume is analyzed using GPT-4 Mini.
5. An ATS score and detailed evaluation report are generated.
6. The report is emailed to the user.
7. A confirmation message is sent back on Telegram.

---

## Screenshots

### Main Scenario

![Main Scenario](image.png)
### AI Agent


![AI Agent](image-1.png)

### Telegram Tool

![Telegram Tool](image-2.png)

### Google Docs Tool

![Google Docs](image-3.png)

### Gmail Tool


![Gmail Tool](image-4.png)

---

## Future Improvements

- PDF Resume Support
- DOCX Resume Support
- Job Description Matching
- Resume Keyword Optimization
- AI-generated Interview Questions
- Cover Letter Generator
- Multi-language Resume Analysis

---

## Author

**Swagath R Naik**

---

## 🤖 Telegram Bot

Try the AI Resume Analyzer on Telegram.

**Bot Link:**

https://t.me/resume_analyzer_1_bot

---

### How to Use

1. Open the Telegram bot.
2. Click **Start**.
3. Send **Hi**.
4. Share your public Google Docs resume link.
5. Wait for the AI to analyze your resume.
6. Provide your email address to receive the detailed evaluation report.

## License

This project is licensed under the **MIT License**.