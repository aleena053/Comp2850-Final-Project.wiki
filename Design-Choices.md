## Design Choices
 
This section explains the key architectural and implementation decisions made during development, covering both the mobile client and the backend server.
 
### Role-Based Architecture
 
One of the foundational design decisions was to implement a role-based user system with three distinct roles: casual runner, athlete, and trainer. This was driven by the need for each user type to have a meaningfully different experience without requiring separate applications.
 
The role is stored in the database at registration and retrieved at login. On the client side, the `Main` activity reads the stored role from `SessionManager` and routes the user to either `TrainerDashboard` or `AthleteDashboard`. This gate-keeping pattern ensures users only ever see screens and data relevant to them.
 
> A casual runner and an athlete share the same dashboard but differ in the depth of features they are expected to use, particularly around training plans and competition management.
 
### Session Management
 
Rather than implementing a token-based authentication system (e.g., JWT), the application uses a local `SessionManager` class backed by Android's `SharedPreferences`. The user's ID, name, email, and role are persisted to local storage after a successful login and cleared on logout.
 
This approach was chosen for simplicity. It avoids the complexity of token refresh flows and server-side session tables while enabling persistent login across app restarts. The trade-off is that sessions are not invalidated server-side, which would be a concern in a production deployment.
 
### Retrofit for Network Calls
 
Retrofit2 was chosen as the HTTP client library due to its tight integration with OkHttp, its annotation-based interface definition, and its widespread use in Android development. The `ApiService` interface declaratively defines all endpoints using `@GET`, `@POST`, `@PUT`, and `@DELETE` annotations, keeping network code clean and centrally defined.
 
A single `RetrofitClient` singleton provides the Retrofit instance configured with the backend base URL. All API calls are made asynchronously using Retrofit's `enqueue()` method with callback-based result handling in each Activity.
 
### Activity-Based Navigation
 
The Android client uses traditional Activity-based navigation rather than the more modern Fragment/NavGraph approach. Each screen is a separate Activity, and navigation is performed via Intents with extras. This keeps each screen fully self-contained and reduces the complexity of fragment back-stack management.
 
User data (user ID, name, email, role) is passed between Activities via Intent extras, ensuring each screen has the information it needs without requiring a shared ViewModel or global state object.
 
### Sport-Specific Workout Handling
 
Gym workouts are handled differently from other sports. When the selected sport is `Gym`, the workout does not capture distance or pace and instead requires at least one exercise entry with sets, reps, and weight. For outdoor sports, distance, pace, and heart rate are captured instead.
 
This branching logic exists in both the Flask backend (input validation) and the Android frontend (dynamic form fields). The `LogWorkout` activity dynamically shows or hides fields based on the selected sport, providing a contextually appropriate form for each case.
 
### Automatic Personal Best Detection
 
When a competition result is submitted, the backend automatically determines whether the new finish time is a personal best for that event type. It compares the submitted time against all existing results for that user and event type.
 
If the new result is a personal best, the backend sets `is_personal_best = 1` on the new record and resets the flag to `0` on all prior results for that event type. This logic also runs when a result is updated or deleted, ensuring the PB flag is always accurate without any client-side involvement.
 
### Dual Conversation Types
 
The messaging system supports two conversation types: `direct` (one-to-one) and `group`. For direct conversations, the backend checks for an existing conversation between the two users before creating a new one, preventing duplicate threads. Group conversations support adding members by username, leaving, and automatically deleting the conversation record when the last member leaves.
 
Messages are fetched on demand each time the chat screen is opened, which is appropriate for the current usage scale and avoids the complexity of real-time WebSocket connections.
 
### Custom Views
 
Two custom Android Views were implemented to display data visually:
 
- **`WeeklyDistanceChartView`:** A custom `View` subclass that draws a 7-day bar chart of daily workout distances using the `Canvas` API. Data is provided by the `/dashboard-stats` endpoint. Built from scratch to avoid unnecessary third-party charting library dependencies.
- **`CompetitionCalendarView`:** A custom calendar widget that highlights competition dates with a coloured marker, responds to month navigation, and emits a callback when a date is tapped.