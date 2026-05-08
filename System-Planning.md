# System Planning
This section outlines the overall planning process for FitTrack Pro, including the project scope, intended user base, high-level architecture, database structure, and the technology stack selected to build the system.

## Project Overview
FitTrack Pro is an Android mobile application designed to support three distinct types of users: casual runners, competitive athletes, and personal trainers. The application allows users to log workouts, track competition performance, manage training plans, and communicate with each other through a built-in messaging system. A RESTful backend API powers all data operations, with a MySQL relational database used for persistent storage.
The goal of the system is to provide a unified platform for fitness tracking that adapts its interface and available features based on the authenticated user's role, ensuring that each user sees only what is relevant to their experience.

## System Architecture
FitTrack Pro follows a three-tier client-server architecture:

Presentation Tier: The Android application written in Kotlin using traditional Activity-based navigation. UI components include custom views such as a bar chart (WeeklyDistanceChartView) and a calendar view (CompetitionCalendarView).
Application Tier: A Python Flask REST API server that handles all business logic, input validation, and database interactions. CORS is enabled to support cross-origin requests during development.
Data Tier: A MySQL relational database. The schema is normalised and supports all entities: users, workouts, sports, training plans, competitions, competition results, conversations, and messages.

Communication between the Android client and the Flask backend is via HTTP using the Retrofit2 library. All API responses follow a consistent JSON format, including a success boolean, an optional message string, and the relevant data payload.

| Layer | Technology | Role |
|---|---|---|
| Mobile Client | Kotlin / Android SDK | User interface, navigation, session management |
| HTTP Client | Retrofit2 + OkHttp | Typed REST API calls from the Android app |
| Backend API | Python / Flask | Business logic, validation, REST endpoints |
| Database | MySQL (PyMySQL) | Persistent relational data storage |
| Security | Werkzeug (bcrypt) | Password hashing and verification |

## API Endpoint Summary
 
| Endpoint Group | Methods | Description |
|---|---|---|
| `/signup`, `/login` | POST | User registration and authentication |
| `/workouts` | POST, GET, PUT, DELETE | Create, retrieve, update, and delete workout sessions |
| `/dashboard-stats/{user_id}` | GET | Weekly summary stats and daily distance chart data |
| `/trainer/...` | POST, GET, DELETE | Manage trainer-client relationships |
| `/training-plans` | POST, GET, PUT, DELETE | Full CRUD for training plans |
| `/competitions` | POST, GET, PUT, DELETE | Manage upcoming competitions |
| `/competition-results` | POST, GET, PUT, DELETE | Log and manage competition results with PB logic |
| `/conversations/...` | POST, GET | Create direct or group conversations |
| `/messages/...` | POST, GET | Send and retrieve messages within conversations |