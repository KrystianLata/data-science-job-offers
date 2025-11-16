# Data Science Job Offers Analysis

Exploratory analysis of data-related job postings in Poland (May & November 2025) with focus on technical stack requirements.

## Project Goals
Identify key patterns and trends in the Polish data job market, with emphasis on:
- Required and most common technology stacks per job category
- Geographic distribution and remote work trends
- Technology co-occurrence patterns
- 
## Data Source
Web-scraped data from:
- theprotocol.it
- justjoin.it

## Job Categories
- Data Analyst
- Data Scientist  
- ML Engineer
- AI Engineer
- Data Engineer

## Project Structure
```
project/
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
├── notebooks/
│   └── data_cleaning.ipynb
│   └── exploratory_data_analysis.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Setup & Installation

### 1. Clone/Download the project
```bash
git clone <your-repo-url>
cd data-science-job-offers
```

### 2. Create virtual environment
```bash
# Create venv
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```
Then open `notebooks/exploratory_data_analysis.ipynb` and select venv as kernel


