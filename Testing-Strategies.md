## 3. Testing Strategies
 
This section describes the testing approaches applied to verify the correctness of FitTrack Pro, covering both the Android client and the Flask backend API.
 
### 3.1 Testing Overview
 
Testing was conducted at multiple levels. Unit tests were written for isolated logic, instrumented tests were written for Android-specific behaviour, and backend endpoints were verified through manual API testing.
 
| Level | Tool / Method | Scope |
|---|---|---|
| Unit Tests (Android) | JUnit 4 (`ExampleUnitTest`, `AppLogicTests`) | Pure Kotlin logic, no Android runtime needed |
| Instrumented Tests (Android) | JUnit 4 + `AndroidJUnit4` runner (`AppLogicTest`) | Logic tests run on Android device or emulator |
| API Testing (Backend) | Manual testing via HTTP client | Flask endpoints, validation, database integrity |
| UI Testing (Manual) | Device emulator / physical device | Navigation flows, form validation, data display |
 
### 3.2 Android Unit Tests
 
Standard JUnit unit tests are in the `test` source set and run on the JVM without requiring an Android device. The `ExampleUnitTest` is a baseline test that confirms the JUnit setup is functional by verifying basic arithmetic, ensuring the test runner is configured correctly.
 
### 3.3 Android Instrumented Tests
 
Instrumented tests in the `androidTest` source set run on a connected device or emulator. The `AppLogicTests` class contains five targeted tests:
 
| Test Method | Description | Assertion |
|---|---|---|
| `testWorkoutHistoryUpdate` | Simulates adding a workout to a list and verifies the list grows correctly. | List size == 3 and contains the new entry |
| `testCalendarMarkerLogic` | Checks that a known competition date is correctly identified in a dates list. | `shouldShowMarker == true` |
| `testCompetitionDateSorting` | Verifies that a past event year is categorised as `"Past"` rather than `"Upcoming"`. | `category == "Past"` |
| `testMessageValidation` | Confirms that an empty string is treated as an invalid (unsendable) message. | `isMessageValid == false` |
| `testAccountTypeNavigation` | Tests that a `"Business"` user type maps to the `"ClientManagement"` page. | `actualPage == "ClientManagement"` |
 
### 3.4 Backend API Testing
 
The Flask backend was tested manually during development by sending HTTP requests to each endpoint and verifying the response body, status code, and database state.
 
#### Authentication
 
- Valid signup with all required fields returns `201` with user details.
- Signup with a duplicate email or username returns `409`.
- Signup with missing fields returns `400`.
- Login with correct credentials returns `200` with the full user profile.
- Login with an incorrect password returns `401`.
#### Workouts
 
- Creating a gym workout without exercises returns `400`.
- Creating a gym workout with valid exercises inserts a `Workout` record and multiple `WorkoutExercise` records.
- Submitting a non-positive duration returns `400`.
- Fetching workouts returns a correctly sorted list with exercise summaries for gym entries.
- Updating a workout correctly replaces `WorkoutExercise` records when sport is Gym.
- Deleting a non-existent workout returns `404`.
#### Competitions and Results
 
- Adding a result with a faster finish time sets `is_personal_best = 1` and resets the flag on prior results of the same event type.
- Deleting a personal best result correctly recalculates and assigns the new personal best.
- Updating a result triggers a full PB recalculation across all results for that event type.
#### Messaging
 
- Creating a direct conversation between two users returns the existing `conversation_id` if one already exists (idempotent).
- Sending a message from a user not in the conversation returns `403`.
- Leaving a group with only one remaining member deletes the conversation.
### 3.5 Input Validation Strategy
 
Both the backend and the Android frontend perform input validation. The frontend prevents invalid form submissions using local checks before making API calls. The backend performs independent validation and never trusts the client, returning structured error messages with appropriate HTTP status codes.
 
Numeric fields (distance, duration, pace, heart rate, sets, reps, weight) are checked to be positive values. String fields are stripped of whitespace and checked for emptiness. Foreign keys (`sport_id`, `user_id`, `competition_id`) are verified against the database before insertion.
 
### 3.6 Testing Limitations and Future Improvements
 
The current test suite covers core logic paths but does not include the following, which would be priorities in a production project:
 
- **UI Automation:** Espresso-based tests for navigation flows and form interactions.
- **API Contract Tests:** Automated tests for all backend endpoints using a framework such as pytest.
- **Integration Tests:** End-to-end tests verifying the full flow from the Android client through to the database.
- **Performance Tests:** Load testing the Flask API to understand throughput limits.
- **Security Tests:** Verifying that unauthenticated requests to protected resources are correctly rejected.
---