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
#### 2.3.2.1 API
https://docs.google.com/spreadsheets/d/1MJ_ZW7pfDGD6P6tcOB9NWApBRCmv3Z2C1eo9jW6cCjg/edit?usp=sharing

### 2.3.3 AI
#### 2.3.3.1 API
https://docs.google.com/spreadsheets/d/1MJ_ZW7pfDGD6P6tcOB9NWApBRCmv3Z2C1eo9jW6cCjg/edit?usp=sharing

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

| 기능 | 설명 | Endpoint | Method |
|------|------|-----------|---------|
| Get a Daily Entry | 특정 날짜의 전체 엔트리 데이터(diary, memos, photos, ai_comment, icon_name 등) 조회 | `/api/daily/{date}` | GET |
| Get Specific Fields | 특정 필드(diary, memos, photos 등)만 선택적으로 조회 | `/api/daily/{date}?include=f1,f2` | GET |
| Get Excluding Fields | 특정 필드를 제외한 나머지 엔트리 데이터 조회 | `/api/daily/{date}?exclude=f1,f2` | GET |
| Create a Daily Entry | 새로운 날짜 엔트리를 생성 (기본 구조 초기화) | `/api/daily` | POST |
| Update a Daily Entry | 엔트리의 필드(icon_name, diary, ai_comment 등) 수정 | `/api/daily/{date}` | PATCH |
| Delete a Daily Entry | 특정 날짜의 엔트리 및 관련 데이터 전체 삭제 | `/api/daily/{date}` | DELETE |

<details>
<summary>📄 GET /api/daily/{date}</summary>

```json
{
  "date": "2025-10-14",
  "icon_name": "happy",
  "diary": "오늘 하루는 평화로웠다.",
  "ai_comment": "오늘도 수고했어요!",
  "memos": [
    { "inner_id": 1, "order": 2, "content": "아침 산책", "memo_time": "08:30" },
    { "inner_id": 2, "order": 1, "content": "커피 마심", "memo_time": "10:00" }
  ],
  "photos": [
    { "inner_id": 1, "order": 1, "base64Image": "data:image..." },
    { "inner_id": 2, "order": 2, "base64Image": "data:image..." }
  ]
}
```
- 모든 필드(icon_name, diary, ai_comment, memos, photos) 리턴  
- 값이 없는 경우  
  - 1:1 필드(`icon_name`, `diary`, `ai_comment`) → `""`  
  - 1:N 필드(`photos`, `memos`) → `[]`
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

| 기능 | 설명 | Endpoint | Method |
|------|------|-----------|---------|
| Create Memo | 메모 추가 | `/api/daily/{date}/memos` | POST |
| Modify Memo | 메모 수정 | `/api/daily/{date}/memos/{inner_id}` | PATCH |
| Delete Memo | 메모 삭제 | `/api/daily/{date}/memos/{inner_id}` | DELETE |
| Change Memo Order | 메모 순서 변경 | `/api/daily/{date}/memos/order` | PATCH |

<details>
<summary>📄 POST /api/daily/{date}/memos</summary>

```json
{
  "content": "밥 먹었다",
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
  "content": "밥 안 먹었어",
  "time": "23:10",
  "order": 3
}
```
- `inner_id`: 수정 불가  
- `order`: 1부터 연속된 값, 중복 불가  
- 모든 인자 optional  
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
- Key: `inner_id` (문자열로 전송)  
- Value: 새로운 `order` 값  
</details>

---

## 📸 DB: Photo (Nested under Daily Entry)

| 기능 | 설명 | Endpoint | Method |
|------|------|-----------|---------|
| Upload Photo | 사용자가 첨부한 사진을 업로드하고 DB에 등록 | `/api/daily/{date}/photos` | POST |
| Delete Photo | 등록된 사진 삭제 | `/api/daily/{date}/photos/{inner_id}` | DELETE |
| Change Photo Order | 사진 표시 순서 변경 | `/api/daily/{date}/photos/order` | PATCH |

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
- Key: `inner_id` (문자열로 전송)  
- Value: 변경된 `order` 값  
</details>

---

## 🤖 AI Features

| 기능 | 설명 | Endpoint | Method |
|------|------|-----------|---------|
| Generate AI Comment | AI가 엔트리 내용을 분석하고 코멘트를 생성 | `/api/ai/comment` | POST |
| Analyze Sentiment | 엔트리 전체의 감정 분석 수행 | `/api/ai/sentiment` | POST |
| Summarize Weekly/Monthly | 주간 또는 월간 요약 생성 | `/api/ai/summary` | POST |

<details>
<summary>📄 POST /api/ai/comment</summary>

```json
{
  "date": "2025-10-14",
  "diary": "오늘 하루는 평화로웠다."
}
```
Response:
```json
{
  "ai_comment": "오늘도 수고 많았어요! 편안한 하루였네요."
}
```
</details>

<details>
<summary>📄 POST /api/ai/sentiment</summary>

```json
{
  "text": "오늘은 친구랑 싸워서 기분이 별로였다."
}
```
Response:
```json
{
  "sentiment": "negative",
  "score": 0.24
}
```
</details>

<details>
<summary>📄 POST /api/ai/summary</summary>

```json
{
  "range": "weekly",
  "entries": [
    { "date": "2025-10-10", "diary": "오늘은 피곤했지만 보람찼다." },
    { "date": "2025-10-11", "diary": "하루 종일 비가 왔다." },
    { "date": "2025-10-12", "diary": "가족과 함께 시간을 보냈다." }
  ]
}
```
Response:
```json
{
  "summary": "이번 주는 날씨가 좋지 않았지만, 가족과의 따뜻한 시간이 많았던 주였습니다."
}
```
</details>

---

## ⚙️ Common Rules

| 규칙 | 설명 |
|------|------|
| 빈 필드 처리 | 1:1 → `""`, 1:N → `[]` |
| 삭제 요청 (PATCH) | 삭제할 필드는 `""` 로 전달 |
| Order 변경 요청 | JSON key는 string(`"1"`, `"2"`)로 전송 |
| `inner_id` | 고유 값, 수정 불가 |
| 모든 필드 optional | PATCH 시 일부만 수정 가능 |
