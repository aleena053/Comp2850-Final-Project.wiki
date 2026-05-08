# Sprint Meetings & Retrospectives

---

# Sprint Meeting Week 1
## Overview
Week 1 marked the first sprint of the Fitness Tracker App project. During this meeting, the team members were introduced to one another and discussed the overall objectives of the project. The team also met with the Product Owner to better understand the vision and expected functionality of the application.

**Sprint Duration:** 1 hour
**Meeting Date:** 27 February 2026

**Participants:**
- Naza
- Aleena
- Angelyn
- Ibrahim

## Sprint Goals
The primary objectives for Week 1 were:
- Set up the GitHub repository and project workspace
- Meet with the Product Owner
- Create User Personas
- Write Job Stories
- Design the Entity Relationship Diagram

---

# Sprint Meeting Week 2
## Overview
This sprint meeting was held to review progress from Week 1 and plan the tasks for Week 2 of the Fitness Tracker App project. The team discussed completed work, upcoming development priorities, and task allocation for the next sprint.

**Sprint Duration:** 30 minutes
**Meeting Date:** 5 March 2026

**Participants:**
- Naza
- Aleena
- Angelyn
- Ibrahim

## Sprint Goals
The objectives for this sprint meeting were:
- Reflect on work that was done
- Identify tasks that need to be completed next
- Plan the next steps for development

## Decisions Made
After reflecting on the work completed, the team agreed on the following actions:
- Finalise the prioritised requirements for the system
- Begin UI development
- Start implementing the database structure based on the ERD
- Continue documenting project progress in the repository

---

# Sprint Meeting Week 3
## Overview
Week 3's sprint meeting was held to review the work that has been done and further proceed with the development stage of the app. The team discussed splitting the tasks, in particular who will be doing which part of the code.

**Sprint Duration:** 1 hour
**Meeting Date:** 13 March 2026

**Participants:**
- Ibrahim
- Angelyn
- Naza
- Aleena

## Sprint Goals
The goals for this sprint were:
- Delegate the tasks of backend coding
- Create the UI based off the wireframes
- Finish the logic for the User model
- Complete the initial database setup

---

# Sprint Meeting Week 4
## Overview
Week 4's sprint meeting focused on reviewing the progress of early development work and integrating the frontend and backend for the first time. The team assessed what had been built so far and identified blockers. A key discussion point was connecting the Android client to the Flask API and ensuring data flowed correctly between the two layers.

**Sprint Duration:** 1 hour
**Meeting Date:** 20 March 2026

**Participants:**
- Ibrahim
- Angelyn
- Naza
- Aleena

## Sprint Goals
The goals for this sprint were:
- Complete the sign up and login screens and connect them to the `/signup` and `/login` API endpoints
- Implement role-based routing so that trainers are directed to the Trainer Dashboard and athletes/casual runners to the Athlete Dashboard on login
- Set up `SessionManager` to persist user data locally using `SharedPreferences`
- Build out the core database tables: `Users`, `Sports`, `Workout`, and `WorkoutExercise`
- Begin implementing the workout logging form (`LogWorkout`) with sport selection

## Decisions Made
- The team agreed to use Retrofit2 with a centralised `RetrofitClient` singleton for all API communication, rather than managing HTTP calls manually
- Role-based navigation would be handled entirely client-side in the `Main` activity, reading the role returned from the login response
- Ibrahim to handle backend endpoint implementation; Angelyn to manage database schema; Aleena to build the login and sign up screens; Naza to document decisions and update the wiki

## Retrospective

**What went well:**
- The database schema was agreed on early and matched the ERD closely, which made implementation straightforward
- Retrofit integration was smoother than expected once the `ApiService` interface pattern was established
- Sign up and login were completed and tested end-to-end by the end of the sprint

**What could be improved:**
- The team underestimated how long role-based routing logic would take to test across different account types
- Some merge conflicts occurred due to multiple people editing the same Activity files — agreed to communicate more clearly before pushing

**Action points for next sprint:**
- Begin workout logging and workout history screens
- Ensure gym workouts and outdoor sports have separate form logic
- Start building the Athlete Dashboard with placeholder stats

---

# Sprint Meeting Week 5
## Overview
Week 5's sprint meeting was held to review the core workout features built during the previous sprint and plan the implementation of the more advanced functionality: competition tracking, training plans, and the trainer-client relationship system. The team noted that the app was beginning to take shape and focused on splitting the remaining feature work efficiently.

