# Project: Sumdays
## Table of contents
# 1. Document Revision History
| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
| 1.1 | 2025-10-07 | added backend/ai api |
| 1.2 | 2025-10-19 | added class diagram and frontend implementation details |
| 1.3 | 2025-10-19 | updated backend class diagram and api list |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-level Architecture
<img width="800" height="400" alt="Image" src="https://github.com/user-attachments/assets/426690da-5ffa-475d-a440-b0e760045424" />

  
High-Level Architecture  
Our project consists of a frontend and a backend.

The frontend is an Android application developed in Kotlin. It uses the Retrofit library for all HTTP communication with the backend API server. This part of the application is responsible for the user interface and all user-facing logic.

The backend server is deployed on an AWS EC2 instance. It is built on Node.js using the Express framework. The server interacts with a MySQL database to store and manage project data.

For authentication, the backend uses bcrypt to securely hash and compare user passwords and generates JWTs (JSON Web Tokens) upon successful login.

The overall architecture follows a standard client-server model:

Retrofit (Android) ↔ Express (Node.js): All user requests, such as logging in or creating a memo, are sent from the Android app to the Express server.

Express (Node.js) ↔ MySQL: The Express server accesses the MySQL database to perform data operations, such as storing new memos or retrieving user information.

JWT: After a successful login, the Express server provides a JWT to the client, which is then used to authenticate subsequent API requests.
### 2.1.2 MVC Diagram
<img width="800" height="400" alt="Image" src="https://github.com/user-attachments/assets/8c8c943b-56a0-4b12-a99f-19ba462cec84" />

Our project follows the MVC (Model–View–Controller) architecture.
The View is the Android app, where users write diaries, add memos, and request AI feedback.
The Controller manages RESTful API endpoints like /api/daily and /api/ai/comment, handling validation, authentication, and data flow between the app and the server.
The Model includes a Database (users, diaries, memos, photos, AI comments) and an AI Module that analyzes text and generates feedback.
All communication uses JSON over HTTPS, ensuring secure and efficient data exchange with a clear separation of roles for maintainability and scalability.
## 2.2. Class Diagrams and Data Models
### 2.2.1 Android Class Diagram
Our project's architecture can be summarized as a structured system with three main roles: the View, the Controller, and the Model.

1. View-Controller Separation
The View and Controller are designed as separate components. The Views are represented by the XML layout files (e.g., activity_login.xml), which are responsible solely for the user interface. The Controllers, on the other hand, are the Activity classes (e.g., LoginActivity, DailyWriteActivity). They act as the central hub, taking user input from the View, processing it, and managing navigation between different screens.

2. Independent Data and Business Logic
Data and business logic are kept independent from the user interface. Data models like Memo and DateCell simply define the data's structure without any logic. The core business logic is handled by dedicated classes such as SessionManager (for authentication), CalendarUtils (for date calculations), and DiaryRepository (for data fetching). These classes operate independently and are called upon by the Controller when needed.

3. The Role of Adapters
Adapters (e.g., MemoAdapter, DayAdapter) serve as a crucial bridge. They take a list of data models and convert them into a format that can be efficiently displayed by UI components like RecyclerView. This approach allows for a clean separation of concerns, ensuring that the UI can be updated efficiently without needing to manage the data directly, leading to a more robust and maintainable architecture.

#### login_registerationActivity

![frontend class diagram-login_registerationActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-login_registerationActivity.png)

#### calendarActivity

![frontend class diagram-calendarActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-calendarActivity.png)

#### DailyReadActivity

