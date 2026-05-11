# Class Diagram
 
## Overview
 
The class diagram below illustrates the object-oriented structure of the Avarts system, showing the major classes, their attributes and methods, and the relationships between them. It was produced during the design phase to establish how the core entities of the application relate to one another before implementation began.
 
The diagram follows standard UML class diagram conventions. Inheritance relationships are shown with hollow-headed arrows pointing from the child class to the parent. Association lines with multiplicity labels (such as `0..*` and `1`) indicate how many instances of one class relate to instances of another. The diagram covers the full scope of the planned system, including some classes such as Admin, Notification, and Report that represent planned functionality beyond the current build.
 
---
 
## Class Diagram
<img width="910" height="1000" alt="Class Diagram-3-2" src="https://github.com/user-attachments/assets/d44f5fd0-6c9b-4c00-9a87-bba5e9cb96d4" />

## Class Descriptions
 
### User
 
The central class of the entire system. All other actor classes (Athlete, Trainer, Admin) inherit from User, and most data entities are associated with it either directly or through these subclasses. The User class stores the core identity fields shared by every account: `userID`, `name`, `email`, `password`, `dateOfBirth`, `fitnessLevel`, and `role`. Its methods cover the fundamental account actions available to all users regardless of role, including `createProfile()`, `updateProfile()`, `changePassword()`, `viewWorkouts()`, `viewTrainingPlan()`, and group-related actions such as `joinGroup()`, `createGroup()`, `leaveGroup()`, and `sendGroupMessage()`.
 
### Athlete
 
A subclass of User representing personal account holders. Athletes are associated with the Workout class (one athlete can have many workouts), the Competition class (one athlete can be linked to many competitions), and the PersonalBest class (one athlete can hold many personal bests). The Athlete class adds three sport-specific methods to the inherited User behaviour: `recordWorkout()`, `viewStatistics()`, and `joinCompetition()`.
 
### Trainer
 
A subclass of User representing business account holders. Trainers hold an additional `certification` attribute not present on the base User class. The Trainer class is associated with the TrainingPlan class, meaning a trainer can create and manage multiple training plans. Its methods are `createTrainingPlan()`, `assignPlan()`, and `viewClientProgress()`, reflecting the core responsibilities of the trainer role within the app.
 
### Admin
 
A subclass of User representing system administrators. The Admin class adds an `adminLevel` attribute and four moderation methods: `reviewReports()`, `warnUser()`, `muteUser()`, and `suspendUser()`. Admin is associated with the Report class, meaning administrators are responsible for reviewing and resolving user-submitted reports.
 
### Workout
 
Stores the details of an individual exercise session logged by an Athlete. Attributes include `WorkoutID`, `WorkoutDate`, `Duration`, `Distance`, `HeartRate`, `Pace`, `Calories`, `notes`, and `status`. The Workout class is associated with the Sport class (each workout references one sport type) and with the TrainingPlan class (workouts can be linked to a planned session). Its methods are `recordDetails()`, `updateNotes()`, and `markCompleted()`. Each Athlete can have many Workout records (0..* multiplicity), and each Workout references exactly one Sport.
 
### Sport
 
A simple reference class that standardises the list of supported activity types. It contains only two attributes: `sportID` and `sportName`. By storing sport types in their own class rather than as free-text strings on each Workout, the system ensures consistency when querying or filtering workout data.
 
### Training Plan
 
Created by a Trainer and associated with one or more Planned Workouts. Attributes include `planID`, `title`, `startDate`, and `endDate`. Methods are `AddWorkout()`, `removeWorkout()`, and `updatePlan()`. The association to Trainer is one-to-many: a single trainer can manage multiple training plans, and each plan belongs to one trainer.
 
### Planned Workout
 
A child class of Training Plan representing an individual scheduled session within a plan. Attributes include `plannedWorkoutID`, `scheduledDate`, `targetDistance`, `targetDuration`, and `status`. Methods are `markCompleted()` and `updateTarget()`. The multiplicity between Training Plan and Planned Workout is one-to-many: each plan contains zero or more planned workout entries.
 
