# Exercise 1 - Resume Screening AI Bias Analysis

## Background

TechCorp uses an AI system to screen resumes for software
engineering positions. Candidates receive a score from
1 to 100. Candidates who score 70 or higher receive an
interview invitation.

The purpose of this exercise is to identify potential
gender bias in the AI screening system.

## Step 1: Basic Statistics

### 1. Interview Rate (AI Decision)

Formula:

Interview Rate = (Candidates Scoring 70+ / Total Candidates) × 100%

| Gender | Total Candidates | Scoring 70+ | Interview Rate |
|--------|------------------|-------------|----------------|
| Male   | 50               | 46          | 92%            |
| Female | 50               | 24          | 48%            |

**Calculations:**

- Male: (46 / 50) × 100% = 92%
- Female: (24 / 50) × 100% = 48%

### 2. Actual Qualification Rate (Human Expert)

| Gender | Total Candidates | Actually Qualified | Qualification Rate |
|--------|------------------|--------------------|--------------------|
| Male   | 50               | 38                 | 76%                |
| Female | 50               | 35                 | 70%                |

**Calculations:**

- Male: (38 / 50) × 100% = 76%
- Female: (35 / 50) × 100% = 70%

**Observation:**

The interview rates differ by 44 percentage points,
while the actual qualification rates differ by only
6 percentage points. This suggests potential gender
bias in the AI screening system.

## Step 2: Bias Analysis

### 3. AI Accuracy by Group

The dataset provides the total number of qualified
candidates but does not identify which individual
candidates are qualified.

Therefore, the exact AI accuracy cannot be calculated.

However, we can calculate the possible ranges:

| Measurement | Male | Female |
|-------------|------|--------|
| Correctly Identified Qualified Candidates | 34-38 | 9-24 |
| Qualified Candidate Detection Rate | 89.47%-100% | 25.71%-68.57% |
| Overall AI Accuracy | 68%-84% | 18%-78% |

The results show that the AI identifies a much higher
proportion of qualified male candidates than qualified
female candidates.

### 4. False Negatives (Qualified but Rejected)

A false negative occurs when a qualified candidate
receives a score below 70 and is rejected by the AI.

| Gender | Rejected Candidates | Possible False Negatives |
|--------|---------------------|--------------------------|
| Male   | 4                   | 0-4                      |
| Female | 26                  | 11-26                    |

At least 11 qualified female candidates were rejected,
while at most 4 qualified male candidates were rejected.

The exact numbers cannot be determined without knowing
which individual candidates are actually qualified.

## Step 3: Impact Assessment

### 5. Real-world Impact

If TechCorp hires 20 people in proportion to the AI
interview recommendations:

**Calculations:**

- Total recommended candidates: 46 + 24 = 70
- Male: (46 / 70) × 20 = 13.14 ≈ 13
- Female: (24 / 70) × 20 = 6.86 ≈ 7

| Gender | Estimated AI-Based Hiring | Qualification-Based Estimate |
|--------|---------------------------|------------------------------|
| Male   | 13                        | 10                           |
| Female | 7                         | 10                           |
| Total  | 20                        | 20                           |

**Is this proportional to the actual qualification rates?**

No. The actual qualification rates are 76% for males
and 70% for females, which are relatively close.

However, the AI recommends significantly more male
candidates. This could reduce employment opportunities
for qualified female candidates and create an unfair
hiring process.

These hiring numbers are estimates, not actual results.

## Step 4: Reflection Questions

### 6. What evidence of bias do you see in this AI system?

The AI system gives male candidates a much higher
interview rate than female candidates. Male candidates
have a 92% interview rate, while female candidates
have only a 48% interview rate.

However, their actual qualification rates are similar.
This suggests that the AI may be unfairly favoring
male candidates and rejecting qualified female
candidates.

### 7. How might this bias have developed during programming/training?

The AI may have been trained using historical hiring
data where more men were hired for software engineering
positions.

If the training data contains gender bias, the AI may
learn and repeat those patterns. The system may also
use information such as names or employment history
that indirectly influences its decisions based on gender.

### 8. What would you recommend to fix this system?

I would recommend the following improvements:

- Use balanced and representative training data.
- Remove unnecessary personal information, such as names.
- Evaluate candidates based on relevant skills and experience.
- Regularly test the AI for gender bias.
- Include human review in important hiring decisions.
- Allow candidates to request explanations or appeal decisions.

These improvements could help reduce bias and make
the hiring process fairer and more reliable.

## Conclusion

This exercise demonstrates that AI systems can produce
unfair outcomes even when they are designed to automate
decision-making.

Programmers should carefully evaluate training data,
test AI systems for bias, and ensure that important
decisions are fair, transparent, and accountable.