**Sprint Duration:** 1 hour
**Meeting Date:** 27 March 2026

**Participants:**
- Ibrahim
- Angelyn
- Naza
- Aleena

## Sprint Goals
The goals for this sprint were:
- Complete workout logging with sport-specific form logic (Gym vs outdoor sports)
- Build the workout history screen with edit and delete functionality
- Implement the Athlete Dashboard with the weekly distance bar chart (`WeeklyDistanceChartView`) pulling live data from `/dashboard-stats`
- Build the Trainer Dashboard with client list, add-client-by-email, and remove-client functionality
- Implement training plan creation and assignment (`/training-plans` endpoints)
- Begin competition tracking screens — adding upcoming competitions and the competition calendar view

## Decisions Made
- Gym workouts would require at least one exercise entry (name, sets, reps, weight) and would not capture distance or pace; this validation would exist on both the client and the server
- The weekly bar chart would be built as a custom `View` subclass using the `Canvas` API rather than pulling in a third-party charting library, to keep dependencies minimal
- Training plans created by a trainer would store both `user_id` (the assigned athlete) and `created_by_user_id` (the trainer), allowing athletes to see plans assigned to them and trainers to manage their own
- Naza to document the design choices page on the wiki during this sprint; Aleena to complete remaining UI screens

## Retrospective

**What went well:**
- The sport-specific form branching for workout logging worked well and was implemented consistently on both the client and server sides
- The custom bar chart view came together quickly and gave the dashboard a polished look
- Trainer-client relationship endpoints were straightforward to build thanks to the clean `TrainerClients` junction table design

**What could be improved:**
- The competition calendar view took longer than expected to implement — highlighting specific dates with markers required more custom drawing logic than anticipated
- Testing across trainer and athlete accounts simultaneously was difficult without a shared test database, which slowed down integration work

**Action points for next sprint:**
- Complete the competition result logging with automatic personal best detection
- Build the full messaging system (direct and group conversations)
- Polish UI, fix known bugs, and complete all wiki documentation

---

# Sprint Meeting Week 6
## Overview
Week 6 was the final sprint of the project. The team focused on completing the remaining features — competition result logging and the messaging system — as well as fixing bugs, polishing the UI, and finalising all documentation for submission. The session also served as a project retrospective, reflecting on the full development lifecycle.

**Sprint Duration:** 1 hour
**Meeting Date:** 3 April 2026

**Participants:**
- Ibrahim
- Angelyn
- Naza
- Aleena

## Sprint Goals
The goals for this final sprint were:
- Implement competition result logging with automatic personal best detection across event types
- Build the full messaging system: direct conversations, group conversations, adding members by username, and leaving groups
- Complete the `CompetitionCalendarView` with tappable date markers
- Fix all known bugs identified during Week 5 testing
- Finalise and review all wiki documentation pages
- Prepare the project for final submission

## Decisions Made
- Personal best detection would be handled entirely server-side: when a result is submitted, updated, or deleted, the backend recalculates and updates the `is_personal_best` flag across all results for that user and event type — no client-side involvement required
- Direct conversations would be idempotent: if a direct conversation between two users already exists, the backend returns the existing `conversation_id` rather than creating a duplicate
- Group conversations would be automatically deleted when the last member leaves, keeping the database clean
- The team agreed to conduct a final round of manual testing covering all user flows before submission: sign up, login, workout logging (gym and outdoor), training plans, competitions, and messaging

## Retrospective

**What went well:**
- The messaging system was implemented faster than expected — the `Conversation`, `ConversationParticipant`, and `Message` table design made the queries straightforward
- Automatic personal best detection worked correctly on the first implementation and handled edge cases (updating and deleting results) cleanly
- The overall app architecture held up well throughout development — separating network logic, session management, and UI into distinct layers made it easy to work on features in parallel
- Documentation was kept up to date throughout the project rather than left to the end, which made the final wiki review much quicker

**What could be improved:**
- The project would benefit from automated testing — the current test suite covers core logic but does not include UI automation (Espresso) or backend API contract tests (pytest), which would have caught some bugs earlier
- Time management in the middle sprints was occasionally tight; some features planned for Week 5 carried over into Week 6
- The team would plan more buffer time in future projects for integration testing across the full stack

**Final Outcomes:**
- All planned features were delivered: account management, role-based dashboards, workout logging, workout history, training plans, competition tracking with personal bests, and direct and group messaging
- The wiki was fully documented across all planned pages
- The codebase was submitted via GitHub with a clean commit history