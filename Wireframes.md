# Wireframes
 
## Overview
 
The wireframes below were created during the early planning phase of Avarts, before any implementation began. They served as a visual reference for the team to agree on screen layouts, navigation flows, and feature placement before committing to code. The designs are intentionally low-fidelity, focusing on structure and content placement rather than final visual styling.
 
The wireframes cover both account types supported by the app: personal users (athletes and casual runners) and business users (trainers). Annotations on the diagrams highlight key design decisions made at this stage, such as how stats differ between workout types and how colour coding would be used to distinguish events on the calendar.
 
> **Accessibility note:** All wireframe descriptions below are written to be fully understood without relying on colour. Any colour-coded elements in the original sketches are described using shape, position, and labelling instead.
 
---

### Wireframe Diagram
<img width="1050" height="801" alt="Screenshot 2026-03-13 at 14 48 31" src="https://github.com/user-attachments/assets/9a507071-f942-4a45-b235-1ed2b124e9e0" />

---

## Screen Descriptions
 
### Home Page
 
The entry point of the application. The screen contains two clearly labelled buttons stacked vertically in the centre of the layout: one for signing up and one for logging in. No other content is present on this screen, keeping the initial experience simple and uncluttered.
 
### Sign Up Screen
 
Reached by tapping "Sign Up" on the Home Page. The screen first prompts the user to select an account type using two side-by-side buttons labelled "Personal" and "Business". Below the account type selector, three text input fields are shown: username, password, and confirm password. A note on the wireframe states that the login page only requires username and password, with the confirm password field being exclusive to sign up. A "Continue" button sits at the bottom of the form to proceed with account creation.
 
### Personal Dashboard (Athlete Home)
 
The main screen for personal account users after logging in. A circular avatar placeholder and a "User Profile" label sit at the top of the screen. Below this, a "Log Workout" row with a plus icon allows the user to start recording a new session. The middle section of the screen is occupied by an activity charts area, which will display visual summaries of recent workout data. A "Competitions" row sits at the bottom of the screen, linking through to the competition tracking feature.
 
### Choose Sport Screen
 
Reached by tapping "Log Workout" on the Personal Dashboard. The screen displays a two-by-three grid of sport options: Running, Cycling, Weightlifting, Hiking, Swimming, and Yoga. An annotation on the wireframe notes that each option should include an image of the sport to aid visual recognition. Tapping any sport routes the user into the workout logging form for that activity.
 
### Gym Workout Logging Screen (Exercise Entry)
 
Displayed when the user selects a gym-based sport such as weightlifting. The form shows multiple exercise entry rows stacked vertically. Each row contains a text field for the exercise name, followed by three smaller fields side by side for sets, reps, and weight. The wireframe shows three rows as an example, indicating that the list is intended to be dynamic and expandable. A back button sits in the top left corner.
 
### Outdoor Workout Stats Screen
 
Displayed after completing a workout for an outdoor sport such as running or cycling. An annotation on the wireframe states that stats differ between workout types, and that this screen is specifically shown for activities such as running and cycling. The screen contains a "Workout Stats" heading at the top, followed by two pairs of fields: one row for time with a target field alongside it, and one row for distance with its own target field. A heart rate field sits below these. The lower half of the screen is occupied by a large rounded rectangle representing a map of movement, which would display the route taken during the session.
 
### Competitions and Calendar Screen
 
Accessible from the "Competitions" entry on the Personal Dashboard. The screen is divided into three sections stacked vertically. The top section is labelled "Upcoming Races / Events" and contains a large empty area intended to list forthcoming competitions. The middle section is labelled "Previous Stats" and similarly contains a display area for past results. The bottom section shows a calendar, highlighted with a distinct border in the wireframe. An annotation states that the calendar will be colour coded to show completed workouts and personal bests, though in the implemented version this is represented using markers rather than colour alone to ensure accessibility.
 
### Business Dashboard (Trainer Home)
 
The main screen for trainer accounts. Like the personal dashboard, it shows a circular avatar placeholder and a "User Profile" label at the top. Below this, a vertical list of clients is shown, each represented as a labelled row: Client 1, Client 2, Client 3, and Client 4. An annotation identifies this as the business profile view. Tapping a client row navigates to the individual client detail screen.
 
### Client Detail Screen (Trainer View)
 
Reached by tapping a client on the Business Dashboard. The screen is labelled with a back button in the top left. Two rows of summary information are shown at the top: "Completed Sessions" and "Last Active". Below these, a large area is reserved for a progress chart showing the client's activity over time. Two buttons sit at the bottom of the screen side by side: "Message Client" and "Edit Program", providing the trainer's two primary actions from this view.
 
---
 
## Navigation Flow Summary
 
| Starting Screen | Action | Destination |
|---|---|---|
| Home Page | Tap "Sign Up" | Sign Up Screen |
| Home Page | Tap "Login" | Login Screen |
| Sign Up Screen | Select "Personal" and continue | Personal Dashboard |
| Sign Up Screen | Select "Business" and continue | Business Dashboard |
| Personal Dashboard | Tap "Log Workout" | Choose Sport Screen |
| Choose Sport Screen | Select gym-based sport | Exercise Entry Screen |
| Choose Sport Screen | Select outdoor sport | Outdoor Workout Stats Screen |
| Personal Dashboard | Tap "Competitions" | Competitions and Calendar Screen |
| Business Dashboard | Tap a client | Client Detail Screen |
 
---
 
## Design Decisions Reflected in the Wireframes
 
**Two account types from the start:** The sign up screen branches into personal and business paths immediately, reflecting the decision to support both athlete and trainer users as first-class experiences rather than as an afterthought.
 
**Sport-specific workout forms:** The wireframes show distinct layouts for gym versus outdoor workouts, which directly informed the implementation of dynamic form fields in the final app.
 
**Calendar as a central competition tool:** Placing the calendar on the competitions screen rather than as a general-purpose view reflects the decision to tie it specifically to race and event tracking, keeping it contextually relevant.
 
**Trainer-client relationship as a list:** Representing clients as a simple vertical list on the trainer dashboard kept the design focused on quick access to individual client profiles rather than aggregate statistics.

---

## Things to note

The wireframes served as a starting reference during the early development stages of Avarts. The end product does differ slightly from this version of the wireframes due to design choices in the later weeks of development.