### Competition
 
Stores details of a competitive event that an Athlete has registered for or participated in. Attributes include `competitionID`, `name`, `location`, `competitionDate`, and `description`. Methods are `viewCompetition()`, `registerAthlete()`, and `cancelRegistration()`. Each Competition can be associated with many Athletes (0..*), and each Competition can have many CompetitionResult records.
 
### CompetitionResult
 
Records the outcome of a completed competition for a specific Athlete. Attributes include `resultID`, `finishtime`, `position`, and `notes`. Methods are `recordResult()`, `compareResults()`, and `updateResultNotes()`. Each CompetitionResult belongs to exactly one Competition, and each Athlete can have many results across different events.
 
### PersonalBest
 
Tracks an Athlete's best recorded performance for a given activity. Attributes are `pbID`, `bestTime`, and `dateAchieved`. Methods are `updatePersonalBest()` and `comparePerformance()`. Each Athlete can hold many PersonalBest records (0..*), one per event type or distance category.
 
### Message
 
Supports the in-app messaging feature. Attributes include `messageID`, `content`, and `timestamp`. Methods are `sendMessage()`, `editMessage()`, and `deleteMessage()`. Messages are associated with the User class: each User can send and receive many messages (0..* multiplicity on both sides), reflecting the many-to-many nature of conversations.
 
### Notification
 
Represents system-generated alerts sent to Users. Attributes include `notificationID`, `message`, `type`, and `timestamp`. Methods are `sendNotification()` and `markAsRead()`. Notifications are associated directly with User: one User can receive many notifications (0..*).
 
### Group
 
Represents a group conversation or team that users can join. Attributes include `groupID`, `name`, `description`, and `createdDate`. Methods are `addMember()`, `removeMember()`, and `deleteGroup()`. The Group class is associated with User on both ends with 0..* multiplicity, reflecting the fact that a user can belong to many groups and a group can have many members.
 
### Report
 
Represents a user-submitted report flagging inappropriate content or behaviour. Attributes include `reportID`, `reason`, and `status`. Methods are `submitReport()`, `reviewReport()`, and `resolveReport()`. Reports are associated with both User (the submitting user) and Admin (the reviewing administrator), each with 0..* multiplicity.
 
---
 
## Inheritance Structure
 
| Subclass | Parent Class | Additional Attributes | Key Additional Methods |
|---|---|---|---|
| Athlete | User | None | `recordWorkout()`, `joinCompetition()` |
| Trainer | User | `certification` | `createTrainingPlan()`, `assignPlan()` |
| Admin | User | `adminLevel` | `warnUser()`, `suspendUser()` |
 
---
 
## Key Associations Summary
 
| Class A | Multiplicity | Class B | Description |
|---|---|---|---|
| User | 1 | 0..* | Message | A user can send and receive many messages |
| User | 1 | 0..* | Notification | A user can receive many notifications |
| User | 0..* | 0..* | Group | Users can belong to many groups |
| Athlete | 1 | 0..* | Workout | An athlete logs many workouts |
| Athlete | 1 | 0..* | Competition | An athlete can enter many competitions |
| Athlete | 1 | 0..* | PersonalBest | An athlete can hold many personal bests |
| Competition | 1 | 0..* | CompetitionResult | A competition can have many results |
| Trainer | 1 | 0..* | TrainingPlan | A trainer manages many training plans |
| TrainingPlan | 1 | 0..* | PlannedWorkout | A plan contains many scheduled sessions |
| Workout | 0..* | 1 | Sport | Each workout references one sport type |
| Admin | 1 | 0..* | Report | An admin reviews many reports |
 
---
 
## Notes on Scope
 
Several classes in this diagram, including Admin, Report, and Notification, represent planned system functionality that was designed during the architecture phase but not fully implemented in the current version of Avarts. They are included in the diagram to reflect the intended long-term design of the system and the extensibility built into the class structure from the outset.