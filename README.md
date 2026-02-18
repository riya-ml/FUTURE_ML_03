# Resume Screening and Ranking System

## Project Overview

This project implements an automated Resume Screening and Ranking System using Natural Language Processing (NLP) and Machine Learning techniques.

The system analyzes resumes and ranks candidates based on their relevance to a given job description. It also identifies missing skills to highlight skill gaps.

---

## Objectives

- Automatically screen resumes
- Rank candidates based on job relevance
- Identify missing skills in resumes
- Provide data-driven shortlisting support

---

## Methodology

### 1. Data Preprocessing
- Resume text is cleaned by removing stopwords, punctuation, and converting text to lowercase.
- Tokenization is performed to prepare text for analysis.

### 2. Feature Extraction
- TF-IDF (Term Frequency – Inverse Document Frequency) is used to convert resume text into numerical feature vectors.

### 3. Resume Scoring
- The job description is converted into a TF-IDF vector.
- Cosine Similarity is calculated between the job description and each resume.
- The similarity value is stored as Resume_Score.

Higher Resume_Score indicates a stronger match with the job role.

### 4. Candidate Ranking
- Resumes are sorted in descending order based on Resume_Score.
- Candidates with the highest similarity scores rank at the top.

### 5. Skill Gap Identification
- A predefined list of required job skills is compared with resume content.
- If a required skill is not found in the resume, it is marked as missing.
- This helps identify partially matched candidates and areas for improvement.

---

## Why Certain Candidates Rank Higher

Candidates rank higher because:
- Their resumes contain more relevant keywords.
- Their skills closely match the job description.
- Their cosine similarity score is higher compared to others.

Higher similarity score = Better job-role alignment.

---

## Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- Multinomial Naive Bayes

---

## Output

- Resume category prediction
- Resume_Score for each candidate
- Ranked list of resumes
- Missing skills for each candidate

---

## Conclusion

This system provides an automated and objective way to screen and rank resumes based on job relevance. It improves the efficiency of shortlisting candidates and highlights skill gaps for better hiring decisions.