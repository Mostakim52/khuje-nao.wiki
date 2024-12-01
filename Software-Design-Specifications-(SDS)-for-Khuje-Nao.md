# Software Design Specification (SDS) for Khuje-Nao: Lost and Found System

## 1. Introduction

### 1.1 Purpose
The **Khuje-Nao** system aims to create a seamless and efficient way to report, browse, and retrieve lost and found items within **North South University (NSU)**. By digitizing the process, the system fosters better communication and improves the chances of recovering lost items.

### 1.2 Scope
This system includes:
- **User registration and authentication**: Secure onboarding and login process.
- **Lost item reporting**: Submit details of lost items with optional images.
- **Found item reporting**: Notify others about discovered items.
- **Search and retrieval**: Users can search for lost or found items using filters.
- **Communication**: Secure chat interface for item handover discussions.
- **Admin dashboard**: Approve or reject item reports and manage users.

### 1.3 Definitions, Acronyms, and Abbreviations
- **API**: Application Programming Interface.
- **CRUD**: Create, Read, Update, Delete.
- **UI**: User Interface.
- **NSU**: North South University.
- **OTP**: One-Time Password.

### 1.4 References
- [Khuje-Nao GitHub Repository](https://github.com/Mostakim52/Khuje-Nao)
- MongoDB Documentation: [https://www.mongodb.com/docs](https://www.mongodb.com/docs)
- Flask Documentation: [https://flask.palletsprojects.com](https://flask.palletsprojects.com)

---

## 2. System Overview

The **Khuje-Nao system** simplifies the process of reporting and finding lost or found items. Users can:
- **Report items**: Upload descriptions, locations, and images.
- **Search items**: Find lost or found items using powerful search tools.
- **Communicate**: Use an integrated chat system to discuss item handovers.

The system ensures data security, scalability, and ease of use for students, staff, and administrators.

---

## 3. System Architecture

### 3.1 High-Level Architecture
The system consists of the following components:
1. **Frontend**: Provides a responsive UI for users to interact with the system.
2. **Backend**: Handles all business logic, API requests, and data processing using Flask.
3. **Database**: Stores user, item, and message data securely in MongoDB.
4. **File Storage**: Manages image uploads for lost and found items.

### 3.2 Architecture Diagram
```plaintext
[Frontend] <--> [Backend] <--> [Database]
                            |
                            V
                  [Static File Storage]
```

---

## 4. Design Components

### 4.1 Frontend (Flutter)
The frontend is built using **Flutter** and provides:
- Intuitive forms for item reporting and searching.
- Secure login and signup screens.
- Dynamic activity feeds and search results.
- Notifications for item updates or chat messages.

### 4.2 Backend (Flask)
The backend powers all business logic and data management. Key modules:

#### 4.2.1 User Management
- **Endpoints**:
  - `POST /users`: Register new users.
  - `POST /login`: Authenticate users and issue tokens.
  - `POST /signup`: Ensure NSU ID and phone validation during registration.

#### 4.2.2 Lost Items
- **Endpoints**:
  - `POST /lost-items`: Report a lost item.
  - `GET /lost-items`: List paginated lost items.
  - `POST /lost-items/<item_id>/found`: Mark lost items as found.
  - `GET /lost-items-admin`: View unapproved lost items (admin only).
  - `POST /lost-items/<item_id>/approve`: Approve item reports (admin only).

#### 4.2.3 Found Items
- **Endpoints**:
  - `POST /found-items`: Report a found item.
  - `GET /found-items`: List paginated found items.

#### 4.2.4 Chat and Notifications
- **Endpoints**:
  - `POST /send_message`: Send chat messages.
  - `POST /get_messages`: Fetch chat history.
  - `POST /send_otp`: Send OTP for email verification.
  - `POST /verify_otp`: Validate OTP.

#### 4.2.5 Search Functionality
- **Endpoint**:
  - `GET /search-lost-items`: Search lost items by keywords or descriptions.

#### 4.2.6 Activity Feed
- **Endpoint**:
  - `GET /activity-feed`: Retrieve recent lost and found reports.

### 4.3 Database Design (MongoDB)

#### **Users Collection**:
```json
{
  "_id": "ObjectId",
  "name": "string",
  "email": "string",
  "password": "hashed string",
  "phone_number": "string",
  "nsu_id": "string"
}
```

#### **Lost Items Collection**:
```json
{
  "_id": "ObjectId",
  "description": "string",
  "location": "string",
  "image_path": "string",
  "reported_by": "ObjectId",
  "is_found": "boolean",
  "is_approved": "boolean",
  "created_at": "datetime"
}
```

#### **Found Items Collection**:
```json
{
  "_id": "ObjectId",
  "description": "string",
  "location": "string",
  "image_path": "string",
  "created_at": "datetime"
}
```

#### **Messages Collection**:
```json
{
  "_id": "ObjectId",
  "author_id": "string",
  "receiver_id": "string",
  "text": "string",
  "created_at": "datetime"
}
```

---

### 4.4 Utilities
#### 4.4.1 Validation
- **Phone Numbers**: Validate Bangladeshi formats (e.g., `01XXXXXXXXX`).
- **NSU IDs**: Ensure valid 7-digit NSU IDs.
- **Required Fields**: Check completeness for reports and messages.

#### 4.4.2 File Uploads
- Supported formats: `png`, `jpg`, `jpeg`.
- Uploads stored in `static/uploads` directory.

#### 4.4.3 Security
- Password hashing using bcrypt.
- OTPs with 5-minute expiration for sensitive actions.

---

## 5. Non-Functional Requirements
- **Scalability**: Support 10,000 concurrent users.
- **Security**: Encrypt passwords, secure endpoints, and validate inputs.
- **Performance**: Maintain response times under 500ms.
- **Reliability**: Ensure 99.9% uptime for critical services.
- **Usability**: Design intuitive workflows for quick item reporting and retrieval.

---

## 6. Testing

### 6.1 Unit Testing
- Validate API endpoints for proper data handling.
- Test field validation, authentication, and permissions.

### 6.2 Integration Testing
- Check interactions between backend, frontend, and database.
- Verify seamless message exchanges and report approvals.

### 6.3 Test Case Example: Reporting a Lost Item
- **Input**: Valid description, location, and image.
- **Expected Output**: `201 Created` with item ID in the response.

---

## 7. Deployment

### 7.1 Environment Setup
- **Backend**: Python 3.10+, Flask, MongoDB.
- **Frontend**: Flutter framework.

### 7.2 Deployment Steps
1. Clone the repository.
2. Install backend dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Install frontend dependencies:
   ```bash
   flutter pub get
   ```
4. Run the Flask app:
   ```bash
   python run.py
   ```
5. Run the Flutter app:
   ```bash
   flutter run
   ```

---

## 8. Future Enhancements
1. **AI Integration**: Use machine learning for item matching based on images.
2. **Push Notifications**: Notify users about item matches in real-time.
3. **Advanced Search**: Implement filters (e.g., date, location, category).
4. **Mobile Optimization**: Enhance Flutter app for iOS and Android platforms.
5. **User Insights**: Provide admins with reports on activity trends.

---

This updated SDS for **Khuje-Nao** ensures a well-rounded system design, addressing both functional and non-functional requirements, and providing clear directions for
