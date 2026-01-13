# AI Resume Screener – Workflow Explanation

## Purpose of This File

This document explains **how the AI Resume Screener works internally**, step by step. It is intended for:

* Reviewers (hackathon / recruiters)
* Contributors
* Anyone trying to understand or extend the automation

---

## High-Level Flow

The system follows a simple pipeline:

**Resume Submission → Text Extraction → AI Analysis → Data Storage → Decision Routing → Email Notification**

Each step is automated using Make.com modules.

---

## Step-by-Step Workflow Explanation

### 1. Tally – Watch New Responses (Trigger)

This is the starting point of the automation.

**What it does:**

* Detects when a candidate submits a form
* Captures candidate details (name, email, resume file)

**Why it’s needed:**

* Acts as a real-world resume intake system
* Removes manual downloading and handling of resumes

---

### 2. PDF.co – Convert PDF to Text

**What it does:**

* Converts the uploaded resume PDF into plain text

**Why it’s needed:**

* AI models cannot reliably analyze raw PDFs
* Text extraction ensures accurate AI understanding

**Output:**

* Clean resume text

---

### 3. OpenAI (ChatGPT) – Resume Analysis

**What it does:**

* Analyzes resume text using a predefined prompt
* Evaluates skills, experience, and overall fit
* Returns a **structured JSON response**

**Typical AI Responsibilities:**

* Skill extraction
* Experience summarization
* Candidate categorization

**Categories Used:**

* Shortlisted
* Maybe
* Rejected

---

### 4. JSON – Parse AI Response

**What it does:**

* Parses the structured JSON returned by AI
* Converts it into individual usable fields

**Why it’s needed:**

* Make.com requires structured data for routing and storage

**Parsed Fields Example:**

* Name
* Skills
* Experience
* Category
* Summary

---

### 5. Google Sheets – Add a Row

**What it does:**

* Stores candidate data in a Google Sheet

**Why it’s needed:**

* Acts as a lightweight ATS (Applicant Tracking System)
* Enables tracking, filtering, and analysis

**Stored Data Includes:**

* Candidate details
* AI decision
* Resume summary
* Timestamp

---

### 6. Router – Decision Logic

**What it does:**

* Routes candidates into different paths based on AI category

**Routing Conditions:**

* If `category = Shortlisted`
* If `category = Maybe`
* If `category = Rejected`

**Why it’s important:**

* Enables conditional automation
* Ensures correct communication for each candidate

---

### 7. Gmail – Automated Email Notifications

**What it does:**

* Sends customized emails to candidates

**Email Types:**

* ✅ Shortlisted: Interview / next steps email
* ⚠️ Maybe: Hold / review email
* ❌ Rejected: Polite rejection email

**Why it’s needed:**

* Instant candidate communication
* Improves candidate experience

---

## Error Handling & Reliability

* Each module runs sequentially
* JSON parsing ensures structured AI output
* Router prevents incorrect email delivery

---

## Design Decisions

* **Make.com** chosen for rapid automation
* **Google Sheets** used instead of a database for simplicity
* **AI-based screening** ensures consistent evaluation

---

## Limitations

* AI output depends on resume quality
* No job-description-based scoring (yet)
* Formatting-heavy resumes may lose context

---

## Future Improvements

* JD-based dynamic scoring
* Confidence score per candidate
* Recruiter approval loop
* WhatsApp / SMS notifications
* Dashboard for analytics

---

## Author

**Raihan Basha Shaik**
Automation | AI Enthusiast

---

## Status

✅ Workflow tested successfully
🚀 Ready for production / portfolio use
