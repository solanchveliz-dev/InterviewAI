# Database Design

## Overview

The InterviewAI database stores the information required to create personalized interview preparation plans, adaptive training sessions, feedback, and progress tracking.

The database will use PostgreSQL.

---

## Main Entities

### 1. User

Represents a registered person who uses InterviewAI.

Main information:

- Unique identifier
- Name
- Email
- Password
- Account status
- Creation date

---

### 2. Professional Profile

Stores the user's professional objectives and experience.

Main information:

- Target role
- Experience level
- Preferred programming languages
- Preferred technologies
- Professional objective

A user has one professional profile.

---

### 3. Company

Represents a company that may be selected as a preparation target.

Main information:

- Company name
- Description
- Country
- Category
- Logo URL
- Active status

Companies will be stored in the database instead of being hardcoded in the frontend.

---

### 4. User Target Company

Represents the relationship between a user and their selected companies.

Main information:

- User
- Company
- Primary target indicator
- Selection date

A user can select multiple companies, but only one can be marked as the primary target.

---

### 5. Role

Represents a professional position.

Examples:

- Backend Engineer
- Frontend Engineer
- Mobile Developer
- Full Stack Developer
- Software Engineer

Main information:

- Role name
- Description
- Active status

---

### 6. Technology

Represents a technology or technical skill.

Examples:

- Java
- Spring Boot
- PostgreSQL
- React
- Docker
- AWS

Main information:

- Technology name
- Category
- Description
- Active status

---

### 7. User Technology

Represents the technologies selected by a user.

Main information:

- User
- Technology
- Self-reported level
- Priority

A user can select multiple technologies.

---

### 8. Skill Assessment

Represents an initial or periodic evaluation completed by the user.

Main information:

- User
- Status
- Start date
- Completion date
- Overall score

A user may complete more than one assessment over time.

---

### 9. Assessment Question

Represents a question included in a skill assessment.

Main information:

- Assessment
- Technology
- Question text
- Question type
- Difficulty
- Expected answer

---

### 10. Assessment Answer

Stores the user's response to an assessment question.

Main information:

- Assessment question
- User answer
- Score
- Evaluation
- Submission date

---

### 11. Training Plan

Represents a personalized preparation plan.

Main information:

- User
- Target role
- Status
- Start date
- Estimated completion date
- Current version

A user can have multiple plans, but only one active plan for the same professional objective.

---

### 12. Training Plan Item

Represents a topic or activity inside a training plan.

Main information:

- Training plan
- Technology
- Topic
- Order
- Priority
- Status
- Recommended study time

---

### 13. Training Session

Represents one practice session completed by the user.

Main information:

- User
- Training plan
- Session type
- Status
- Start date
- Completion date
- Final score

---

### 14. Training Question

Represents a question generated for a training session.

Main information:

- Training session
- Technology
- Question text
- Question type
- Difficulty
- Generation source

---

### 15. Training Answer

Stores the user's answer during a training session.

Main information:

- Training question
- User answer
- Score
- Submission date

---

### 16. Feedback

Stores the evaluation generated for an answer.

Main information:

- Training answer
- Strengths
- Weaknesses
- Explanation
- Recommended next step
- Creation date

---

### 17. Knowledge Gap

Represents a topic where the user requires additional preparation.

Main information:

- User
- Technology
- Topic
- Severity
- Status
- Detection date
- Last update date

---

### 18. Progress Record

Stores the user's progress in a specific technology or topic.

Main information:

- User
- Technology
- Topic
- Current level
- Progress percentage
- Last evaluation date

---

## Main Relationships

- A User has one Professional Profile.
- A User can select many Companies.
- A Company can be selected by many Users.
- A User can select many Technologies.
- A Technology can be selected by many Users.
- A User can complete many Skill Assessments.
- A Skill Assessment contains many Assessment Questions.
- An Assessment Question has one Assessment Answer.
- A User can have many Training Plans.
- A Training Plan contains many Training Plan Items.
- A Training Plan can have many Training Sessions.
- A Training Session contains many Training Questions.
- A Training Question can have one Training Answer.
- A Training Answer can have one Feedback record.
- A User can have many Knowledge Gaps.
- A User can have many Progress Records.

---

## Important Business Rules

1. User emails must be unique.
2. A user can select multiple target companies.
3. Only one selected company can be marked as the primary target.
4. A user can select multiple technologies.
5. Only one professional profile can exist per user.
6. A completed training answer cannot be modified.
7. Feedback must be linked to the answer that was evaluated.
8. Knowledge gaps can be updated when new evaluations are completed.
9. Progress percentages must remain between 0 and 100.
10. Historical assessments and training sessions must not be deleted when a new plan is generated.

---

## Design Decisions

### Companies are stored in the database

Companies will not be hardcoded in the frontend. This allows new companies to be added without modifying the application source code.

### User and company use a many-to-many relationship

A user may prepare for several companies, and a company may be selected by many users.

The relationship is represented by the `User Target Company` entity.

### Questions belong to sessions or assessments

Questions are stored with the assessment or session in which they were used. This preserves the historical context, even if future AI-generated questions are different.

### AI feedback is persisted

The generated feedback will be saved so the user can review previous sessions without sending the same answer to the AI provider again.
