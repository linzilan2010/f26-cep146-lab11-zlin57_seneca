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


## Reflection Worksheet

### 1. Emotional Impact

**How did you feel in Round 1 vs Round 2?**

In Round 1, I felt confused and frustrated because
the AI did not explain why the application was denied.

In Round 2, I felt more comfortable because I could
understand the reasons behind the decision and
identify areas for improvement.

**Which interaction felt more fair? Why?**

Round 2 felt more fair because the AI explained its
selection criteria and scoring process. However,
transparency does not automatically guarantee that
the decision is fair or unbiased.

### 2. Understanding

**In which scenario did you better understand the decision?**

I understood the decision better in Round 2 because
the AI explained how different factors affected
the final score.

**What specific information was most helpful?**

The individual scores, factor weights, and scholarship
threshold were the most helpful information.

They also allowed me to identify the difference
between the reported score and the calculated score.

### 3. Trust

**Which AI system would you trust more? Why?**

I would trust the transparent AI more because it
provides reasons for its decisions instead of simply
giving a final result.

Users can review the reasoning and question possible
errors.

**How did transparency affect your confidence in the system?**

Transparency increased my confidence because I could
understand how the decision was made.

However, I would still verify important information
because transparent AI can also make mistakes.

### 4. Actionability

**In which scenario could you take specific action to improve your situation?**

In Round 2, Sarah could submit her SAT scores and
gain leadership experience to improve her application.

In Round 3, the patient could consult a doctor for
confirmatory tests and discuss lifestyle changes.

**Why is this important for AI systems?**

AI systems should help users make informed decisions.

Providing clear explanations and practical suggestions
allows users to understand their situation and take
appropriate action instead of feeling helpless.

### 5. Programming Implications

**As a future professional, why should programmers build explainable AI?**

As a future programmer, I believe explainable AI
is important because AI decisions can affect
people's education, employment, and health.

Explainable AI helps users understand decisions
and helps programmers identify errors, reduce bias,
and improve accountability.

**What challenges might programmers face in making AI transparent?**

Some AI models are complex and difficult to explain.

Programmers must also protect personal information,
maintain system security, and explain technical
information in simple language.

Finding a balance between transparency, privacy,
and system performance can be challenging.

**How could lack of transparency become an ethical problem?**

A lack of transparency could hide biased or
incorrect decisions.

For example, qualified candidates might be rejected
by a hiring AI without understanding why.

Users may lose opportunities without having a
chance to question or challenge the decision.

This could lead to discrimination, unfair treatment,
and a loss of trust in AI systems.



## Group Discussion Questions

The following questions are answered as individual
reflections based on the three role-playing scenarios.

### 1. Should all AI systems be required to explain their decisions?

I believe AI systems should explain their decisions,
especially when those decisions have a significant
impact on people's lives.

For example, AI systems used in hiring, education,
and healthcare should provide clear explanations
because incorrect decisions could have serious
consequences.

However, simple AI systems, such as movie or music
recommendations, may not require detailed explanations.

### 2. Are there situations where transparency might be harmful?

Yes. Providing too much information about an AI
system could create privacy and security risks.

For example, revealing personal training data could
violate user privacy. Explaining every detail of a
fraud detection system could allow people to manipulate
or bypass the system.

Programmers should balance transparency with privacy
and security while still providing useful explanations.

### 3. How detailed should explanations be for different types of decisions?

The level of detail should depend on the importance
and potential consequences of the decision.

| Decision Type | Level of Explanation | Example |
|---------------|----------------------|---------|
| Low-risk | Simple explanation | Movie recommendations |
| Medium-risk | Relevant factors and reasons | Product recommendations |
| High-risk | Detailed reasoning, limitations, and next steps | Hiring, scholarships, and medical predictions |

High-risk AI systems should provide enough information
for users to understand the decision, identify possible
errors, and request human review when necessary.

The explanation should also use clear language that
users can easily understand.


## Conclusion

This exercise demonstrates the importance of transparency
and explainability in AI decision-making systems.

The black box AI showed how a lack of explanation can
reduce user trust and make decisions difficult to understand.

The transparent scholarship AI demonstrated how clear
explanations can help users identify areas for improvement
and discover possible errors.

The medical AI demonstrated the importance of explaining
predictions, communicating limitations, and including
professional human oversight.

As a future programmer, I learned that AI systems should
not only focus on accuracy and efficiency but also on
fairness, transparency, privacy, and accountability.

Developers have an ethical responsibility to build AI
systems that users can understand, question, and trust.

## Key Takeaways

- AI transparency improves user understanding.
- Explainable AI helps identify errors and potential bias.
- Transparency does not guarantee accuracy or fairness.
- High-risk AI decisions require human oversight.
- Programmers must balance transparency, privacy, and security.
- Responsible AI development requires ethical decision-making.
