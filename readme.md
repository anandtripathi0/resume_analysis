# AI Candidate Ranking System

An AI-powered candidate ranking system built for the **Data & AI Challenge**. The system ranks candidates based on semantic understanding of a job description instead of simple keyword matching.

## Project Overview

Traditional Applicant Tracking Systems (ATS) rely heavily on keyword matching, often missing highly relevant candidates. This project uses semantic embeddings and hybrid scoring to identify candidates who best match a job description.

---

## Features

- Semantic similarity using Sentence Transformers
- Candidate profile feature engineering
- Hybrid scoring strategy
- Explainable candidate ranking
- Automatic reasoning generation
- Valid submission CSV generation

---

## Dataset

The provided dataset contains approximately **100,000 candidate profiles** including:

- Candidate Profile
- Career History
- Skills
- Education
- Behavioral Signals
- Company Information

---

## Tech Stack

- Python
- Pandas
- NumPy
- Sentence Transformers
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

1. Load Candidate Dataset
2. Filter Relevant Candidates
3. Feature Engineering
4. Create Candidate Text
5. Generate Embeddings
6. Compute Semantic Similarity
7. Hybrid Scoring
8. Rank Candidates
9. Generate Dynamic Reasoning
10. Export Submission CSV

---

## Repository Structure

```
resume analysis/
│
├── data/
         check.ipynb
         candidate.jsonl
├── validation file /
                       validate_submission.py
├── outputs/
             submission.csv
├── README.md
├── equirements.txt
└── presentation.pdf
```

---

## Installation

Clone the repository

```bash
git clone <your-github-repository>
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Run

Open

```
Check.ipynb
```

Run all notebook cells sequentially.

The notebook generates:

```
shortlisted_members.csv
```

Validate the submission:

```bash
python validate_submission.py shortlisted_members.csv
```

---

## Ranking Strategy

The final candidate score is based on:

- Semantic Similarity
- Experience Match
- Skills Match
- GitHub Activity
- Recruiter Response Rate
- Open to Work Status

Candidates are ranked according to the final hybrid score.

---

## Output Format

The generated submission contains:

- candidate_id
- rank
- score
- reasoning

---

## Future Improvements

- Resume Upload
- Job Description Upload
- Streamlit Dashboard
- Company Recommendation
- Resume Parsing
- Skill Gap Analysis
- Vector Database Integration (FAISS)

---

## Author

Developed for the **Data & AI Challenge 2026**.
BY ANAND TRIPATHI