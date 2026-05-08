# Fitness Planner Mobile App
A mobile application that allows users to track workouts, plan fitness routines, and monitor progress over time. The platform supports casual users and competitive athletes by providing structured workout tracking and performance insights. The goal of the platform is to provide flexibility for different fitness levels.
> **Status:** Completed — COMP2850 Final Project

---

## Tech Stack
 
| Layer | Technology |
|---|---|
| Mobile Client | Kotlin / Android SDK |
| HTTP Client | Retrofit2 + OkHttp |
| Backend API | Python / Flask |
| Database | MySQL |
| Password Security | Werkzeug (bcrypt) |
 
---

## Core Features
 
### Account Management
- User sign up and secure login
- Password encryption for account protection
### Activity Tracking
- Record multiple exercise types (running, cycling, gym, swimming, and more)
- Save workout details such as duration, distance, pace, and heart rate
- Edit and delete previously logged activities
### Dashboard Analytics
- Visual weekly distance bar chart
- Performance statistics (distance, duration, avg pace, avg heart rate)
- Progress tracking across time
### Training Plans
- Create structured exercise plans with start and end dates
- Supports goal-based training schedules
- Trainers can assign plans directly to clients
### Race & Competition Tracking
- Record upcoming races and events
- Log completed race results with finish time and position
- Automatic personal best detection per event type
### Messaging
- Direct one-to-one messaging between users
- Group conversations with username-based member management
---

## Intended Users
The app is designed to support a wide range of users with different fitness goals.

### New Exercisers
Individuals who are beginning their fitness journey and need a straightforward platform to build healthy habits.

### Casual Fitness Users
People who exercise regularly and want an easy way to log activities and maintain consistency.

### Competitive Athletes
More advanced users training for races, events, or personal performance goals who require structured planning and progress analysis.

### Personal Trainers
Professionals who manage multiple clients, assign personalised training plans, and monitor client workout history through a dedicated trainer dashboard.
 
---

## Setup & Installation
 
### Prerequisites
- Android Studio (for the mobile client)
- Python 3.x and pip (for the backend)
- A running MySQL instance
### Backend Setup
 
```bash
cd fitness_backend
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
```
 
Set the following environment variables in config.py before running:
 
```bash
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_db_password
DB_NAME=fitness_app
DB_PORT=3306
```
 
Then start the server:
 
```bash
python3 app.py
```
 
The API will be available at `http://localhost:5001`.

To run the server again after initial installation you only need to run:
```bash
cd fitness_backend
source venv/bin/activate
python3 app.py
```

 
### Android Setup
1. Open the project root in Android Studio.
2. Update the base URL in `RetrofitClient.kt` to point to your running backend.
3. Build and run on an emulator or physical device.
---

## Documentation Structure
Project documentation is separated into multiple sections across the GitHub Wiki. Each page focuses on a specific stage of development.

### [Requirements Analysis](https://github.com/aleena053/Comp2850-Final-Project/wiki/Prioritized-Requirements)
Outlines user stories, functional requirements, and system expectations gathered during the planning phase.

### [Wireframes](https://github.com/aleena053/Comp2850-Final-Project/wiki/Wireframes)
Shows early interface sketches and layout ideas created before implementation began.

### [System Planning](https://github.com/aleena053/Comp2850-Final-Project/wiki/System-Planning)
Covers project planning activities such as timelines, feature prioritization, and development milestones.

### [Design Choices](https://github.com/aleena053/Comp2850-Final-Project/wiki/Design-Choices)
Explain key technical decisions made throughout development and why certain solution were selected.

### [Entity-Relationship Diagram (ERD)](https://github.com/aleena053/Comp2850-Final-Project/wiki/Entity%E2%80%90Relationship-Diagram)
Provides details about database tables, relationships and backend storage design.

### [Class Diagram](https://github.com/aleena053/Comp2850-Final-Project/wiki/Class-Diagram)
Illustrates how major system components interact within the application architecture.

### [Testing Strategy](https://github.com/aleena053/Comp2850-Final-Project/wiki/Testing-Strategies)
Documents testing methods used to verify functionality and identify bugs.

### [Sprint Meetings & Retrospectives](https://github.com/aleena053/Comp2850-Final-Project/wiki/Sprint-Meetings-Retrospectives)
Contains meeting notes, discussions and progress updates from throughout development. Also highlights lessons learned, challenges faced, and improvements made during the project lifecycle.

## Project Goal
The aim of the app is to create an accessible fitness platform that balances simplicity with advanced features. By supporting everything from casual exercise logging to race preparation, the system provides a scalable solution for users with different fitness needs.

The project also demonstrates key software engineering practices such as requirement gathering, iterative design, database development, testing, and collaborative teamwork.

## Team
 
| Name | Role |
|---|---|
| Angelyn Soe | Database Systems & Management Lead |
| Ibrahim Patel | General Code Development & Integration Lead |
| Aleena Anwar | User Interface & Designer |
| Naza Azim Nazary | Documentation & Technical Communications Lead |