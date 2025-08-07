# 🤖 Smart ATS Resume Analyzer

An AI-powered Applicant Tracking System (ATS) built using Gemini Pro and Streamlit that analyzes and scores resumes based on job descriptions. It provides:
- JD Match Percentage
- Missing Keywords
- Profile Summary (with extracted contact details)
- Suggestions for improvement

## 💼 Features
- Upload your resume in PDF format
- Paste a job description (JD)
- Get:
  - Match % between resume and JD
  - Contact info from resume
  - Profile summary
  - Improvement tips

## 🧠 Tech Stack
- Python
- Streamlit
- Gemini Pro (via Google Generative AI API)
- PyPDF2
- dotenv

## 📦 Installation

1. Clone the repo:
```bash
git clone https://github.com/yourusername/Smart-ATS-Resume-Analyzer.git
cd Smart-ATS-Resume-Analyzer
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Add your Google API key in a `.env` file:
```
GOOGLE_API_KEY=your_api_key_here
```

4. Run the app:
```bash
streamlit run app.py
```

## ⚙️ Dependencies
See `requirements.txt`

## 🔐 Note
This uses Gemini Pro via the Google Generative AI API (https://makersuite.google.com/)

## 📝 License
MIT License
