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

### 2.3.1 Backend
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


### 2.3.2 API Endpoints — Daily Entry & AI Service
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
testImplementation("org.jetbrains.kotlin:kotlin-test:2.0.21")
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
- Node.js Express Server

- Flask Server
    - Testing Environment Setup: ```pip install pytest pytest-cov coverage```  

    - Testing Result

```
_________________ coverage: platform win32, python 3.10.18-final-0 __________________ 

Name                                      Stmts   Miss  Cover   Missing
-----------------------------------------------------------------------
ai\services\analysis\diary_service.py        22      0   100%
ai\services\analysis\routes.py               36      0   100%
ai\services\analysis\summary_service.py      47      0   100%
ai\services\extract\routes.py                 4      0   100%
ai\services\image\image_service.py           55      2    96%   46, 98
ai\services\image\routes.py                  27      4    85%   26-27, 43-44
ai\services\merge\merge_service.py           19      1    95%   24
ai\services\merge\routes.py                  23      2    91%   49-50
ai\services\stt\routes.py                    14      1    93%   20
ai\services\stt\stt_service.py               13      1    92%   22
-----------------------------------------------------------------------
TOTAL                                       260     11    96%
===================== 16 passed, 3 warnings in 88.21s (0:01:28) ===================== 

```
## 3.2 Acceptance Testing
# ✅ User Acceptance Testing Plan

| No. | User Story | Expected Behavior | Acceptance Criteria |
|:---:|-------------|------------------|---------------------|
| **1** | The user can create a new memo by entering content and pressing the **“Submit”** button. | When the user inputs text and taps the “Submit” button, a new memo is successfully created and displayed in the memo list. | A new memo item appears in the list immediately after submission. |
| **2** | The user can view the written memos again in **“Read Mode.”** | When the user navigates to Read Mode, previously saved memos are displayed correctly with accurate content. | All saved memos are visible in Read Mode without missing data. |
| **3** | The user can **merge memos by dragging** them together. | When one memo is dragged onto another, both are combined into a single merged memo. | A merged memo replaces the two selected memos and contains combined content. |
| **4** | The user can convert a **photo into a memo** by pressing the **photo input button.** | When the user selects a photo, the app extracts its text or content and creates a memo automatically. | The photo’s text is successfully recognized and added as a memo entry. |
| **5** | The user can create a memo through **voice input** by pressing the **microphone button.** | When the user speaks after pressing the microphone button, the speech is converted into text and saved as a memo. | The memo text matches the spoken input accurately. |

