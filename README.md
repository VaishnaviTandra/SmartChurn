# 🚀 Customer Churn Prediction & Retention Intelligence System

An end-to-end Machine Learning and Business Intelligence platform that predicts customer churn across multiple industries and generates actionable retention strategies using Explainable AI.

This project was developed collaboratively by a team of four, where each member independently built a domain-specific churn prediction model. These models were then integrated into a unified intelligent system capable of predicting churn, explaining model decisions, and recommending customer retention actions.

---

## 📖 Project Overview

Customer churn is one of the most critical challenges faced by businesses across industries. Acquiring a new customer often costs significantly more than retaining an existing one.

The **Customer Churn Prediction & Retention Intelligence System** enables organizations to:

- Predict customers likely to churn
- Understand the factors influencing churn decisions
- Generate personalized retention strategies
- Estimate the impact of retention initiatives
- Support business decision-making through interactive visualizations

The system combines Machine Learning, Explainable AI, and Business Intelligence into a single platform.

---

## ✨ Key Features

### 🔮 Multi-Domain Churn Prediction

The platform integrates four independently developed churn prediction models:

| Domain | Model |
|----------|----------|
| Banking | Random Forest |
| Telecom | XGBoost |
| E-commerce | Random Forest |
| Netflix Subscription | Random Forest |

#### Capabilities

- Real-time churn prediction
- Churn probability scoring
- Cross-domain model comparison
- Best-model selection for analysis

---

### 📊 Explainable AI with SHAP

To improve transparency and trust in predictions, the system incorporates SHAP (SHapley Additive exPlanations).

#### Benefits

- Identifies the most influential features affecting churn
- Provides local and global feature importance
- Enhances interpretability for business stakeholders
- Supports data-driven decision-making

#### Common Churn Drivers Identified

- Customer tenure
- Satisfaction score
- Number of complaints
- Service usage patterns
- Purchase behavior
- Subscription engagement

---

### 💡 Retention Intelligence Engine

Rather than stopping at prediction, the platform converts churn insights into actionable retention strategies.

#### Example Recommendations

- 🎯 Offer personalized discounts to high-risk customers
- 📞 Prioritize support for complaint-prone customers
- 📢 Launch targeted engagement campaigns
- 🎁 Introduce loyalty rewards for valuable customers
- 📈 Improve onboarding experiences for new users

---

### 📈 Retention Impact Simulation

The system includes a simulation engine that estimates the effectiveness of retention strategies.

#### Analysis Provided

- Expected churn reduction
- Customer retention improvement
- Business impact estimation
- Comparative strategy evaluation

This helps organizations make informed retention investments before implementation.

---

### 📊 Interactive Dashboard

A modern React-based dashboard provides visual insights into churn behavior and retention opportunities.

#### Dashboard Features

- Churn probability visualization
- Customer risk segmentation
- SHAP feature importance charts
- Retention strategy recommendations
- Retention impact analysis
- Interactive analytics and reporting

---

### ⚡ Batch Customer Analysis

Supports large-scale customer evaluation.

#### Capabilities

- Analyze 1000+ customer records simultaneously
- Identify high-risk customer segments
- Generate bulk retention recommendations
- Support enterprise-scale decision-making

---

## 🏗️ System Architecture

```text
                User Input
                     │
                     ▼
             FastAPI Backend
                     │
                     ▼
      Multiple Churn Prediction Models
                     │
                     ▼
       Prediction & Comparison Layer
                     │
                     ▼
          SHAP Explainability Engine
                     │
                     ▼
       Retention Intelligence Engine
                     │
                     ▼
            React Dashboard
```

---

## 👥 Team Contributions

This project was developed collaboratively by a team of four members.

| Team Member | Contribution |
|-------------|-------------|
| Sarika  | E-commerce Churn Model (Random Forest) |
| Eswari | Netflix Churn Model (Random Forest) |
| Naga Laxmi | Banking Churn Model (Random Forest) |
| Vaishnavi | Telecom Churn Model (XGBoost) |

### Integration

All individual models were integrated into a unified churn intelligence platform that combines prediction, explainability, and retention analysis.

---

## 📈 Results & Achievements

### Performance Highlights

- ✅ Achieved **85%+ prediction accuracy**
- ✅ Successfully integrated multiple churn prediction models
- ✅ Implemented Explainable AI using SHAP
- ✅ Generated automated retention recommendations
- ✅ Developed retention impact simulation
- ✅ Built a full-stack deployable solution

## ⭐ Conclusion

The Customer Churn Prediction & Retention Intelligence System demonstrates how Machine Learning, Explainable AI, and Business Intelligence can be combined to create a practical solution for customer retention challenges.

By moving beyond simple churn prediction and providing actionable retention insights, the platform empowers organizations to proactively reduce customer attrition, improve customer satisfaction, and drive long-term business growth.
