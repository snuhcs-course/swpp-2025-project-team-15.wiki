# Project: Sumdays
## Table of contents
# 1. Document Revision History
| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
| 1.1 | 2025-10-07 | added backend/ai api |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-level Architecture
<img width="1000" height="500" alt="스크린샷 2025-10-05 035256" src="https://github.com/user-attachments/assets/3be9c4d8-60b5-4f9c-8e16-4c0fdf710d69" />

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
<img width="1000" height="500" alt="스크린샷 2025-10-05 042929" src="https://github.com/user-attachments/assets/1871c39e-85c4-4b24-83fe-2db9821bd817" />

The above diagram is the MVC diagram. Our project follows MVC design pattern and we will request or respond JSON data from Android views to server models via API endpoints.
## 2.2. Class Diagrams and Data Models
### 2.2.1 Android Class Diagram
Our project's architecture can be summarized as a structured system with three main roles: the View, the Controller, and the Model.

1. View-Controller Separation
The View and Controller are designed as separate components. The Views are represented by the XML layout files (e.g., activity_login.xml), which are responsible solely for the user interface. The Controllers, on the other hand, are the Activity classes (e.g., LoginActivity, DailyWriteActivity). They act as the central hub, taking user input from the View, processing it, and managing navigation between different screens.

2. Independent Data and Business Logic
Data and business logic are kept independent from the user interface. Data models like Memo and DateCell simply define the data's structure without any logic. The core business logic is handled by dedicated classes such as SessionManager (for authentication), CalendarUtils (for date calculations), and DiaryRepository (for data fetching). These classes operate independently and are called upon by the Controller when needed.

3. The Role of Adapters
Adapters (e.g., MemoAdapter, DayAdapter) serve as a crucial bridge. They take a list of data models and convert them into a format that can be efficiently displayed by UI components like RecyclerView. This approach allows for a clean separation of concerns, ensuring that the UI can be updated efficiently without needing to manage the data directly, leading to a more robust and maintainable architecture.

<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
Class | Role | Members | Relationships with Other Classes
-- | -- | -- | --
LoginActivity | Login Screen (Controller) | Properties: binding, apiService  Methods: onCreate(), setupListeners(), handleLogin() | - Contains ActivityLoginBinding- Uses AuthApiService- Depends on SessionManager- Creates RegistrationActivity and CalendarActivity
RegistrationActivity | Registration Screen (Controller) | Properties: binding, apiServiceMethods: onCreate(), setupListeners(), handleSignup() | - Contains ActivityRegistrationBinding- Uses AuthApiService- Uses SignupRequest, SignupResponse
DailyWriteActivity | Memo Creation Screen (Controller) | Properties: date, recyclerView, memoAdapter, dateTextViewMethods: onCreate(), onNewIntent(), handleIntent(), setupNavigationBar() | - Contains MemoAdapter- Uses Memo object- Creates DailyReadActivity, SumActivity, CalendarActivity
SumActivity | Summary Screen (Controller) | Properties: date, recyclerView, memoAdapterMethods: onCreate(), setupNavigationBar() | - Contains MemoAdapter- Uses Memo object- Creates DailyWriteActivity, DailyReadActivity, CalendarActivity
DailyReadActivity | Diary Reading Screen (Controller) | Properties: currentDate, repoKeyFormatter, displayFormatterMethods: onCreate(), updateUI() | - Depends on DiaryRepository- Creates DailyWriteActivity (commented out)
CalendarActivity | Calendar Screen (Controller) | Properties: calendarViewPager, tvMonthYear, monthAdapter, emojiMap, currentLanguageMethods: onCreate(), setStatisticBtnListener(), setNavigationBar(), setCustomCalendar(), updateMonthYearTitle(), loadEventData(), getEventEmoji() | - Contains MonthAdapter- Creates DailyWriteActivity- Depends on DayAdapter
SessionManager | Login Session Management | Properties: PREFS_NAME, KEY_USER_ID, sharedPreferences, keyStoreMethods: init(), saveSession(), getToken(), getUserId(), isLoggedIn(), clearSession() | - Used by LoginActivity- Contains SharedPreferences, KeyStore
MemoAdapter | Memo List Adapter | Properties: memoListMethods: onCreateViewHolder(), onBindViewHolder(), getItemCount() | - Contains a List of Memo objects- Creates MemoViewHolder
DayAdapter | Day Cell Adapter | Properties: days, activityMethods: onCreateViewHolder(), onBindViewHolder(), getItemCount()  Inner Class: DayViewHolder | - Contains a List of DateCell objects- Depends on CalendarActivity- Creates DailyReadActivity
MonthAdapter | Month Adapter | Properties: activity, START_POSITION, baseYearMonthMethods: onCreateViewHolder(), onBindViewHolder(), getItemCount()  Inner Class: MonthViewHolder | - Depends on CalendarActivity- Creates DayAdapter and MonthData- Depends on CalendarUtils
CalendarUtils | Calendar Utilities | Methods: getMonthData() | - Uses MonthData and DateCell
Memo | Memo Data Model | Properties: content, timestampType: data class | - Used by MemoAdapter
DateCell | Date Cell Data Model | Properties: day, isCurrentMonth, dateStringType: data class | - Used by DayAdapter- Contained within MonthData
MonthData | Month Data Model | Properties: year, month, daysType: data class | - Used by MonthAdapter and CalendarUtils- Contains a List of DateCell objects

<!--EndFragment-->


### 2.2.2 Backend Class Diagram
<img width="500" height="400" alt="스크린샷 2025-10-05 045705" src="https://github.com/user-attachments/assets/86bdc2d4-0047-407e-8586-a356c7e9f30f" />

### 2.2.3 DB Model
<img width="620" height="1034" alt="Image" src="https://github.com/user-attachments/assets/f4368600-c924-4fd6-92e0-0663176adb08" />

## 2.3. Implementation Details
### 2.3.1 Frontend

### 2.3.2 Backend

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

</details>

<details>
<summary>📄 POST /api/ai/analyze</summary>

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
Frontend focuses on UI and Backend focuses on main logics
### 3.1.1 Frontend Testing
### 3.1.2 Backend Testing (FastAPI)
## 3.2 Acceptance Testing


### test 

# 📘 API Endpoints — Daily Entry & AI Service

---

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

</details>

<details>
<summary>📄 POST /api/ai/analyze</summary>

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
