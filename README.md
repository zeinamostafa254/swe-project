<p align="center">
  <img src="Documents/nutriva-logo.png" alt="Nutriva logo" width="260">
</p>

<h1 align="center">Nutriva</h1>
<p align="center"><b>Gamification of Nutrition &amp; Healthy Eating</b><br>
CSE334s Software Engineering, Spring 2026, Topic 2</p>

---

## About the Project

Nutriva is an AI-driven web platform that turns healthy eating into a game. It helps users eat better and lose weight safely through these steps:

1. **Measure:** the user enters height, weight, goal, activity level and allergies, and the system calculates their **BMI**.
2. **Plan:** an **AI model** generates a personalized diet and meal plan, and a licensed **nutritionist** reviews and approves it.
3. **Eat:** the user orders healthy meals from the plan, prepared by a **chef** and delivered to their door.
4. **Stay motivated:** the user earns **points, streaks and levels**, and redeems them for rewards such as free consultations or free subscription months.

## Problem & Solution

| Problem | Nutriva's solution |
|---------|--------------------|
| Generic diet plans don't fit individual needs | AI plans built from each user's health profile |
| AI advice alone can be unsafe | Every plan is validated by a nutritionist |
| Healthy food takes time to prepare | Meal ordering and delivery straight from the plan |
| Users lose motivation quickly | Points, streaks, levels and real rewards |

## System Actors

| Actor | Role |
|-------|------|
| **Guest** | Browses the site, uses the BMI calculator, registers |
| **User** | Builds a health profile, follows plans, orders meals, earns rewards |
| **Nutritionist** | Validates AI plans and holds consultations |
| **Coach** | Creates workout plans and coaching bundles |
| **Chef** | Adds healthy recipes and prepares meal orders |
| **Admin** | Manages accounts, content and rewards |
| **AI Model** *(external)* | Generates diet and meal plans |
| **Payment Service** *(external)* | Processes subscription and order payments |

## Main Features

- **BMI calculator and BMI guide:** shows the user's BMI category with a short guide.
- **AI diet and meal plans:** built from goals, allergies, budget and activity level.
- **Nutritionist validation and consultations.**
- **Meal ordering and delivery**, with online payment.
- **Coaching bundles and workout plans.**
- **Gamification:** points for daily logging, streaks, levels and redeemable rewards.
- **Subscriptions, notifications and an assistant chatbot.**

## Repository Structure

```
├── Documents/
│   ├── mmd/
│   ├── Functional_NonFunctional_Requirements
│   ├── class-diagram-explanation.pdf
│   └── nutriva-logo.png
│
├── UML Diagrams/
│   ├── UML mmd/
│   │   └── class-diagram.mmd
│   └── UML pdfs/
│       ├── Use Case Diagram.pdf
│       └── class diagram.pdf
│
├── Use_cases/
│   ├── 1st_use_case/                 # Generate AI diet & meal plan
│   │   ├── Tests/
│   │   │   └── WeightLoss_Coverage_Tests.pdf
│   │   └── diagrams/
│   │       ├── State_Diagram_case1 (.mmd / .pdf)
│   │       ├── object diagram case1.pdf
│   │       └── sequence diagram case1.pdf
│   │
│   ├── 2nd_Order_Meal_Use_Case/      # Order a meal
│   │   ├── Tests/
│   │   │   └── OrderMeal_Coverage_Tests.pdf
│   │   └── diagrams/
│   │       ├── Object Diagram (order-meal).pdf
│   │       ├── Sequence Diagram.pdf
│   │       └── State Diagram.pdf
│   │
│   └── 3rd use case/              #earn gamification reward 
│       ├── object diagram case-3.pdf
│       ├── Sequence diagram case-3.pdf
│       ├── State diagram case-3.pdf
│       └── Test case-3.pdf
│
└── final report/
```

## UML Design

- **Use case diagram:** all actors and their interactions with the system.
- **Class diagram:** 18 classes, using inheritance, composition, aggregation, association and dependency, all with multiplicities. The reward system is explained in detail in `class-diagram-explanation.pdf`.
- **Each use case** has its own **object**, **sequence** and **state** diagram, plus **coverage tests**:

| Use case | Scenario |
|----------|----------|
| **1. Generate AI diet & meal plan** | The user gets an AI plan, a nutritionist approves it, the user loses weight, orders a meal and earns a reward |
| **2. Order meal** | The user picks a meal, pays, the chef prepares it and it is delivered |
| **3. Third use case** | earn gamification reward and join challenges |

## Prototype GUI
https://claude.ai/artifact/XUt629BY9fxaHjbGzDtLFM

The clickable prototype shows the main screens for every role:

- **Public:** landing page, BMI guide, BMI calculator, register and log in.
- **User:** dashboard, health profile, AI meal plan, meal ordering and cart, consultations, coaching bundles, rewards and points, notifications, chatbot.
- **Staff:** separate views for the Nutritionist (plan validation), Coach, Chef and Admin.