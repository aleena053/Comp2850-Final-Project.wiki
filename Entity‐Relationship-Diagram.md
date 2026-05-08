# Entity-Relationship Diagram
 
## Overview
 
The Entity-Relationship Diagram (ERD) below maps out the full database structure for the Fitness Planner application. It was designed during the planning phase to establish how data is stored, connected, and retrieved across all features of the system — from user accounts and workouts through to competitions and messaging.
 
The diagram was created before implementation began and guided the construction of the MySQL database schema. All tables in the final application correspond directly to the entities shown here.
 
---

## Diagram

<img width="1259" height="708" alt="exercise-planner-erd drawio" src="https://github.com/user-attachments/assets/3864307d-0ed1-4606-938c-e6f6c7fc8189" />

---


## Entity Descriptions
 
### Users
The central entity of the entire system. Every piece of data in the application is ultimately tied back to a user record. Each user has a unique `user_id`, along with fields for their name, username, email, hashed password, date of birth, fitness level, and role. The role field (`casual runner`, `athlete`, or `trainer`) controls what features and screens the user has access to after login.
 
### Sports
A reference table that standardises the list of supported activity types — for example Running, Cycling, Swimming, and Gym. Rather than storing the sport name as a free-text string on every workout, workouts reference this table via a `sport_id` foreign key. This prevents inconsistencies and makes it easy to query or filter workouts by sport type.
 
### Workout
Records individual exercise sessions logged by a user. Each workout is linked to a `user_id` and a `sport_id`, and stores the date, duration, and optional metrics such as distance, average pace, and average heart rate. Gym workouts do not store distance or pace — those fields are left null and the detail is captured in the `WorkoutExercise` table instead.
 
### WorkoutExercise
A child table of `Workout` that stores the individual exercises performed during a gym session. Each row captures the exercise name, number of sets, number of reps, and weight used. A single workout can have many exercise rows, making this a one-to-many relationship. This table only applies to workouts where the sport is Gym.
 
### TrainingPlan
Stores structured training plans that can be created by a trainer and assigned to a client, or created by any user for themselves. Each plan has a name, optional description, start date, and end date. The `user_id` field identifies who the plan belongs to, while `created_by_user_id` records who created it — allowing the system to distinguish self-created plans from trainer-assigned ones.
 
### TrainerClients
A junction table that links trainer accounts to their clients. It stores a `trainer_id` and a `client_id`, both referencing the `Users` table. This many-to-many relationship allows a trainer to manage multiple clients and, in principle, a client to be associated with more than one trainer. The table is used to populate the trainer's client list and to grant trainers access to client workout history.
 
### Competition
Stores upcoming competitive events that a user has registered or plans to enter. Each competition record holds the event name, location, date, sport type, and event type (e.g. 10km Road Race, Sprint Triathlon). Competitions are linked to a user and a sport, and remain in this table until a result is logged — at which point they move into the `CompetitionResult` table.
 
### CompetitionResult
An associative entity that records the outcome of a completed competition for a user. It stores the finish time, finishing position, any notes, and an `is_personal_best` flag. This flag is automatically maintained by the backend — whenever a result is submitted, updated, or deleted, the system recalculates which result holds the personal best for that user and event type, and updates the flag accordingly.
 
### Conversation
Supports the in-app messaging system by storing conversation threads. Each conversation has a type — either `direct` (one-to-one between two users) or `group` (multiple participants). Group conversations also store a title and the ID of the user who created them.
 
### ConversationParticipant
A junction table that maps users to conversations. Each row records which user is in which conversation, along with their role in that conversation (`member` or `creator`). This table is what the backend queries to verify that a user is allowed to send or read messages in a given thread.
 
### Message
Stores the individual messages sent within a conversation. Each message references the conversation it belongs to, the user who sent it, and the text content. Messages are ordered by timestamp and displayed chronologically in the chat view.
 
---
 
## Key Relationships
 
| Relationship | Type | Description |
|---|---|---|
| Users → Workout | One-to-many | A user can log many workouts |
| Workout → WorkoutExercise | One-to-many | A gym workout can have many exercises |
| Sports → Workout | One-to-many | Each workout references one sport type |
| Users → TrainingPlan | One-to-many | A user can have many training plans |
| TrainerClients | Many-to-many | Links trainers to their clients via Users |
| Users → Competition | One-to-many | A user can add many upcoming competitions |
| Competition → CompetitionResult | One-to-one | Each competition has at most one logged result per user |
| Users → Conversation | Many-to-many | Users participate in conversations via ConversationParticipant |
| Conversation → Message | One-to-many | A conversation contains many messages |
 
---
 
## Design Decisions
 
**Normalisation:** The schema follows third normal form (3NF) throughout. Sport names are stored once in the `Sports` table rather than repeated across every workout row. User details are stored once in `Users` and referenced everywhere else by foreign key.
 
**Null fields for optional data:** Fields such as `distance_km`, `avg_pace`, and `avg_heart_rate` on the `Workout` table are nullable. This allows the same table to handle both gym sessions (which have no distance or pace) and outdoor sports (which do), without needing separate tables for each sport category.
 
**Automatic personal best logic:** The `is_personal_best` flag on `CompetitionResult` is not set by the user — it is computed server-side on every write operation. This keeps the data consistent regardless of how results are edited or deleted over time.
 
**Idempotent direct conversations:** The `Conversation` table combined with `ConversationParticipant` allows the backend to check whether a direct conversation between two users already exists before creating a new one, preventing duplicate threads.