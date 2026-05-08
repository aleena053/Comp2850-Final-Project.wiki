# Prioritized Requirements
 
## Overview
 
The following prioritized requirements were derived from the previously defined job stories and user needs. They describe the key functionalities the system must provide in order to support the different users of the fitness application — new exercisers, casual fitness users, competitive athletes, and personal trainers.
 
To ensure effective development planning, the **MoSCoW prioritization method** was used. This method classifies each requirement into one of four categories:
 
- **Must Have** — essential features without which the system cannot function. These formed the Minimum Viable Product and were targeted for completion first.
- **Should Have** — important features that significantly improve the system but are not strictly required for a first release.
- **Could Have** — desirable additions that would enhance the experience but are only included if time permits.
- **Won't Have** — features explicitly out of scope for this project cycle, noted to manage expectations and prevent scope creep.
This prioritization guided sprint planning from Week 2 onwards, ensuring the team focused development effort on the features that mattered most to users before expanding into secondary functionality.
 
---

# Requirements Table
The requirements table is shown below:

<img width="519" height="549" alt="Prioritised Requirements for Fitness Planner" src="https://github.com/user-attachments/assets/14175bd1-9b50-4846-a23a-50f31b1cd803" />

---
 
## Requirements by Priority
 
### Must Have
These requirements represent the core of the application and were implemented in the first development sprints. Without these, the system would not be usable.
 
- **User registration and login** — Users must be able to create an account and securely log in. Passwords are stored as bcrypt hashes. This is the gateway to every other feature in the system.
- **Role-based access** — Upon login, the system routes users to the correct dashboard based on their role (trainer or athlete/casual runner). Without this, the multi-user design of the app breaks down.
- **Log a workout** — The primary action of the app. Users must be able to record a workout with at minimum a sport type, date, and duration. This is what makes the application a fitness tracker.
- **View workout history** — Users must be able to see their past workouts in order to track progress over time. This provides the feedback loop that keeps users engaged.
- **Database storage** — All user data, workouts, and results must be persisted to a relational database. Without this, nothing is saved between sessions.
### Should Have
These requirements significantly improve the usefulness of the app and were planned for completion after the core features were stable.
 
- **Dashboard analytics** — A summary of the user's recent activity (weekly distance, duration, pace, heart rate) displayed on the home screen. This gives users immediate insight into their progress without needing to browse their full history.
- **Weekly distance chart** — A visual bar chart showing daily workout distances over the past seven days. This was implemented as a custom `WeeklyDistanceChartView` to avoid third-party library dependencies.
- **Training plan management** — Trainers should be able to create structured plans with start and end dates and assign them to clients. Athletes should be able to view plans assigned to them.
- **Trainer-client relationship** — Trainers should be able to add clients by email address, view their workout history, and remove them from their roster. This is the core of the trainer workflow.
- **Competition tracking** — Users should be able to log upcoming competitions and record results when they are completed, including finish time and position.
### Could Have
These features were desirable but depended on available time after higher-priority work was completed.
 
- **Personal best detection** — Automatically identify and flag when a new competition result is a personal best for a given event type. This was implemented and works fully, updating the flag dynamically when results are added, edited, or deleted.
- **Competition calendar view** — A visual monthly calendar that highlights dates with upcoming competitions using coloured markers. Implemented as a custom `CompetitionCalendarView`.
- **In-app messaging** — Direct one-to-one and group messaging between users, allowing athletes to communicate with their trainers and teammates without leaving the app.
- **Edit and delete workouts** — The ability to correct or remove logged workouts. Included to improve data accuracy and user control.
### Won't Have
These items were considered during requirements gathering but explicitly excluded from this project cycle.
 
- **Real-time messaging (WebSockets)** — Messages are fetched on demand rather than pushed in real time. A live connection was out of scope for this iteration.
- **Social features (following, public profiles)** — The app focuses on personal and trainer-client tracking rather than a broader social network model.
- **Wearable device integration** — Automatically importing data from fitness trackers or smartwatches was not in scope.
- **Nutrition tracking** — Logging food intake and calorie counts was not part of the defined user needs for this project.
---
 
## How Requirements Shaped Development
 
The MoSCoW breakdown directly influenced sprint planning:
 
- **Weeks 3–4** focused entirely on Must Have items — getting sign up, login, role-based routing, and basic workout logging working end-to-end.
- **Week 5** moved into Should Have territory — dashboards, training plans, the trainer-client system, and the start of competition tracking.
- **Week 6** completed the Could Have features — personal best detection, the calendar view, and the messaging system — which had all been delivered by the final submission.
No Won't Have items were included in the final build.
 

