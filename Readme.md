# 🚀 Code Summarizer & Comment Generator (n8n + LLM)

## 📌 Overview

This project is an automated AI-powered Code Summarizer and Comment Generator built using n8n Cloud and a Large Language Model (LLM).

It automatically:

1. Monitors incoming emails
2. Extracts Python code from the email body
3. Generates detailed inline comments for the code
4. Creates a simple, human-readable summary
5. Formats everything in clean HTML
6. Sends the result back via email

This workflow demonstrates real-world AI automation using LLMs inside n8n.

## 🛠️ Tech Stack

- n8n Cloud
- LLM (llama-3.3-70b-versatile)
- Gmail Trigger & Gmail Node
- LangChain LLM Nodes
- GitHub for version control

## ⚙️ How the Workflow Works

### 1️⃣ Email Trigger

- Uses Gmail Trigger
- Polls inbox every minute
- Filters emails from a specific sender
- Extracts code from email body

### 2️⃣ Parallel AI Processing

The workflow processes the code in parallel:

🔹 A. Code Comment Generator

        - Adds inline comments
        - Does NOT modify original code
        - Explains each line clearly

🔹 B. Code Summarizer

        - Generates a high-level explanation
        - Covers important logic and structure
        - Uses simple, easy-to-understand language

### 3️⃣ Merge & Aggregate

Merges both outputs \
Combines: 
- Commented code
- Summary

### 4️⃣ Formatting Layer

Converts the combined message into:

- Proper HTML
- Syntax-highlighted code blocks
- Clean formatting for email readability

### 5️⃣ Email Output

- Sends formatted result back via Gmail
- Subject: Code Summary and Comments

## 📸 Screenshots

### 🔹 Workflow Architecture (n8n Nodes)

![Workflow Architecture](Screenshots/workflow.png)

This shows the complete n8n workflow including:
- Gmail Trigger
- Parallel LLM processing
- Merge & Aggregate
- HTML formatting
- Email output

### 🔹 Code with AI-Generated Comments

![Code Comments](Screenshots/code-comments-snap.png)

The LLM automatically adds detailed inline comments without modifying the original code logic.

### 🔹 AI-Generated Code Summary

![Code Summary](Screenshots/code-summary-snap.png)

The workflow generates a clean and simple explanation of what the code does, covering all important details.

## 🧠 LLM Model Used

```text 
llama-3.3-70b-versatile
```

Used for: 
- Code reasoning
- Comment generation
- Code summarization
- HTML formatting

## 📂 Workflow Structure

```text
Gmail Trigger
   ↓
(Parallel)
   ├── Comments Addition
   └── Code Summarizer
        ↓
      Merge
        ↓
      Aggregate
        ↓
      Format to HTML
        ↓
      Send Email
```

## 🚀 How to Use

1. Import the JSON workflow into n8n.
2. Add your own:
- Gmail OAuth credentials
- LLM API credentials
3. Activate the workflow.
4. Send an email containing Python code.
5. Receive a structured summary + commented version instantly.

## 🔐 Important Notes

1. API keys and credentials are not included in the exported workflow.
2. You must configure:
- Gmail OAuth2
- LLM API credentials
3. Designed for Python code (can be adapted for other languages).

## 🎯 Learning Outcomes

This project demonstrates:

- AI automation using n8n
- Parallel LLM processing
- Email-triggered AI workflows
- HTML email formatting using LLM
- Practical integration of LLMs in automation pipelines

## 📌 Future Improvements

- Support multiple programming languages
- Add GitHub auto-commit instead of email response
- Add webhook trigger option
- Add file attachment parsing
- Integrate RAG for repository-level summarization

## 👨‍💻 Author

Vedant Patil \
AI & Data Science Student \
Building AI-powered automation workflows