# 📘 Student Dropout Early Warning System
### Machine Learning Project – Short Report (README)
### 1️⃣ **Problem Overview**

Universities often lose students due to disengagement early in the semester.
The goal of this project is to identify students at risk of dropping out as early as possible, so academic advisors can intervene in time.

### 2️⃣ **Data Cleaning & Preparation**

✔ Data Source

- ·	Dataset: xAPI-Edu-Data
- ·	Type: Student academic activity & engagement data from LMS
  
✔ Cleaning Steps Performed

- ·	Removed target leakage by excluding final performance variables
- ·	Converted categorical variables using One-Hot Encoding
- ·	Scaled numerical features using StandardScaler
- ·	Handled class imbalance using class weight balancing
- 
✔ Why This Matters
- ·	Ensures fair, unbiased predictions
- ·	Makes the model usable early in the semester
- ·	Prevents artificially high accuracy caused by data leakage
- 
### 3️⃣ **Feature Selection**
🎯 Features Used
- Feature	Description
- raisedhands	Classroom participation
- VisITedResources	Learning material usage
- AnnouncementsView	Awareness of course updates
- Discussion	Academic interaction
- StudentAbsenceDays	Attendance behavior
- gender	Basic demographic info
- StageID	Academic level
- Topic	Course subject
- Semester	Semester timing
  
❌ Features Not Used (Intentionally)
- ·	Final grades
- ·	End-semester performance
- ·	Target variable (Class)
- ·	Sensitive personal attributes
- 
✔ Reason
Only early-available and actionable features were used to ensure realistic predictions.

### 4️⃣ **Model Choice & Evaluation**
🧠 Model Used

Logistic Regression

✔ Why Logistic Regression?
·	Highly interpretable
·	Easy to explain to non-technical staff
·	Produces meaningful risk scores
·	Fair and transparent

### ⚖ **Handling Class Imbalance**

·	Used class_weight = 'balanced'
·	Focused on Recall for dropout class

### 📊 **Evaluation Metrics**
- ·	Recall (Dropout) → prioritized
- ·	Precision → monitored to control false alarms
- ·	ROC-AUC → overall discrimination ability
✔ Key Goal

Catch as many at-risk students as possible, even if it means a few false positives.

### 5️⃣ Risk Score & Thresholds
#### 🔢 Risk Score
·	Output probability from model (0–1)

·	Represents likelihood of student dropout

🚦 Risk Levels
Risk Score	Risk Label
- < 0.40	Low
- 0.40 – 0.70	Medium
- 0.70 | High |
✔ Threshold Reasoning
- 	High risk → Immediate advisor action
- ·	Medium risk → Monitoring & support
- ·	Low risk → No immediate concern
- 
### 6️⃣ Key Reasons Behind Dropout Predictions
Based on feature importance and data patterns, the most common dropout indicators are:
- ·	Low classroom participation
- ·	Minimal use of learning resources
- ·	High number of absences
- ·	Low engagement in discussions
- ·	Lack of interaction with announcements
These signals typically appear early in the semester, making them ideal for early intervention.

### 7️⃣ Bonus: Student Risk Levels
Each student is assigned:
- ·	Risk Score
- ·	Risk Label (Low / Medium / High)
- ·	Predicted Dropout Flag (0/1)
This allows advisors to prioritize students efficiently.
### 8️⃣ Bonus: Actionable Suggestions for Advisors
- Risk Level	Recommended Action
- High	Immediate academic counseling
- Medium	Regular monitoring & engagement
- Low	No action required, periodic check
### 9️⃣ Conclusion

This project demonstrates how machine learning can be used as a proactive early warning system rather than a reactive reporting tool.
By focusing on early, explainable, and fair signals, the system helps universities reduce student dropout through timely intervention.