![frontend class diagram-DailyReadActivity](https://github.com/user-attachments/assets/f7562c40-3302-4eff-a479-9b0bec6db850)

#### DailySumActivity

![frontend class diagram-DailySumActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-DailySumActivity.png)

#### DailyWriteActivity

![frontend class diagram-DailyWriteActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-DailyWriteActivity.png)

#### StatisticsActivity

![frontend class diagram-StatisticsActivity](https://github.com/user-attachments/assets/be028026-a345-4caa-87bf-8d263f63f831)

### 2.2.2 Backend Class Diagram
![backend class diagram](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/backend_diagram.png)

### 2.2.3 DB Model
![db diagram](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/db_diagram.png)

## 2.3. Implementation Details
### 2.3.1 Frontend
| Class | Method | Parameters | return | Descroption |
|---|---|---|---|----------|
SessionManager | init | context: Context | Unit | Initializes the SharedPreferences and loads the Android KeyStore instance. Generates a new secret key (KEY_ALIAS) if one does not already exist in the KeyStore.
SessionManager | generateSecretKey | None | Unit | Creates a new 256-bit AES key and saves it to the Android KeyStore under KEY_ALIAS. Configures the key with GCM block mode for encryption purposes.
SessionManager | getSecretKey | None | SecretKey | Retrieves the stored SecretKey from the Android KeyStore using KEY_ALIAS.
SessionManager | saveSession | userId: Int, token: String | Unit | Encrypts the authentication token using the secret key and AES/GCM. Stores the user ID, the encrypted token (Base64), and the Initialization Vector (IV/Base64) into SharedPreferences.
SessionManager | getToken | None | String? | Retrieves the encrypted token and IV from SharedPreferences. Decrypts the token using the secret key and the IV/GCM spec. Returns the decrypted token as a String or null if retrieval/decryption fails.
SessionManager | getUserId | None | Int | Retrieves the non-encrypted user ID from SharedPreferences. Returns -1 if the ID is not found.
SessionManager | isLoggedIn | None | Boolean | Checks the login status by attempting to successfully retrieve and decrypt the stored auth token using getToken().
SessionManager | clearSession | None | Unit | Clears all stored session data (user ID, encrypted token, and IV) from SharedPreferences, effectively logging the user out.
DateCell | Constructor | day: Int, isCurrentMonth: Boolean, dateString: String | N/A | Represents a single cell on the calendar grid, storing the day number, a flag indicating if it belongs to the current month, and its full date string (e.g., "YYYY-MM-DD").
MonthData | Constructor | year: Int, month: Int, days: List<DateCell> | N/A | Represents the data for one entire month, including the year, month number, and a list of all DateCell objects for the grid display (including surrounding days).
CalendarLanguage | N/A (Enum Constant) | N/A | N/A | Defines the language used for displaying calendar elements, such as day names (e.g., 'KOREAN', 'ENGLISH').
N/A | getMonthData | year: Int, month: Int | MonthData | Calculates and returns the full data structure for a calendar month. This includes DateCell list padding with days from the previous and next months to ensure a complete calendar grid (35 or 42 cells), calculating the start day of the week based on Sunday being the first day.
DayAdapter | getItemCount | None | Int | Returns the total number of days/cells in the list to be displayed in the calendar grid.
DayAdapter | onCreateViewHolder | parent: ViewGroup, viewType: Int | DayViewHolder | Inflates the layout for a single calendar day cell (R.layout.item_day_cell) and creates a DayViewHolder instance.
DayAdapter | onBindViewHolder | holder: DayViewHolder, position: Int | Unit | Binds the data of a specific DateCell object at the given position to the corresponding DayViewHolder.
DayViewHolder | Constructor | itemView: View | N/A | Initializes the view holder by finding and referencing the internal TextViews for the date circle, day number, and emoji.
DayViewHolder | bind | cell: DateCell, activity: CalendarActivity | Unit | Binds the data to the cell's views and sets up its visual styles based on the date, day of the week, and events. Handles styling for: today's date, weekend colors (Red/Blue), current/other month visibility, and clickable events.
MonthAdapter | getItemCount | None | Int | Returns a very large integer (Int.MAX_VALUE) to enable infinite scrolling for the calendar months.
MonthAdapter | onCreateViewHolder | parent: ViewGroup, viewType: Int | MonthViewHolder | Inflates the layout for a single month's grid container (R.layout.item_month_grid) and creates a MonthViewHolder instance.
MonthAdapter | onBindViewHolder | holder: MonthViewHolder, position: Int | Unit | Calculates the target month by offsetting the current month (baseYearMonth) based on the scroll position. Retrieves the full calendar data for that month using getMonthData and binds it to the view holder.
MonthViewHolder | Constructor | itemView: View | N/A | Initializes the view holder by finding and referencing the internal RecyclerView (rv_day_grid) that will hold the days.
MonthViewHolder | bind | monthData: MonthData, activity: CalendarActivity | Unit | Configures the month grid: sets the GridLayoutManager to 7 columns (for days of the week) and attaches the DayAdapter with the prepared MonthData.days list.
DiaryRepository | getDiary | date: String | String? | Retrieves the diary entry associated with the given date string (e.g., "YYYY-MM-DD") from the in-memory map. Returns the diary text or null if no entry is found.
DiaryRepository | saveDiary | date: String, text: String | Unit | Saves the provided diary text to the in-memory map, using the date string as the unique key. Overwrites any existing entry for that date.
MemoAdapter | onCreateViewHolder | parent: ViewGroup, viewType: Int | MemoViewHolder | Inflates the item layout (R.layout.item_memo) and returns a new MemoViewHolder instance.
MemoAdapter | onBindViewHolder | holder: MemoViewHolder, position: Int | Unit | Binds the data of the memo at the given position to the ViewHolder's TextViews and sets up the item click listener.
MemoAdapter | setOnItemClickListener | listener: OnItemClickListener | Unit | Sets the custom listener interface to handle item click events from the Activity/Fragment.
MemoAdapter | moveItem | fromPosition: Int, toPosition: Int | Unit | Temporarily updates the list order in memory based on a drag-and-drop action and submits the new list to ListAdapter for UI update.
MemoViewHolder | Constructor | view: View | N/A | Initializes the view holder by finding the TextView elements for the memo content and timestamp within the item view.
MemoDiffCallback | areItemsTheSame | oldItem: Memo, newItem: Memo | Boolean | Used by DiffUtil to check if two items represent the same object (compares item IDs).
MemoDiffCallback | areContentsTheSame | oldItem: Memo, newItem: Memo | Boolean | Used by DiffUtil to check if the data content of two items is the same (compares entire object contents).
MemoDao | insert | memo: Memo | suspend Unit | Inserts a new memo into the database.
MemoDao | getMemosForDate | date: String | Flow<List<Memo>> | Retrieves all memos for a specific date, ordered by the memo_order field for drag-and-drop functionality. The result is returned as a Kotlin Flow for real-time updates.
MemoDao | update | memo: Memo | suspend Unit | Updates a single existing memo entry in the database.
MemoDao | updateAll | memos: List<Memo> | suspend Unit | Updates the order or content of multiple memos in a single transaction (used for persisting drag-and-drop order changes).
MemoDao | delete | memo: Memo | suspend Unit | Deletes a specific memo entry from the database.
MemoDatabase | memoDao | None | MemoDao | Returns the Data Access Object (DAO) instance for performing database operations on the Memo entity.
MemoDatabase | getDatabase | context: Context | MemoDatabase | Retrieves the singleton instance of the database. If the instance does not exist, it creates and initializes the Room database with the name "memo_database", handling schema changes via destructive migration.
MemoDragAndDropCallback | getMovementFlags | recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder | Int | Defines the allowed drag directions (UP, DOWN, LEFT, RIGHT) and disables swipe functionality by setting swipe flags to 0.
MemoDragAndDropCallback | onMove | recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder, target: RecyclerView.ViewHolder | Boolean | Handles item movement during drag. Updates the adapter's internal list order (adapter.moveItem), notifies the ViewModel about the change (onMove callback), and returns true to confirm movement.
MemoDragAndDropCallback | onSwiped | viewHolder: RecyclerView.ViewHolder, direction: Int | Unit | Handles item swipe gesture. Calls the onDelete callback to execute the deletion logic in the ViewModel/Activity.
MemoDragAndDropCallback | onSelectedChanged | viewHolder: RecyclerView.ViewHolder?, actionState: Int | Unit | Tracks the state of the drag interaction. Calls onDragStart when dragging begins (ACTION_STATE_DRAG) to show the trash area, and calls onDragEnd when the drag stops (ACTION_STATE_IDLE) to finalize the action and restore item visibility.
MemoDragAndDropCallback | clearView | recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder | Unit | Restores the visual properties of the item view (alpha) after the drag interaction has ended, ensuring it returns to a normal state for recycling.
MemoDragAndDropCallback | onChildDraw | c: Canvas, recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder, dX: Float, dY: Float, actionState: Int, isCurrentlyActive: Boolean | Unit | Customizes how the item view is drawn while dragging. Updates translationX and translationY to move the view visually with the finger, ensuring smooth motion.
MemoMergeAdapter | getItemId | position: Int | Long | Generates a stable unique ID for the item at the given position, using the memo's timestamp hash code.
MemoMergeAdapter | onCreateViewHolder | parent: ViewGroup, viewType: Int | VH | Inflates the memo item layout and creates a new VH (ViewHolder) instance.
MemoMergeAdapter | onBindViewHolder | holder: VH, position: Int | Unit | Binds data to the ViewHolder and sets up two main listeners: OnLongClickListener to initiate drag, and OnDragListener to handle drag events (drop/merge).
MemoMergeAdapter | setOnLongClickListener | v: View | Boolean | Initiates the drag-and-drop process, placing the source index (fromIndex) into localState. Changes the view's opacity and returns true to signal a successful drag start.
MemoMergeAdapter | setOnDragListener | view: View, event: DragEvent | Boolean | Handles drag events. Expands/shrinks the target view scale on ENTERED/EXITED. Executes mergeByIndex on ACTION_DROP using the indices from localState and the target position.
MemoMergeAdapter | getItemCount | None | Int | Returns the total number of memos in the internal list.
MemoMergeAdapter | mergeByIndex | fromIndex: Int, toIndex: Int | Unit | Performs the memo merging logic: concatenates the content of the source and target memos, updates the target memo's content in the list, removes the source memo, and records the operation for undo.
MemoMergeAdapter | undoLastMerge | None | Boolean | Undoes the last merge operation. Pops the MergeRecord from undoStack, restores the target memo's content, and re-inserts the source memo at its original position. Returns true on successful undo, false otherwise.
VH | Constructor | itemView: View | N/A | Initializes the ViewHolder, linking the content and timestamp TextViews.
VH | bind | m: Memo | Unit | Sets the text content and timestamp onto the ViewHolder's TextViews.
MemoRepository | insert | memo: Memo | suspend Unit | Inserts a new memo into the database by calling the corresponding DAO method.
MemoRepository | getMemosForDate | date: String | Flow<List<Memo>> | Retrieves all memos for the specified date, ordered by the stored position. Returns a Flow for reactive updates to the UI.
MemoRepository | update | memo: Memo | suspend Unit | Updates the content of a single existing memo in the database.
MemoRepository | updateAll | memos: List<Memo> | suspend Unit | Updates multiple memo entries simultaneously (typically used to persist changes in the drag-and-drop order).
MemoRepository | delete | memo: Memo | suspend Unit | Deletes a specific memo entry from the database.
MemoViewModel | getMemosForDate | date: String | LiveData<List<Memo>> | Retrieves the list of memos for the specified date from the repository, converts the reactive Flow stream to a lifecycle-aware LiveData object for UI observation.
MemoViewModel | insert | memo: Memo | Unit | Starts a coroutine to insert a new memo into the database via the repository.
MemoViewModel | update | memo: Memo | Unit | Starts a coroutine to update an existing memo's content in the database.
MemoViewModel | updateAll | memos: List<Memo> | Unit | Starts a coroutine to update multiple memos simultaneously, typically used to persist changes to the order field after drag-and-drop.
MemoViewModel | delete | memo: Memo | Unit | Starts a coroutine to delete a specific memo from the database.
MemoViewModelFactory | create | modelClass: Class<T> | T | Factory method required to instantiate the MemoViewModel with the necessary dependency (MemoRepository). Throws an exception if the provided model class is incorrect.
AuthApiService | login | request: LoginRequest | Call<LoginResponse> | Sends a POST request to the /api/login endpoint. It serializes the LoginRequest object into JSON for the request body and expects a LoginResponse upon successful completion.
AuthApiService | signup | request: SignupRequest | Call<SignupResponse> | Sends a POST request to the /api/signup endpoint. It serializes the SignupRequest object into JSON for the request body and expects a SignupResponse upon successful completion.
CalendarActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets the content view, initializes the ThreeTenABP library, finds all necessary views (ViewPager, TextViews, Buttons), and calls setup methods to configure the calendar and listeners.
CalendarActivity | setStatisticBtnListener | None | Unit | Sets an OnClickListener on the statistics button (statistic_btn) to display a temporary toast message indicating future functionality.
CalendarActivity | setNavigationBar | None | Unit | Sets up the click listeners for the bottom navigation bar buttons (btnCalendar, btnDaily, btnInfo). Handles navigation to other main screens like DailyWriteActivity.
CalendarActivity | setCustomCalendar | None | Unit | Configures the infinite scrolling calendar: initializes the MonthAdapter, sets up the day-of-week header (handling language and color), sets the ViewPager2 to the starting position, and implements page change listeners for month switching.
CalendarActivity | updateMonthYearTitle | position: Int | Unit | Calculates the target YearMonth based on the current ViewPager2 position offset. Formats and updates the tvMonthYear TextView with the correct month and year string, respecting the set currentLanguage.
CalendarActivity | loadEventData | None | Unit | Loads mock event data (emojis) into the emojiMap for testing purposes. This function is marked for future replacement with a database query.
CalendarActivity | getEventEmoji | dateString: String | String? | Retrieves the event emoji associated with a specific date string from the emojiMap. This function is called by the DayAdapter to decorate calendar cells.
DailyReadActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets up view binding, calls methods to initialize the date, sets up click listeners, and updates the initial UI content.
DailyReadActivity | initializeDate | None | Unit | Retrieves the date string passed via Intent. Attempts to parse it into the currentDate Calendar instance using the repository key format ("YYYY-MM-dd"). Defaults to the current system date if parsing fails or no date is provided.
DailyReadActivity | setupClickListeners | None | Unit | Configures listeners for navigation (prev/next day), inline editing (editInplaceButton), saving (saveButton), and switching to the memo editing screen (editMemosButton).
DailyReadActivity | changeDate | amount: Int | Unit | Modifies the currentDate by the given number of days (amount) and calls updateUI to refresh the view with the new date's content.
DailyReadActivity | updateUI | None | Unit | Updates the TextView showing the date in display format ("MM-dd"). Retrieves the diary content for the current date from DiaryRepository and sets it on the diaryContentEditText.
DailyReadActivity | toggleEditMode | isEditing: Boolean | Unit | Switches the UI between read-only mode (TextView visible) and editing mode (EditText visible). Handles copying content, setting focus, managing soft keyboard visibility, and switching between the Edit and Save buttons.
DailyReadActivity | saveDiaryContent | None | Unit | Retrieves the text from the diaryContentEditText, formats the current date as the key, and saves the content to the DiaryRepository.
DailyReadActivity | showKeyboard | view: View | Unit | Forces the soft input keyboard to appear and display over the specified View (typically an EditText).
DailyReadActivity | hideKeyboard | view: View | Unit | Hides the soft input keyboard from the window of the specified View.
DailySumActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets the content view, retrieves the date, and sets up click listeners for navigation (back/skip), the undo button, and the drag-merge adapter with temporary mock data.
DailySumActivity | setupNavigationBar | None | Unit | Configures the click listeners for the bottom navigation buttons (btnCalendar, btnDaily, btnInfo) to handle navigation to the respective activities.
DailyWriteActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets up edge-to-edge display, calls initViews, processes the incoming Intent via handleIntent, and sets up click listeners and the navigation bar.
DailyWriteActivity | onNewIntent | intent: Intent | Unit | Overrides the method to handle new Intents (e.g., navigating to today's date) when the activity is already running, updating the internal date and memo list.
DailyWriteActivity | initViews | None | Unit | Initializes all UI components, sets up the RecyclerView with LinearLayoutManager and MemoAdapter, defines item click listeners (for editing), and attaches ItemTouchHelper with MemoDragAndDropCallback for drag/swipe functionality.
DailyWriteActivity | handleIntent | intent: Intent? | Unit | Retrieves the target date from the Intent (defaulting to today), updates the date TextView, and starts observing the memo list for that date from MemoViewModel to update the RecyclerView.
DailyWriteActivity | showEditMemoDialog | memo: Memo | Unit | Displays an AlertDialog allowing the user to edit the content of an existing memo. Calls memoViewModel.update if the content is modified.
DailyWriteActivity | setupClickListeners | None | Unit | Sets up listeners for readDiaryButton (navigates to DailyReadActivity) and sendIcon (saves new memo). When saving a memo, it creates a new Memo object with the current time and order, calls memoViewModel.insert, clears the input field, and hides the keyboard.
DailyWriteActivity | setupNavigationBar | None | Unit | Configures the click listeners for the bottom navigation buttons (btnSum, btnCalendar, btnDaily, btnInfo) to handle navigation, including specific logic to navigate to today's date from a past/future date.
DailyWriteActivity | onDragEnd | N/A (Callback Logic) | Unit | Logic embedded in initViews ItemTouchHelper callback. Executes when a drag interaction ends, updating the order field for all memos in the current list and persisting the changes via memoViewModel.updateAll.
DailyWriteActivity | onDelete | position: Int (Callback Logic) | Unit | Logic embedded in initViews ItemTouchHelper callback. Executes when an item is swiped, retrieves the memo at that position, and calls memoViewModel.delete.
LoginActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets up view binding using ActivityLoginBinding, applies edge-to-edge layout settings, and calls setupListeners to configure UI interactions.
LoginActivity | setupListeners | None | Unit | Sets up click listeners for the main login button (loginButton), signup link (signupText), and skip link (skipText), initiating the respective actions or navigation.
LoginActivity | handleLogin | None | Unit | Contains the core logic for user authentication. Validates input fields, creates a LoginRequest object, and sends an asynchronous login request to the server via Retrofit.
LoginActivity | onResponse (Callback) | call: Call<LoginResponse>, response: Response<LoginResponse> | Unit | Handles the server's response to the login attempt. On success (HTTP 2xx and body success flag), it calls SessionManager.saveSession, displays a success toast, and navigates to CalendarActivity. On failure, it displays an appropriate error message.
LoginActivity | onFailure (Callback) | call: Call<LoginResponse>, t: Throwable | Unit | Handles network errors or other failures that occur during the request process. Logs the error and displays a generic network error toast to the user.
MainActivity | onCreate | savedInstanceState: Bundle? | Unit | The entry point of the application. It initializes the SessionManager and checks the user's login status. Navigates the user to either the CalendarActivity or the LoginActivity based on the result.
MainActivity | MapsToCalendar | None | Unit | Creates an Intent to navigate to CalendarActivity. Calls finish() to remove the current activity from the back stack.
MainActivity | MapsToLogin | None | Unit | Creates an Intent to navigate to LoginActivity. Calls finish() to remove the current activity from the back stack.
RegisterationActivity | onCreate | savedInstanceState: Bundle? | Unit | Initializes the activity, sets up view binding using ActivityRegisterationBinding, applies edge-to-edge layout, and calls setupListeners to configure UI interactions.
RegisterationActivity | setupListeners | None | Unit | Configures the click listener for the signup button (signupButton), directing the interaction flow to the handleSignup method.
RegisterationActivity | handleSignup | None | Unit | Handles user signup. Validates nickname, email, and password inputs. Creates a SignupRequest and sends an asynchronous signup request to the API service using Retrofit.
RegisterationActivity | onResponse (Callback) | call: Call<SignupResponse>, response: Response<SignupResponse> | Unit | Processes the server's response. On success, it displays a success toast and closes the activity. On failure (either API logic failure or HTTP error), it displays a detailed error toast to the user.
RegisterationActivity | onFailure (Callback) | call: Call<SignupResponse>, t: Throwable | Unit | Handles network connectivity issues or other request failures. Displays a toast message indicating the network error.
UserStatus | getUserId | None | String | Returns a hardcoded user ID string ("user").

### 2.3.2 Backend
# 🧩 Implementation Details — Backend (Node.js + Express)

## **1. AuthController**
> Handles user authentication (login & signup).

- **`login(req, res)`**  
  Validates email and password, queries the `users` table, compares hashed password using **bcrypt**, and returns a **JWT** token with user info.  

- **`signup(req, res)`**  
  Checks for duplicate email, hashes the password, inserts a new user into the `users` table, and returns a success response.  

---

## **2. DailyController**
> Manages CRUD operations for daily diary entries.

- **`getDailyEntry(req, res)`**  
  Retrieves diary data, memos, photos, and AI comments for a given date.  
  Supports `include` and `exclude` filters for selective fields.  

- **`createDailyEntry(req, res)`**  
  Inserts a new record into the `daily_entries` table if it doesn’t already exist for the date.  

- **`updateDailyEntry(req, res)`**  
  Updates fields (`icon_name`, `diary`, `ai_comment`) for an existing diary entry.  

- **`deleteDailyEntry(req, res)`**  
  Deletes a diary entry and its linked memos and photos from all tables.  

---

## **3. MemosController**
> Handles memo creation, editing, deletion, and reordering.

- **`createMemo(req, res)`**  
  Inserts a new memo linked to a `daily_entry` via foreign key.  

- **`updateMemo(req, res)`**  
  Updates memo fields such as content, time, or order.  

- **`deleteMemo(req, res)`**  
  Deletes a memo from the `memos` table by `inner_id`.  

- **`reorderMemos(req, res)`**  
  Reorders memos by updating the `order` field based on the client’s order map.  

---

## **4. PhotosController**
> Manages photo creation, deletion, and reordering for diary entries.

- **`createPhoto(req, res)`**  
  Inserts a base64-encoded photo into the `photos` table linked to a diary entry.  

- **`deletePhoto(req, res)`**  
  Deletes a photo record from the `photos` table using `inner_id`.  

- **`reorderPhotos(req, res)`**  
  Updates photo order numbers for consistent display.  

---

## **5. DB Connection (db/db.js)**
> Handles MySQL connection pooling and query execution.

- **`mysql.createPool()`**  
  Creates a shared connection pool for efficient DB access.  

- **`pool.query(sql, params)`**  
  Executes parameterized queries to prevent SQL injection.  

- **`connection.release()`**  
  Ensures DB connections are properly returned to the pool after each query.  

---

## **🧠 Notes**
- Each controller is mapped to routes via the main router (e.g., `/api/auth`, `/api/db/daily`, `/api/db/memos`, `/api/db/photos`).  
- All responses follow **JSON** format for consistent client communication.  
- Environment variables (`.env`) store sensitive data such as DB credentials and JWT secrets.  
- This structure ensures modular, maintainable, and scalable backend design.  


### 2.3.3 API Endpoints — Daily Entry & AI Service
## 💾 DB: Daily Entry

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Get a Daily Entry | Retrieve all entry data (diary, memos, photos, ai_comment, icon_name, etc.) for a specific date | `/api/daily/{date}` | GET |
| Get Specific Fields | Retrieve only selected fields (e.g., diary, memos, photos) | `/api/daily/{date}?include=f1,f2` | GET |
| Get Excluding Fields | Retrieve entry data excluding specific fields | `/api/daily/{date}?exclude=f1,f2` | GET |
| Create a Daily Entry | Create a new daily entry (initialize basic structure) | `/api/daily` | POST |
| Update a Daily Entry | Update fields of an entry (icon_name, diary, ai_comment, etc.) | `/api/daily/{date}` | PATCH |
| Delete a Daily Entry | Delete an entry and all related data for a specific date | `/api/daily/{date}` | DELETE |

<details>
<summary>📄 GET /api/daily/{date}</summary>

```json
{
  "date": "2025-10-14",
  "icon_name": "happy",
  "diary": "It was a peaceful day.",
  "ai_comment": "You did great today!",
  "memos": [
    { "inner_id": 1, "order": 2, "content": "Morning walk", "memo_time": "08:30" },
    { "inner_id": 2, "order": 1, "content": "Had coffee", "memo_time": "10:00" }
  ],
  "photos": [
    { "inner_id": 1, "order": 1, "base64Image": "data:image..." },
    { "inner_id": 2, "order": 2, "base64Image": "data:image..." }
  ]
}
```
- Returns all fields (icon_name, diary, ai_comment, memos, photos)  
- If a field is empty:  
  - 1:1 fields (`icon_name`, `diary`, `ai_comment`) → `""`  
  - 1:N fields (`photos`, `memos`) → `[]`
</details>


<details>
<summary>📄 PATCH /api/daily/{date}</summary>

```json
{
  "icon_name": "happy",
  "diary": null,
  "ai_comment": ""
}
```
- 모든 필드는 optional  
- 삭제하고 싶은 필드는 `""` 로 전달  
- 기존 데이터 유지하려면 필드 생략  
</details>

<details>
<summary>📄 POST /api/daily</summary>

```json
{
  "date": "2023-10-20"
}
```
</details>

---

## 📝 DB: Memo (Nested under Daily Entry)

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Add Memo | Add a memo and register it in the DB | `/api/daily/{date}/memos` | POST |
| Modify Memo | Update an existing memo | `/api/daily/{date}/memos/{inner_id}` | PATCH |
| Delete Memo | Delete an existing memo | `/api/daily/{date}/memos/{inner_id}` | DELETE |
| Change Memo Order | Change the display order of memos | `/api/daily/{date}/memos/order` | PATCH |

<details>
<summary>📄 POST /api/daily/{date}/memos</summary>

```json
{
  "content": "Had dinner",
  "time": "23:11",
  "inner_id": 3,
  "order": 3
}
```
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/memos/{inner_id}</summary>

```json
{
  "content": "Skipped dinner",
  "time": "23:10",
  "order": 3
}
```
- `inner_id`: immutable  
- `order`: must be consecutive starting from 1, no duplicates  
- All parameters optional  
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/memos/order</summary>

```json
{
  "1": 2,
  "2": 1,
  "3": 3
}
```
- Key: `inner_id` (string)  
- Value: new `order` value  
</details>

---

## 📸 DB: Photo (Nested under Daily Entry)

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Upload Photo | Upload a user photo and register it in the DB | `/api/daily/{date}/photos` | POST |
| Delete Photo | Delete a registered photo | `/api/daily/{date}/photos/{inner_id}` | DELETE |
| Change Photo Order | Change the display order of photos | `/api/daily/{date}/photos/order` | PATCH |

<details>
<summary>📄 POST /api/daily/{date}/photos</summary>

```json
{
  "base64Image": "data:image...",
  "inner_id": 3,
  "order": 3
}
```
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/photos/order</summary>

```json
{
  "1": 2,
  "2": 1,
  "3": 3
}
```
- Key: `inner_id` (string)  
- Value: updated `order` value  
</details>

---

## 🤖 AI Features

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Merge two memos | - | `/api/ai/merge` | POST |
| Summarize a single diary | Analyze a diary: summary, emotion score, emoji, feedback | `/api/ai/analyze` | POST |
| Summarize week | - | `/api/ai/summarize-week` | POST |
| Summarize month | - | `/api/ai/summarize-month` | POST |
| image->text; diary | Convert diary image to text (must extract date) | `/api/ai/ocr/diary` | POST |
| image->text; memo | Convert memo image to text | `/api/ai/ocr/memo` | POST |
| speech->text | Convert voice memo to text | `/api/ai/stt/memo` | POST |
| extract style | Extract diary writing style from image/DB diaries | `/api/ai/extract-style` | POST |

<details>
<summary>📄 POST /api/ai/merge</summary>

- Request
1. merge to memo

```json
{
    "memos": [
        {"id": 1, "content": "아침으로 빵을 먹었다.", "order": 1},
        {"id": 3, "content": "저녁을 가족과 먹었다.", "order": 2},
        {"id": 2, "content": "점심은 친구와 맛있게 먹었다.", "order": 3}
    ],
    "end_flag": false
}
```
2. merge to diary

```json
{
    "memos": [
        {"id": 1, "content": "아침으로 빵을 먹었다.", "order": 1},
        {"id": 3, "content": "저녁을 가족과 먹었다.", "order": 2},
        {"id": 2, "content": "점심은 친구와 맛있게 먹었다.", "order": 3}
    ],
    "end_flag": true
}
```

- Response
1. merge to memo

```json
{
    "success": true,
    "merged_content": {
        "merged_content": "오늘은 차분하게 흘러간 하루였다. 아침으로 빵을 먹으며 하루를 시작했고, 저녁은 가족과 함께 보내며 따뜻한 시간을 보냈다. 점심은 친구와 맛있게 먹었다. 이렇게 작은 순간들이 모여 오늘을 완성했다."
    }
}
```

2. merge to diary

```json
{
    "success": true,
    "result": {
        "ai_comment": "일상의 소소한 행복을 느끼며 가족과 친구와의 시간을 즐겼다.",
        "analysis": {
            "emotion_score": 0.6,
            "keywords": [
                "아침 빵",
                "가족과 저녁",
                "친구와 점심",
                "일상 기록"
            ]
        },
        "diary": "오늘의 하루를 기록한다. 아침으로 빵을 먹었다. 저녁은 가족과 함께 보냈다. 점심은 친구와 맛있게 먹었다.",
        "entry_date": null,
        "icon": "📖",
        "user_id": null
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/analyze</summary>

- Request  

```json
{
    "diary":"오늘은 산책하면서 생각이 많았던 하루였다."
}
```

- Responce  

```json
{
    "success": true,
    "result": {
        "ai_comment": "산책 속에서 생각이 많았지만 차분한 자아성찰로 마무리된 하루였습니다.",
        "analysis": {
            "emotion_score": 0,
            "keywords": [
                "산책",
                "생각",
                "사유",
                "자아성찰"
            ]
        },
        "diary": "오늘은 산책하면서 생각이 많았던 하루였다.",
        "entry_date": null,
        "icon": "🤔",
        "user_id": null
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/summarize-week</summary>

</details>

<details>
<summary>📄 POST /api/ai/summarize-month</summary>

</details>

<details>
<summary>📄 POST /api/ai/ocr/diary</summary>

</details>

<details>
<summary>📄 POST /api/ai/ocr/memo</summary>

</details>

<details>
<summary>📄 POST /api/ai/stt/memo</summary>

- Request

```json
{
    "content_type": "multipart/form-data",
    "form_fields": {
      "audio": {
        "type": "file",
        "format": ".wav",
        "required": true,
        "description": "Audio file containing user's voice memo."
      }
    }
  }
```

- Response

```json
{
    "success": true,
    "transcribed_text": "테스트 음성입니다."
}
```


</details>

<details>
<summary>📄 POST /api/ai/extract-style</summary>

</details>

---

## ⚙️ Common Rules

| Rule | Description |
|------|--------------|
| Empty field handling | 1:1 → `""`, 1:N → `[]` |
| Delete request (PATCH) | Use `""` to delete a field |
| Order update | JSON keys must be strings (`"1"`, `"2"`, etc.) |
| `inner_id` | Unique and immutable |
| All fields optional | PATCH supports partial updates |

# 3. Testing
## 3.1 Development Testing
The frontend handles the user interface, while the backend manages the core application logic.
### 3.1.1 Frontend Testing
- Setup the Testing Environment:

  - Use [Espresso](https://developer.android.com/training/testing/espresso?hl=ko) for UI testing.

  - Add gradle dependencies as below for unit test.
```
testImplementation("org.mockito:mockito-inline:5.2.0")              
testImplementation("org.jetbrains.kotlin:kotlin-reflect")            
testImplementation("junit:junit:4.13.2")                             
testImplementation("androidx.test.ext:junit:1.1.5")                  
testImplementation("org.robolectric:robolectric:4.12.2")             
testImplementation("androidx.test:core:1.5.0")                       
testImplementation("io.mockk:mockk:1.13.12")                         
testImplementation("io.mockk:mockk-agent:1.13.11")                   
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
testImplementation("com.google.code.gson:gson:2.9.0")                
testImplementation(libs.junit)                                       
```
  - Add gradle dependencies as below for instrumented test.
```
androidTestImplementation(libs.androidx.junit)                       
androidTestImplementation(libs.androidx.espresso.core)               
androidTestImplementation("androidx.test.espresso:espresso-core:3.6.1")
androidTestImplementation("androidx.test.espresso:espresso-intents:3.6.1")
androidTestImplementation("androidx.test.espresso:espresso-contrib:3.6.1")
androidTestImplementation(platform(libs.androidx.compose.bom))
androidTestImplementation(libs.androidx.compose.ui.test.junit4)
```
  - Add gradle dependencies as below for debug/test utility.
```
debugImplementation(libs.androidx.compose.ui.tooling)
debugImplementation(libs.androidx.compose.ui.test.manifest)
```
| Component | Framework | Coverage Goal |
|------------|------------|----------------|
| Repository | JUnit + MockK |  |
| ViewModel |  |  |
| View |  |  |


### 3.1.2 Backend Testing (FastAPI)
## 3.2 Acceptance Testing
# ✅ User Acceptance Testing Plan

| No. | User Story | Expected Behavior | Acceptance Criteria |
|:---:|-------------|------------------|---------------------|
| **1** | The user can create a new memo by entering content and pressing the **“Submit”** button. | When the user inputs text and taps the “Submit” button, a new memo is successfully created and displayed in the memo list. | A new memo item appears in the list immediately after submission. |
| **2** | The user can view the written memos again in **“Read Mode.”** | When the user navigates to Read Mode, previously saved memos are displayed correctly with accurate content. | All saved memos are visible in Read Mode without missing data. |
| **3** | The user can **merge memos by dragging** them together. | When one memo is dragged onto another, both are combined into a single merged memo. | A merged memo replaces the two selected memos and contains combined content. |
| **4** | The user can convert a **photo into a memo** by pressing the **photo input button.** | When the user selects a photo, the app extracts its text or content and creates a memo automatically. | The photo’s text is successfully recognized and added as a memo entry. |
| **5** | The user can create a memo through **voice input** by pressing the **microphone button.** | When the user speaks after pressing the microphone button, the speech is converted into text and saved as a memo. | The memo text matches the spoken input accurately. |

