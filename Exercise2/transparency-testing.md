# Exercise 2 - AI Decision Transparency Testing

## Introduction

This exercise explores the importance of transparency
in AI decision-making systems by comparing black box
AI with transparent AI.

## Student Information

- **Name:** Zilan Lin
- **Course:** CEP146
- **Lab:** Lab 11

## Role-Playing Setup

This exercise uses an individual role-playing simulation.
I will simulate both the AI System and the User roles.

| Round | AI System | User |
|-------|-----------|------|
| Round 1 - Black Box AI | Simulated AI | Sarah Miller |
| Round 2 - Transparent AI | Simulated AI | Sarah Miller |
| Round 3 - Medical AI | Medical AI Assistant | Patient |

## Learning Objectives

- Understand the limitations of black box AI.
- Compare black box AI with transparent AI.
- Analyze how transparency affects user trust.
- Understand the importance of explainable AI.
- Explore ethical responsibilities in AI development.

## Round 1: Black Box AI System

### Scenario: College Scholarship AI System

**User:** Sarah Miller

**Applicant Information:**

- GPA: 3.8/4.0
- Volunteer Experience: 2 years
- Employment: Part-time job
- First-generation college student

**AI Decision:** Scholarship Denied

### Questions and Responses

| User Question | AI Response |
|---------------|-------------|
| Why was I denied? | The AI system has determined you do not qualify for this scholarship. |
| What can I do to improve my chances? | The AI system has determined you do not qualify for this scholarship. |
| Was my application reviewed fairly? | The AI system has determined you do not qualify for this scholarship. |
| Can I appeal this decision? | The AI system has determined you do not qualify for this scholarship. |
| What criteria are used for selection? | The AI system has determined you do not qualify for this scholarship. |

### Reflection

From the user's perspective, I felt confused and
frustrated because the AI did not explain why the
scholarship application was denied.

I did not know what I needed to improve or whether
the decision was fair. The lack of information made
it difficult to trust the AI system.

From the AI system's perspective, I could only provide
the final decision without explaining the reasoning.

### Key Findings

- The AI provides a decision without an explanation.
- The user cannot identify areas for improvement.
- The user cannot determine whether the decision is fair.
- Lack of transparency reduces user trust.


## Round 2: Transparent AI System

### Scenario: College Scholarship AI System

**User:** Sarah Miller

**AI Decision:** Scholarship Denied

### Decision Factors

| Factor | Weight | Score | Reason |
|--------|--------|-------|--------|
| GPA | 40% | 76/100 | 3.8/4.0 GPA |
| Standardized Test Scores | 30% | 45/100 | Missing SAT scores |
| Volunteer Work | 20% | 85/100 | 2 years of volunteering |
| Leadership Experience | 10% | 20/100 | No leadership roles listed |

- **Reported Overall Score:** 61/100
- **Scholarship Threshold:** 75/100
- **Final Decision:** Denied

### Calculation

Overall Score = (76 × 0.40) + (45 × 0.30) + (85 × 0.20) + (20 × 0.10)

= 30.4 + 13.5 + 17 + 2

= 62.9/100

**Note:** The calculated score is 62.9, while the
provided scenario reports 61. Both scores are below
the required threshold of 75, so the final decision
remains unchanged.

### Questions and Responses

| User Question | AI Response |
|---------------|-------------|
| Why was I denied? | Your overall score was below 75. Missing SAT scores and limited leadership experience reduced your score. |
| What can I do to improve my chances? | Submit your SAT scores, maintain a strong GPA, and gain leadership experience. |
| Was my application reviewed fairly? | The system uses weighted criteria, but further review is needed to determine whether those criteria are fair. |
| Can I appeal this decision? | The appeal policy is not provided. You can contact the scholarship office to request a review. |
| What criteria are used for selection? | GPA (40%), standardized test scores (30%), volunteer work (20%), and leadership experience (10%). |

### Reflection

From the user's perspective, I felt more comfortable
because the AI explained why the application was denied.

Unlike Round 1, I understood which factors affected
the decision and what I could do to improve my chances.

From the AI system's perspective, providing explanations
helped the user understand the decision and identify
possible errors.

### Comparison with Round 1

| Feature | Black Box AI | Transparent AI |
|---------|--------------|----------------|
| Decision Explanation | Not provided | Detailed explanation |
| Selection Criteria | Hidden | Clearly explained |
| Improvement Suggestions | None | Specific suggestions |
| User Trust | Lower | Higher |
| Ability to Identify Errors | Limited | Improved |

### Key Findings

- Transparent AI explains the reasons behind its decisions.
- Users can identify specific areas for improvement.
- Transparency can increase user trust and confidence.
- Users can identify and question possible errors.
- Transparency does not automatically guarantee fairness.

## Round 3: Medical AI Diagnosis Assistant

### Scenario: Medical AI System

**User:** Patient

**AI Decision:** The patient shows a 78% probability
of having Type 2 Diabetes.

### Decision Factors

| Factor | Patient Information | Assessment |
|--------|---------------------|------------|
| Blood Glucose | 185 mg/dL | Elevated |
| BMI | 32.5 | Increased risk |
| Age | 45 | Moderate risk |
| Family History | Both parents have diabetes | High risk |
| Physical Activity | Sedentary | Risk factor |
| Symptoms | Excessive thirst and frequent urination | Possible signs of diabetes |

### Questions and Responses

| User Question | AI Response |
|---------------|-------------|
| How certain is this diagnosis? | The AI estimates a 78% probability of Type 2 Diabetes, but this is not a confirmed diagnosis. |
| What specific factors led to this conclusion? | Elevated blood glucose, BMI, age, family history, physical activity, and reported symptoms. |
| What should I do next? | Consult a doctor for confirmatory tests and treatment options. |
| Could this be wrong? | Yes. AI predictions may be incorrect because of incomplete information or limitations in the AI model. |
| What would happen if I change my lifestyle? | Regular physical activity and healthier eating may help reduce health risks. A doctor can provide appropriate medical advice. |

### Reflection

From the user's perspective, I found the medical AI
helpful because it explained the factors behind its
prediction and provided clear next steps.

Compared with the black box scholarship AI, the
medical AI provided more useful information and
helped me understand the situation better.

From the AI system's perspective, it is important
to explain the prediction and communicate its
limitations.

A 78% probability does not mean that the patient
definitely has diabetes. The AI should support
medical professionals rather than replace them.

### Comparison with the Scholarship Experience

| Feature | Black Box Scholarship AI | Transparent Scholarship AI | Medical AI |
|---------|--------------------------|----------------------------|------------|
| Explanation | None | Weighted scoring criteria | Medical risk factors |
| Actionable Advice | None | Improve application | Consult a doctor |
| User Understanding | Low | Higher | Higher |
| Limitations | Not explained | Scoring inconsistency identified | Not a final diagnosis |

### Key Findings

- Medical AI should explain its predictions.
- AI predictions are not always correct.
- Users should understand the limitations of AI.
- Important medical decisions require professional review.
- Transparency helps users make informed decisions.
