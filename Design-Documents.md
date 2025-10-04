# Project: Sumdays
## Table of contents
# 1. Document Revision History
| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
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
