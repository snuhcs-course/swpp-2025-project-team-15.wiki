# Project: Sumdays
## Table of contents
# 1. Document Revision History
| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
| 1.1 | 2025-10-07 | added backend/ai api |
| 1.2 | 2025-10-19 | added class diagram and frontend implementation details |
| 1.3 | 2025-10-19 | updated backend class diagram and api list |
| 1.4 | 2025-11-02 | updated testing plans and results |
| 1.5 | 2025-11-16 | updated class diagram and test results |
| 1.6 | 2025-11-30 | updated class diagram and test results and api |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-level Architecture
<img width="787" height="428" alt="high_level_architecture_new" src="https://github.com/user-attachments/assets/f9d3da16-b128-4e90-b66a-393891089bb0" />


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

![frontend class diagram-DailyReadActivity](https://github.com/user-attachments/assets/6da73d39-d419-4fec-b310-2f8e8404f2cc)

#### DailySumActivity

![frontend class diagram-DailySumActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-DailySumActivity.png)

#### DailyWriteActivity

![frontend class diagram-DailyWriteActivity](https://github.com/user-attachments/assets/241ed407-62cd-473e-8e5b-abb49396103a)

#### StatisticsActivity

<img width="550" height="450" alt="image" src="https://github.com/user-attachments/assets/602038c2-cbf1-49da-be77-7302e4d3c870" />

#### SettingsActivity

<img width="900" height="900" alt="Blank diagram" src="https://github.com/user-attachments/assets/92b24807-c50e-4288-a441-ffe21d20eaf2" />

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
    "end_flag": false,
    "advanced_flag": false,
    "temperature": 0.3,
    "style_examples": [
        "(거친 숨소리) 이건 정말",
        "국가적 보물급이라능!! (코피를 쓱 닦으며) 저장 완료했다는",
        "(안경을 치켜올리며) 이런 곳에서 동지를 만나게 될 줄은 몰랐다능",
        "에엣?! (동공지진) 그, 그건 설정 오류라능! 작가님이 그럴 리가 없다능!! (후다닥 도망간다)"
    ],
    "style_prompt": {
        "character_concept": "히키코모리 성격을 가진 캐릭터로, 사회적 상호작용을 피하고 고립된 삶을 사는 인물. 독특한 취향과 개성을 가지고 있으며, 자신만의 세계관을 가지고 있다.",
        "emotional_tone": "유머러스하고 경쾌한 톤을 유지하면서도, 특정 주제에 대해 강한 애정을 드러내는 경향이 있음.",
        "formality": "비격식적이고 친근한 말투. 대화체로, 가벼운 농담과 속어를 사용.",
        "lexical_choice": "일상적인 언어와 속어를 사용하며, 특정 주제에 대한 고유한 용어를 사용하는 경향이 있음. (예: '돈코츠', '갭모에')",
        "pacing": "빠른 템포로 진행되며, 감정의 변화를 강조하기 위해 호흡을 조절하는 경향이 있음.",
        "punctuation_style": "문장 끝에 감정이나 상황을 강조하기 위해 다양한 구두점을 사용. (예: ... , ! , ? )",
        "sentence_endings": [
            "~라능",
            "~니까",
            "~달까?"
        ],
        "sentence_length": "짧고 간결한 문장이 많고, 때때로 감정의 격렬함에 따라 문장이 길어지기도 함.",
        "sentence_structure": "주어와 동사가 명확하게 드러나는 간단한 문장 구조. 감정이나 상황에 따라 문장이 유동적으로 변화함.",
        "special_syntax": "감정이나 상황을 강조하기 위해 괄호 안에 행동을 추가하거나, 대사 중간에 감정 표현을 삽입하는 방식.",
        "speech_quirks": "특정 단어 끝에 '능'을 붙이는 버릇이 있으며, 감정 표현을 위해 이모티콘이나 행동 묘사를 자주 사용.",
        "tone": "비꼬는 듯하면서도 유머러스한 어투. 캐릭터의 특성을 드러내는 경쾌하고 장난스러운 말투."
    },
    "style_vector": 길이 768의 float list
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
    "end_flag": true,
    "advanced_flag": false,
    "temperature": 0.3,
    "style_examples": [
        "(거친 숨소리) 이건 정말",
        "국가적 보물급이라능!! (코피를 쓱 닦으며) 저장 완료했다는",
        "(안경을 치켜올리며) 이런 곳에서 동지를 만나게 될 줄은 몰랐다능",
        "에엣?! (동공지진) 그, 그건 설정 오류라능! 작가님이 그럴 리가 없다능!! (후다닥 도망간다)"
    ],
    "style_prompt": {
        "character_concept": "히키코모리 성격을 가진 캐릭터로, 사회적 상호작용을 피하고 고립된 삶을 사는 인물. 독특한 취향과 개성을 가지고 있으며, 자신만의 세계관을 가지고 있다.",
        "emotional_tone": "유머러스하고 경쾌한 톤을 유지하면서도, 특정 주제에 대해 강한 애정을 드러내는 경향이 있음.",
        "formality": "비격식적이고 친근한 말투. 대화체로, 가벼운 농담과 속어를 사용.",
        "lexical_choice": "일상적인 언어와 속어를 사용하며, 특정 주제에 대한 고유한 용어를 사용하는 경향이 있음. (예: '돈코츠', '갭모에')",
        "pacing": "빠른 템포로 진행되며, 감정의 변화를 강조하기 위해 호흡을 조절하는 경향이 있음.",
        "punctuation_style": "문장 끝에 감정이나 상황을 강조하기 위해 다양한 구두점을 사용. (예: ... , ! , ? )",
        "sentence_endings": [
            "~라능",
            "~니까",
            "~달까?"
        ],
        "sentence_length": "짧고 간결한 문장이 많고, 때때로 감정의 격렬함에 따라 문장이 길어지기도 함.",
        "sentence_structure": "주어와 동사가 명확하게 드러나는 간단한 문장 구조. 감정이나 상황에 따라 문장이 유동적으로 변화함.",
        "special_syntax": "감정이나 상황을 강조하기 위해 괄호 안에 행동을 추가하거나, 대사 중간에 감정 표현을 삽입하는 방식.",
        "speech_quirks": "특정 단어 끝에 '능'을 붙이는 버릇이 있으며, 감정 표현을 위해 이모티콘이나 행동 묘사를 자주 사용.",
        "tone": "비꼬는 듯하면서도 유머러스한 어투. 캐릭터의 특성을 드러내는 경쾌하고 장난스러운 말투."
    },
    "style_vector": 길이 768의 float list
}

3. advanced_flag는 더 강력한 스타일 적용에 사용됨.

```

- Response
1. merge to memo

```stream response
아침에 빵 먹었지롱~ 가볍게 시작하는게 제일인 것 같아! 저녁은 가족이랑 같이  먹었는데, 별거 없었어. 그저 평범한 하루였지. 점심은 친구랑 맛있게 먹었어! 웃 음 도 터지고, 그런 소소한 순간들이 더 좋아진다니까. 오늘은 특별히 별다른 일  없었지만, 그냥 조용히 흘러가는 하루가 나쁘지 않아! 아, 근데 왜 이렇게 시간이 빨리 가는지 모르겠어. 자고 싶어!!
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

- Request  

```json
{
    "diaries": [
        {
        "date": "2025-10-13",
        "diary": "오늘부터 본격적으로 시험 공부를 시작했다. 오랜만에 책을 오래 보니 집중이 잘 안 된다. 그래도 계획표를 세워두니 마음이 조금 안정됐다.",
        "emoji": "📚",
        "emotion_score": 0.2
        },
        {
        "date": "2025-10-14",
        "diary": "도서관에서 하루 종일 공부했다. 커피를 두 잔이나 마셨지만 졸음을 참기 힘들었다. 그래도 목표했던 양을 끝내서 뿌듯했다.",
        "emoji": "☕",
        "emotion_score": 0.5
        },
        {
        "date": "2025-10-15",
        "diary": "어제 외운 내용이 기억이 잘 나지 않아 속상했다. 나만 뒤처지는 것 같아 불안했다. 그래도 포기하지 않고 조금씩 다시 정리했다.",
        "emoji": "😣",
        "emotion_score": -0.4
        },
        {
        "date": "2025-10-16",
        "diary": "스터디 친구들과 문제를 풀었다. 서로 모르는 부분을 설명해주며 공부하니 재미있었다. 덕분에 자신감이 조금 생겼다.",
        "emoji": "🧠",
        "emotion_score": 0.6
        },
        {
        "date": "2025-10-17",
        "diary": "오늘은 집중이 잘 안 돼서 괜히 SNS만 봤다. 하루가 헛되게 지나간 것 같아 자책했다. 내일부터는 정말 정신 차려야겠다.",
        "emoji": "😔",
        "emotion_score": -0.5
        },
        {
        "date": "2025-10-18",
        "diary": "시험이 코앞이라 긴장감이 높아졌다. 그래도 지금까지 공부한 걸 복습하면서 조금 안심이 됐다. 친구들과 응원 메시지를 주고받았다.",
        "emoji": "✏️",
        "emotion_score": 0.3
        },
        {
        "date": "2025-10-19",
        "diary": "오늘은 드디어 시험이 끝났다! 손에 쥔 펜이 가볍게 느껴졌다. 결과는 모르지만 최선을 다했으니 만족스럽다. 시험이 끝난 해방감이 너무 좋다.",
        "emoji": "🎉",
        "emotion_score": 0.9
        }
    ]
}
```

- Responce  

```json
{
    "success": true,
    "result": {
        "emotion_analysis": {
            "distribution": {
                "positive": 4,
                "neutral": 1,
                "negative": 2
            },
            "dominant_emoji": "🎉",
            "emotion_score": 0.23,
            "trend": "decreasing"
        },
        "highlights": [
            {
                "date": "2025-10-19",
                "summary": "시험이 끝나고 성취감과 해방감을 맛보며 자신감을 느꼈다."
            },
            {
                "date": "2025-10-16",
                "summary": "스터디 친구들과의 협력으로 자신감이 높아지고 즐거운 학습 경험을 했다."
            },
            {
                "date": "2025-10-14",
                "summary": "목표를 완수하여 성취감이 있었으며, 하루 종일 공부를 몰입했다."
            }
        ],
        "insights": {
            "advice": "앞으로는 감정을 인정하고 관리하는 것이 중요하며, 작은 성공들도 자신감으로 연결시켜보세요.",
            "emotion_cycle":"초기 긴장  포기하는 순간  해방감과 성취감으로 전환"
        },
        "summary": {
            "emerging_topics": [
                "공부",
                "긴장",
                "자책",
                "성취감",
                "친구"
            ],
            "overview": "이번 주는 시험 준비 동안의 긴장과 집중, 때로는 좌절과 자책이 교차하며 감정의 기복이 컸습니다. 그러나 마지막 날 시험이 끝나면서 큰 해방감과 성취감을 경험했고, 자신감도 조금 회복되었습니다.",
            "title": "시험 준비와 해방감의 일주일"
        }
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/summarize-month</summary>

- Request  

```json
{
    "user_id": 1234,
    "period": {
        "range_type": "month",
        "start_date": "2025-10-01",
        "end_date": "2025-10-31"
        }
}
```

- Responce  

```
{
    "success": true,
    "result": {
        "insights": {
            "advice": "지금의 어려움이 성장의 밑거름임을 기억하며, 작은 성취를 고무 삼아 지속적으로 자신을 격려하세요. 균형 잡힌 생활이 감정을 안정시키는 핵심임을 명심하고, 미래에 대한 희망을 갖고 앞으로 나아가세요.",
            "emotion_cycle":"불안과 혼란 \n회복과 안정 \n자신감과 성취 \n성숙과 평화 \n희망과 미래를 향한 다짐"
        },
        "summary": {
            "dominant_emoji": "🌟",
            "emerging_topics": [
                "불안",
                "회복",
                "성취감",
                "균형",
                "자기성장"
            ],
            "emotion_score": 0,
            "emotion_statistics": {
                "positive": 0,
                "neutral": 0,
                "negative": 0
            },
            "overview": "월초에는 불안과 혼란으로 시작했으나, 점차 루틴을 통해 안정감을 찾으며 자신감을 회복하는 모습이 흔적입니다. 중간의 성취와 안정적인 리듬이 더해져, 마지막에는 희망적이고 긍정적인 마무리로 마무리되었습니다. 전체적으로 감정은 시작의 어려움을 딛고 성장과 평온으로 향하는 흐름을 보여줍니다.",
            "title": "10월의 성장과 회복"
        },
        "weeks": [
            {
                "average_emotion": -0.5,
                "dominant_emoji": "😔",
                "keywords": [
                    "스트레스",
                    "혼란",
                    "불안",
                    "피로",
                    "실수"
                ],
                "overview": "새로운 프로젝트와 일정이 겹치며 정신없는 한 주였다. 실수도 많았고 자신감이 떨어졌다. 해야 할 일은 많은데 집중이 되지 않아 스스로를 자책했다.",
                "title": "불안한 시작, 혼란스러운 마음",
                "week_range": "2025-10-01~2025-10-07"
            },
            {
                "average_emotion": 0.1,
                "dominant_emoji": "🙂",
                "keywords": [
                    "루틴",
                    "회복",
                    "균형",
                    "대화",
                    "휴식"
                ],
                "overview": "하루하루 계획을 세우고 루틴을 만들며 조금씩 안정감을 되찾았다. 동료와의 대화 속에서 위로를 받았고, 짧은 산책이나 음악 감상이 도움이 되었다.",
                "title": "균형을 찾아가는 시도",
                "week_range": "2025-10-08~2025-10-14"
            },
            {
                "average_emotion": 0.6,
                "dominant_emoji": "😄",
                "keywords": [
                    "성취감",
                    "자신감",
                    "성장",
                    "격려",
                    "진전"
                ],
                "overview": "프로젝트의 중간 발표를 성공적으로 마치며 자신감을 얻었다. 주변의 격려 덕분에 성취감이 커졌다. 남은 과제들에 대한 의욕이 생겼다.",
                "title": "자신감을 되찾다",
                "week_range": "2025-10-15~2025-10-21"
            },
            {
                "average_emotion": 0.4,
                "dominant_emoji": "😊",
                "keywords": [
                    "안정",
                    "여유",
                    "균형",
                    "성숙",
                    "마음의 평화"
                ],
                "overview": "일과 휴식의 균형이 잘 잡히면서 감정이 안정되었다. 스스로의 한계를 인정하고, 완벽하지 않아도 괜찮다는 생각을 하게 되었다. 마음의 여유가 생겼다.",
                "title": "안정된 리듬 속의 성숙",
                "week_range": "2025-10-22~2025-10-28"
            },
            {
                "average_emotion": 0.8,
                "dominant_emoji": "🌟",
                "keywords": [
                    "다짐",
                    "희망",
                    "자기성장",
                    "긍정",
                    "미래"
                ],
                "overview": "한 달을 돌아보며 많이 성장했음을 느꼈다. 여전히 부족한 점은 있지만, 스스로를 믿고 나아가기로 다짐했다. 조용하지만 긍정적인 마무리였다.",
                "title": "새로운 다짐, 다음을 향해",
                "week_range": "2025-10-29~2025-10-31"
            }
        ]
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/ocr/diary</summary>

- Request

```json
multipart/form-data
    - image: multiple files
```

- Response

```json
{
    "success": true,
    "result": [
        {
            "date": "XXXX-06-00",
            "refined_text": "오늘은 일기 쓸게 아무리 생각해도 없다. 여러 가지 사건도 있었지만 쓸 게 없었다. 일기를 오랫동안 안 써서 엄마에게 맹매를 맞았다. 눈물도 나오고 콧물도 나왔다. 일기는 세상에 왜 있을까? 일기가 없으면 안 될까? 일기를 꼭 써야 되나??"
        },
        {
            "date": "XXXX-10-17",
            "refined_text": "G하현 일기\nMON, 10:\n점심을 먹으러 나갔다가 벚나무 길을 걸었다. 까맣게 익어떨어진 버찌가 지나가는 사람들의 발밑에서 톡 터져 바닥을 물들이고 있었다. 초등학교 시절, 가족들과 함께 가까운 산을 오르던 일요일 아침이 떠올랐다. 일요일에 꼭 봐야 하는 텔레비전 프로그램을 포기하고 산에 따라갔던 이유는 올라가는 길에 하나씩 따먹던 버찌와 정상의 절에서 파는 단팥 수수부꾸미였다. 오가와 친가 모두 서울이라서 명절에 조차 시골에 갈 일이 없었던 나에게 나무 열매를 따먹는 일은 엄청나게 재미있고 신기한 놀이였다. 동그란 버찌를 발견하면 일단 입에 넣고 보던 그때와 다르게 이제는 손바닥 위에 올려놓고 그 까만 열매를 가만히 바라만 본다. 매연 가득한 차도의 공기를 떠올리며, 정말 먹어도 되는 걸까 의심하며. 그래도 여전히 나는 벚꽃보다 버찌가 반갑다. 바라보기만 해도 혀끝이 달다."
        },
        {
            "date": "XXXX-XX-XX",
            "refined_text": "나 너를 사랑하는지. 나는 모른다\n단 한 번 너의 얼굴 보기만 해도\n단 한번 너의 눈을 보기만 해도\n마음의 괴로움 모두 사라지니\n어떻게 이런 일이 내게 일어났는지는\n하느님만 아시리!\n나 너를 사랑하는지, 나는 모른다"
        }
    ]
}
```

</details>

<details>
<summary>📄 POST /api/ai/ocr/memo</summary>

- Request

```json
multipart/form-data
    - image: file
    - type: extract | describe
```

- Response

```json
{
    "success": true,
    "type": "describe",
    "result": "The image features a cheerful animated character with short brown hair, wearing a red shirt with a blue number \"1\" on it and black shorts. The character is holding a butterfly net and is posed as if ready to catch something, with a playful expression on their face."
}
```

</details>

<details>
<summary>📄 POST /api/ai/stt/memo</summary>

- Request

```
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

- Request

```
Content-Type: multipart/form-data

diaries(text): ["일기텍스트1", "일기텍스트2", "일기텍스트3"]
images(file): (업로드한 일기 사진 여러 개)
```

- Response

1. 합쳐서 5개 이상이라면 

```json
{
    "success": true,
    "style_vector": [길이 768의 float list],
    "style_examples": [
        "일어나서 물을 한 잔 마셨다",
        "조용히 하루가 지나갔다",
        "일기를 쓰고 자야겠다고 생각했다",
        "창문을 여니 바깥 공기가 들어왔다"
    ],
    "style_prompt": {
        "character_concept": "일상적인 삶을 살아가는 평범한 사람. 감정의 기복이 적고, 단순하고 소소한 일상에서 만족을 찾는 성격.",
        "emotional_tone": "감정의 기복이 적고, 담담하고 소소한 일상에 대한 묘사가 주를 이루며, 약간의 우울함이 느껴짐.",
        "formality": "비격식적인 대화체.",
        "lexical_choice": "일상적인 단어 사용, 전문 용어는 등장하지 않음.",
        "pacing": "느긋하고 여유로운 흐름.",
        "punctuation_style": "기본적인 문장 부호 사용, 과도한 구두점이나 특수기호는 없음.",
        "sentence_endings": [
            "~다",
            "~었다",
            "~겠다"
        ],
        "sentence_length": "짧고 간결한 문장으로 구성되어 있음.",
        "sentence_structure": "주어-서술어 구조가 주를 이루며, 간결한 서술이 많음.",
        "special_syntax": "특별한 문법적 특성은 없음.",
        "speech_quirks": "특별한 말투의 버릇은 없으나, 일상적인 표현이 자주 사용됨.",
        "tone": "담담하고 중립적인 어조."
    }
}
```

2. 5개 미만이라면

```json
{
    "success": false,
    "error": "Request failed with status code 400"
}
```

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

### 2.3.3 Frontend
# 🧩 Implementation Details — Frontend (Kotlin)

## **1. SessionManager**
> Handles user authentication (login & signup). Manage encryption keys directly using AndroidKeyStore and encrypt/decrypt data with Cipher API.

- **`saveSession(userId, token)`**  
  save user information and authentication token in encrypted form, if login is successful. 

- **`getToken()`**  
  get decrypted authentication token

- **`clearSession()`**  
  logout and clear all information

## **2. DailyWriteActivity**

> the activity that user can write memo of the day

- **`addTextMemoToList(context, memoType)`**  
    save text memo to viewModel.

- **` showEditMemoDialog(memo) `**  
    show memo edit dialog when the memo is clicked.

## **3. DailySumActivity**

> the activity that user can merge memoes manually or automatically.

- **`showAllMergedSheet() `**  
    the method that shows all memoes to the screen

- **` showLoading() `**  
    When all merging is done, show loading animation until the loading is done.

## **4. MemoMergeAdapter**

> the class that manages memoes while user is merging memoes in DailySumActivity.

- **`mergeByIndex(fromIndex, toIndex, mergedIds) `**  
    If the MemoList indexes and ids are given to merge as arguments, two memos are merged into one.

- **` mergeTextByIds(mergedIds, endFlag, onPartial)  `**  
    Combine the memo texts corresponding to the given memo IDs using OpenAI. Return the combined sentence.

## **5. CalendarActivity**

> the activity that user can see calendar that summarizes month.

- **`observeMonthlyData(position)`**  
    subscribe monthly data from room database

- **` setCustomCalendar() `**  
    show current month, and enable the user to scroll the calendar.

## **6. DailyReadActivity**

> the activity that user can see the diary and ai comment.

- **`updateUI()`**  
    update UI as current state. called when the elements are changed.

- **` toggleEditMode(isEditing) `**  
    If user selected to edit the diary manually, it changes the activity to edit mode. when it's done, it finishes edit mode.

- **` showReanalysisDialog(updatedContent) `**  
    If edit mode is finished, ask to user if he or she wants to get new ai comment from the modified diary.

---

# 3. Testing
## 3.1 Development Testing
### Testing Rule: 

- **who** : Each developer performs testing **on the parts they developed.**
- **when** : Each developer performs testing **for every pull request.**

The frontend handles the user interface, while the backend manages the core application logic.
### 3.1.1 Frontend Testing
- Setup the Testing Environment:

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
  - Add gradle dependencies as below for debug/test utility.
```
debugImplementation(libs.androidx.compose.ui.tooling)
debugImplementation(libs.androidx.compose.ui.test.manifest)
```
Our project adopts the MVVM (Model–View–ViewModel) architecture.

| Component | Framework | Coverage Goal |
|------------|------------|----------------|
| Repository | JUnit + MockK | >80% |
| ViewModel | JUnit 4 | >80% |
| View | Robolectric + JaCoCo | >80% |

- Testing Result
<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/ad33edd2-f9d2-4f46-9f8c-654904a33aaf" />



### 3.1.2 Backend Testing
- Node.js Express Server
    - Testing Environment Setup: ```npm install``` / ```npx jest --coverage```
    - Goal: > 90%

    - Testing Result

```
--------------------------------|---------|----------|---------|---------|---------------------------------------
File                            | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
--------------------------------|---------|----------|---------|---------|---------------------------------------
All files                       |    90.4 |    84.55 |   83.33 |   91.42 |                                       
 sumdays-backend                |    87.5 |      100 |       0 |    87.5 |                                       
  app.js                        |    87.5 |      100 |       0 |    87.5 | 10                                    
 sumdays-backend/controllers    |   87.44 |    86.56 |   81.81 |   88.03 |                                       
  authController.js             |   93.02 |    93.33 |     100 |   93.02 | 90,111-112                            
  dailyController.js            |   76.92 |       70 |   55.55 |   78.94 | ...91,120,140,148-149,156-157,171,189 
  memosController.js            |   90.76 |    94.44 |     100 |   90.76 | 35,57-58,79,100,127                   
  photosController.js           |   94.33 |    92.85 |     100 |      94 | 50,76,103                             
 sumdays-backend/controllers/ai |   91.02 |     82.6 |   89.47 |   93.19 |                                       
  analyzeController.js          |    87.5 |       80 |   88.88 |   86.36 | 34,48,66-67,157,281                   
  extractController.js          |   89.28 |    71.42 |      50 |   92.59 | 49-50                                 
  mergeController.js            |     100 |    94.73 |     100 |     100 | 72                                    
  ocrController.js              |   89.18 |    83.33 |     100 |   94.28 | 85-86                                 
  sttController.js              |   94.44 |       75 |     100 |     100 | 27                                    
 sumdays-backend/db             |     100 |      100 |     100 |     100 |                                       
  db.js                         |     100 |      100 |     100 |     100 |                                       
 sumdays-backend/routes         |     100 |      100 |     100 |     100 |                                       
  ai.js                         |     100 |      100 |     100 |     100 |                                       
  auth.js                       |     100 |      100 |     100 |     100 |                                       
  index.js                      |     100 |      100 |     100 |     100 |                                       
 sumdays-backend/routes/db      |     100 |      100 |     100 |     100 |                                       
  daily.js                      |     100 |      100 |     100 |     100 |                                       
  memos.js                      |     100 |      100 |     100 |     100 |                                       
  photos.js                     |     100 |      100 |     100 |     100 |                                       
--------------------------------|---------|----------|---------|---------|---------------------------------------
Test Suites: 10 passed, 10 total
Tests:       59 passed, 59 total
Snapshots:   0 total
Time:        17.375 s
Ran all test suites.

```

- Flask Server
    - Testing Environment Setup: ```pip install pytest pytest-cov coverage``` / ```pytest --cov=services --cov-report=term-missing``` 
    - Goal: > 90%

    - Testing Result

```
===================================== tests coverage ===================================== 
____________________ coverage: platform win32, python 3.10.18-final-0 ____________________ 

Name                                           Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------
ai\services\analysis\diary_service.py             22      0   100%
ai\services\analysis\routes.py                    26      0   100%
ai\services\analysis\summary_service.py           38      0   100%
ai\services\extract\extract_service.py            41      1    98%   35
ai\services\extract\extract_style_profile.py      28      1    96%   29
ai\services\extract\routes.py                     26      0   100%
ai\services\image\image_service.py                55      2    96%   46, 98
ai\services\image\routes.py                       27      4    85%   26-27, 43-44
ai\services\merge\merge_service.py                86      6    93%   41, 46, 158, 166, 179, 184
ai\services\merge\routes.py                       41     14    66%   41, 46-74
ai\services\stt\routes.py                         14      1    93%   20
ai\services\stt\stt_service.py                    13      1    92%   22
----------------------------------------------------------------------------
TOTAL                                            417     30    93%
============================= 30 passed in 63.19s (0:01:03) ============================== 

```
## 3.2 Acceptance Testing
# ✅ User Acceptance Testing Plan

| No. | User Story | Expected Behavior | Acceptance Criteria |
|:---:|-------------|------------------|---------------------|
| **1** | The user can create a new memo by entering content and pressing the **“Submit”** button. | When the user inputs text and taps the “Submit” button, a new memo is successfully created and displayed in the memo list. | A new memo item appears in the list immediately after submission. |
| **2** | The user can view the written memos again in **“Read Mode.”** | When the user navigates to Read Mode, previously saved memos are displayed correctly with accurate content. | All saved memos are visible in Read Mode without missing data. |
| **3** | The user can **merge memos by dragging** them together. | When one memo is dragged onto another, both are combined into a single merged memo. | A merged memo replaces the two selected memos and contains combined content. |
| **4** | As a user, I want to open the **Statistics screen** from the main page so that I can view my activity statistics. |The app navigates to **StatisticsActivity**, and the user’s statistical data loads and displays correctly. | Tapping the “View Statistics” button successfully opens the Statistics screen. Statistical data is correctly displayed in the RecyclerView or chart area. Background image tiling and scroll animations function smoothly without distortion. |
| **5** | The user can create a memo through **voice input** by pressing the **microphone button.** | When the user speaks after pressing the microphone button, the speech is converted into text and saved as a memo. | The memo text matches the spoken input accurately. |

