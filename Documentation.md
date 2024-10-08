# Khuje Nao App Documentation

Welcome to the Khuje Nao App Documentation.

This wiki provides all the necessary information about the "Khuje Nao" lost-and-found app, including how to install, use, and contribute to the project.

## Table of Contents
1. Introduction
2. Features
3. Installation
4. API Documentation
5. Contribution Guidelines
6. License

# Introduction

"Khuje Nao" is a lost-and-found mobile application developed using Flutter (Dart) for the frontend and Python (Flask/FastAPI) for the backend. This app helps users report lost items, search for them, and communicate with others to retrieve them.

### Core Technologies:
- **Frontend**: Flutter (Dart)
- **Backend**: Python (Flask/FastAPI)
- **Database**: MongoDB

# Features

"Khuje Nao" offers the following features:

1. login/logout/signup (Maybe add OTP)
2. Lost item reporting (Inner feature - Includes image upload with GPS location with a small map)
3. Found item reporting (Inner feature - When item is retrieved, the person who reported the lost item is notified)
4. Search lost item (Search by location, name, type) including Item bookmarking (Users can bookmark lost items to keep track of them)
5. App notifications (Users get notified. Example: '2 items were lost today at NSU, check if you find them.') (twice a day at 12PM and 6PM)
6. Admin management (Review lost items, mark them as false information. Admin can block unnecessary users.)
7. Activity Feed (Display recent lost and found reports on a real-time feed.) including Item bookmarking (Users can bookmark lost items to keep track of them)
8. Social Sharing (Enable users to share lost item reports on social media to increase visibility.)
9. In-App communication through mobile number (Allow users to communicate directly about found items.)
10. English - Bangla language support
11. Server management (A server such as a PC will manage all data processing)

Each feature has been designed to create a seamless lost-and-found experience for users.

# Installation

Follow these steps to install and run the **Khuje Nao** app on your local machine.

## Prerequisites
- **Flutter SDK** (for frontend development)
- **Python 3.12** (for backend development)
- **MongoDB** (for database)

### Frontend (Flutter)
1. Clone the repository:
   ```bash
   git clone https://github.com/YourRepo/khuje-nao.git
   cd khuje-nao/frontend
   ```
2. Install the Flutter dependencies:
   ```bash
   flutter pub get
   ```
3. Run the app:
   ```bash
   flutter run
   ```

### Backend (Python)

1. Go to the backend folder:
   ```bash
   cd khuje-nao/backend
   ```
2. Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install the Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the backend server:
   ```bash
   python run.py
   ```
It is accessible now!!


#### **4. API Documentation Page**

# API Documentation

This section outlines the API endpoints used by the **Khuje Nao** app for lost-and-found functionality.

## Base URL
http://localhost:5000/api

### **GET /api/lost-items**

Fetch all reported lost items.

**Request**: 

GET /api/lost-items

**Response**:
```json
[
  {
    "id": 1,
    "name": "Wallet",
    "description": "Black leather wallet",
    "location": "NSU Campus",
    "is_found": false
  },
  {
    "id": 2,
    "name": "Laptop",
    "description": "Dell XPS",
    "location": "Library",
    "is_found": true
  }
]
```
##POST /api/lost-items

Report a new lost item.

Request:
   ```bash
   POST /api/lost-items
   ```
Body:
   ```json
   {
     "name": "Wallet",
     "description": "Black leather wallet",
     "location": "NSU Campus"
   }
   ```
Response:
   ```json
   {
     "success": true,
     "message": "Lost item reported successfully."
   }
   ```

Other endpoints include item retrieval, user management, and more.

#### **5. Contribution Guidelines Page**

# Contribution Guidelines

We welcome contributions to the **Khuje Nao** app! Follow these steps to contribute:

### How to Contribute
1. Fork the repository.
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. Make your changes and commit:
   ```bash
   git commit -m "Add new feature"
   ```
4. Push your branch and create a Pull Request.

Code Style
 * Follow the PEP 8 style guide for Python code.
 * Follow Dart style for Flutter code.

Reporting Issues
Please use the Issues tab in the repository to report bugs or suggest features.

# **6. License Page**


#### License

