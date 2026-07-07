# Setup

1. Create a Telegram Bot.
2. Connect Telegram in Make.com.
3. Create Google Docs tool.
4. Create Gmail tool.
5. Create AI Agent.
6. Attach tools.
7. Test with a public Google Docs resume link.


# Setup Guide

## AI Resume Analyzer using Make.com

This guide explains how to configure and run the AI Resume Analyzer project.

---

# Prerequisites

Before starting, ensure you have the following:

- Make.com account
- Telegram account
- Google account
- Gmail account
- Public Google Docs resume
- OpenAI/Make AI Agent access

---

# Technologies Used

- Make.com
- Make AI Agents
- Telegram Bot
- Google Docs
- Gmail
- GPT-4 Mini

---

# Step 1: Create a Telegram Bot

1. Open Telegram.
2. Search **BotFather**.
3. Send:

```
/newbot
```

4. Enter your bot name.
5. Enter a unique username ending with **bot**.
6. Copy the **Bot Token**.

Example

```
123456789:AAxxxxxxxxxxxxxxxxxxxxxxxx
```

---

# Step 2: Configure Telegram in Make

1. Create a new Scenario.
2. Add **Telegram Bot → Watch Updates**.
3. Create a new connection.
4. Paste the Bot Token.
5. Click **Run Once**.
6. Send **Hi** to your bot.
7. Verify that the scenario receives the message.

---

# Step 3: Create Google Docs Resume

Create your resume in Google Docs.

Example:

```
Name
Education
Skills
Projects
Experience
```

Click **Share**

Select

```
Anyone with the link
Viewer
```

Copy the document URL.

---

# Step 4: Create Resume Fetch Tool

Create a new tool scenario.

Add Scenario Input

```
Resume_Link
```

Add **Text Parser → Match Pattern**

Regex:

```regex
/d/(?<docId>[^/]+)/
```

Text:

```
Resume_Link
```

Add

```
Google Docs
Get Content of Document
```

Map

```
docId
```

Return

```
Resume_Content
```

Save the tool.

---

# Step 5: Create Email Tool

Create another tool.

Inputs

```
To_Email
Resume_Report
```

Add

```
Gmail
Send an Email
```

Configure

Subject

```
Resume Evaluation Report
```

Body

```
Resume_Report
```

Save.

---

# Step 6: Create Telegram Reply Tool

Inputs

```
chat_ID
message
```

Add

```
Telegram Bot
Send a Text Message
```

Map

```
Chat ID → chat_ID

Message → message
```

Save.

---

# Step 7: Create AI Agent

Open

```
AI Agents
```

Click

```
Create Agent
```

Configure

Name

```
Resume Analyzer
```

Model

```
GPT-4 Mini
```

Description

```
AI-powered Resume Evaluation Assistant
```

---

# Step 8: Attach Tools

Attach the following tools:

- Get Resume Content
- Send Email
- Send Telegram Message

Save the AI Agent.

---

# Step 9: Build Main Scenario

Workflow

```
Telegram Watch Updates
        ↓
Run AI Agent
```

Map

User Prompt

```
Telegram Message
```

Context

```
Chat ID
```

---

# Step 10: Test the Project

### Test 1

Send

```
Hi
```

Expected Response

```
Welcome message
```

---

### Test 2

Send Google Docs Resume Link.

Expected

- Resume fetched
- Resume analyzed
- ATS score generated

---

### Test 3

Provide email address.

Expected

- Resume report emailed
- Telegram confirmation sent

---

# Project Workflow

```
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
   ├────────► Google Docs
   │
   ├────────► Gmail
   │
   └────────► Telegram Reply
```

---

# Troubleshooting

### Chat not found

- Verify the Telegram Chat ID is mapped correctly.
- Start a conversation with the bot before testing.

### Google Docs Error

- Ensure the document is public.
- Verify the document link is correct.

### Gmail Error

- Reconnect the Gmail account.
- Check Gmail permissions.

### AI Agent Not Responding

- Confirm all tools are attached.
- Verify the AI Agent is selected in the **Run an Agent** module.

---

# Running the Project

1. Turn ON the Telegram Watch Updates scenario.
2. Send a message to the Telegram bot.
3. Provide a Google Docs resume link.
4. Receive the evaluation report by email.
5. View the confirmation message on Telegram.

---

# Future Improvements

- PDF Resume Support
- DOCX Resume Support
- Job Description Matching
- Resume Keyword Optimization
- Interview Question Generation
- Cover Letter Generator
- Dashboard Analytics