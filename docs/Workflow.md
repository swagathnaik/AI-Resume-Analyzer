# Workflow

Telegram User
→ Watch Updates
→ AI Agent
→ Get Resume Content
→ Analyze Resume
→ Send Email
→ Send Telegram Reply


User
   │
   ▼
Telegram Bot
   │
   ▼
Watch Updates
   │
   ▼
AI Resume Analyzer Agent
   │
   ├──────────────┐
   │              │
   ▼              ▼
Google Docs      Gmail
(Get Resume)     (Send Report)
   │
   ▼
Resume Analysis
   │
   ▼
Telegram Reply


The user sends a Google Docs resume link through Telegram.
The Watch Updates scenario captures the message.
The AI Agent detects that the message contains a Google Docs URL.
The AI Agent calls the Get Resume Content tool.
The tool extracts the document ID and retrieves the resume text from Google Docs.
The AI Agent analyzes the resume and generates:
ATS Score
Skills Assessment
Experience Review
Project Evaluation
Strengths and Weaknesses
Improvement Suggestions
The AI Agent uses the Gmail tool to send a detailed evaluation report.
Finally, the AI Agent uses the Telegram tool to notify the user that the evaluation is complete.


| Layer               | Technology               |
| ------------------- | ------------------------ |
| Automation Platform | Make.com                 |
| AI Model            | GPT-4 Mini               |
| Messaging           | Telegram Bot API         |
| Document Storage    | Google Docs              |
| Email Service       | Gmail                    |
| Parsing             | Make Text Parser (Regex) |

