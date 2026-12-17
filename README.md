# Resume Screening and Candidate Ranking System

## Project Overview
This project is a Resume Screening System developed using Python. It helps screen and rank candidates based on the required skills mentioned in a job description.

## Objective
- Extract skills from resumes.
- Identify required skills from a job description.
- Match candidate skills with job requirements.
- Calculate candidate matching scores.
- Rank candidates based on their matching scores.
- Identify missing skills for each candidate.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- NLTK
- spaCy
- Joblib

## Project Structure
```text
FUTURE_ML_03/
│
├── dataset/
│   ├── resumes/
│   │   ├── candidate_1.txt
│   │   ├── candidate_2.txt
│   │   └── candidate_3.txt
│   └── job_description.txt
│
├── Resume_Screening_System.ipynb
├── resume_screening_model.pkl
└── README.md
```

## Features
1. Resume text cleaning and preprocessing.
2. Skill extraction and matching.
3. Candidate matching score calculation.
4. Candidate ranking.
5. Missing skill identification.
6. Candidate screening report.
7. Matching score visualization.

## Results
The system ranks candidates based on the percentage of required skills found in their resumes.

| Candidate | Matching Score |
|---|---:|
| Candidate 1 | 87.50% |
| Candidate 2 | 62.50% |
| Candidate 3 | 12.50% |

## How to Run
1. Open the project in VS Code.
2. Open `Resume_Screening_System.ipynb`.
3. Run the notebook cells in order.
4. View the candidate ranking and skill gap analysis.

## Conclusion
This project demonstrates a basic automated resume screening approach using Python. It helps compare candidate skills with job requirements and identify skill gaps.

**Note:** The matching percentages are rule-based prototype scores, not validated predictions of job performance. The sample resumes are used for demonstration only.