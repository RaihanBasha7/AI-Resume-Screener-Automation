# AI Resume Screener 🤖📄

An end-to-end **AI-powered resume screening automation** built using **Make.com**.  
This project automatically processes resumes, analyzes them using AI, stores structured candidate data, and sends decision-based email responses.

---

## 🚀 Problem Statement
Recruiters spend significant time manually reviewing resumes, which leads to:
- Delays in shortlisting
- Inconsistent evaluation
- High operational effort during bulk hiring

---

## 💡 Solution
This automation screens resumes using AI and routes candidates automatically into:
- ✅ Shortlisted
- ⚠️ Maybe
- ❌ Rejected

Each candidate receives an automated, personalized email response.

---

## 🛠 Tech Stack
- **Make.com** – Workflow automation
- **Tally** – Resume submission form
- **PDF.co** – PDF to text conversion
- **OpenAI (ChatGPT)** – Resume analysis & classification
- **JSON Parser** – Structured data extraction
- **Google Sheets** – Candidate tracking
- **Gmail** – Automated notifications

---

## 🔄 Workflow Overview
1. Candidate submits resume via Tally
2. Resume PDF is converted to text
3. AI evaluates resume and outputs structured JSON
4. Data is stored in Google Sheets
5. Router classifies candidate
6. Automated email is sent based on outcome

---

## 🧠 Sample AI Output
```json
{
  "name": "John Doe",
  "skills": ["Python", "SQL", "Automation"],
  "experience": "2 years",
  "category": "Shortlisted",
  "summary": "Strong technical foundation with relevant projects"
}
```

---

📘 Detailed workflow explanation available in explanation.md

## 👤 Author
Raihan Basha Shaik
Automation | AI Enthusiast